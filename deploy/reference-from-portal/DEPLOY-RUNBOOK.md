# Deploy Runbook — Minas Brasil Portal (Hostinger VPS)

**Plataforma:** Hostinger VPS KVM 2 (2 vCPU, 8 GB RAM, 100 GB NVMe — Brasil/Campinas)
**OS:** Ubuntu 24.04 LTS
**Stack:** PM2 + Nginx + Let's Encrypt (sem Docker — D-22; Docker em Phase 5)
**Estrategia v1:** Deploy manual via SSH (CI/CD entra em Phase 5)
**Dominio:** minasbrasil.app (apex) | www redireciona para apex

---

## Pre-requisitos (confirmados no checkpoint Task 1)

| Item | Valor |
|---|---|
| IP do VPS | 187.77.48.59 |
| Hostname | srv1621019.hstgr.cloud |
| Usuario SSH | root (chave SSH "macbook" configurada no Hostinger) |
| OS | Ubuntu 24.04 LTS |
| Dominio | minasbrasil.app |
| TLS | Let's Encrypt via Certbot --nginx |
| DNS | A record minasbrasil.app -> 187.77.48.59 (propagado) |
| DNS www | CNAME www.minasbrasil.app -> minasbrasil.app (propagado) |

**Pre-deploy checklist (D-23):**
- [x] Build local passa: `npm run build` (validado em 04-03 — Lighthouse 100/100)
- [x] Lighthouse mobile >= 90 (100/100 em 04-03 — relatório em 04-03-LIGHTHOUSE-REPORT.md)
- [x] axe DevTools sem violations Critical (validado em 04-01 — relatório em 04-01-A11Y-AUDIT.md)
- [x] .env.production preparado localmente (gitignored — contém todas as 7 envs)
- [ ] Push do codigo para Git (executar antes do Fase 2)
- [ ] Smoke test mobile real (Task 4 deste plano)

---

## Fase 1 — Setup do servidor (uma vez por VPS)

```bash
# SSH no VPS
ssh root@187.77.48.59

# Atualizar pacotes
apt update && apt upgrade -y

# Instalar Node.js 22 LTS via nvm (como root, nvm fica em /root/.nvm)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc
nvm install 22
nvm alias default 22
node --version  # esperado: v22.x.x
npm --version   # esperado: 10.x.x

# PM2 global
npm install -g pm2
pm2 --version   # esperado: 5.x.x

# Nginx
apt install -y nginx
systemctl enable nginx
systemctl start nginx
nginx -v        # esperado: nginx/1.x.x

# Certbot via snap (Let's Encrypt — obrigatorio para .app HSTS preload)
apt install -y snapd
snap install --classic certbot
ln -sf /snap/bin/certbot /usr/bin/certbot
certbot --version  # esperado: certbot 2.x.x

# Diretorio do app + permissoes
mkdir -p /opt/minas-portal
# Como root, o diretorio ja e acessivel — nao precisa chown para outros usuarios

# Diretorio de logs PM2
mkdir -p /var/log/pm2
# PM2 como root: logs vao para /var/log/pm2/ automaticamente

# Firewall UFW
ufw allow OpenSSH
ufw allow 80/tcp
ufw allow 443/tcp
ufw --force enable
ufw status
# Esperado: Status: active | 22, 80, 443 liberados
```

**Sinais de sucesso da Fase 1:**
- `node --version` retorna v22.x.x
- `pm2 --version` retorna >= 5.x
- `nginx -v` retorna 1.x.x
- `certbot --version` retorna 2.x
- `ufw status` mostra portas 22, 80, 443 liberadas

---

## Fase 2 — Deploy do codigo (a cada release)

```bash
# No VPS, como root
cd /opt/minas-portal

# Carregar nvm (necessario em cada sessao SSH como root)
source ~/.bashrc
nvm use 22

# Primeira vez: clonar repo
git clone https://github.com/SEU_USUARIO/SEU_REPO.git .

# Releases seguintes (atualizar para ultima versao):
# git fetch origin && git pull origin main

# Instalar dependencias de producao
npm ci

# ============================================================
# CONFIGURAR ENVS ANTES DO BUILD (CRITICO — Pitfall 1)
# NEXT_PUBLIC_* sao inlined no bundle em npm run build.
# Se as envs nao estiverem aqui ANTES do build, cards mostram
# "Destino nao configurado..." em producao.
# ============================================================

# Criar/atualizar .env.production no servidor
# ATENCAO: Use o arquivo deploy/.env.production.template como referencia
# Valores reais devem ser obtidos do Supabase Dashboard + decididos pelo time
cat > /opt/minas-portal/.env.production <<'ENV'
NEXT_PUBLIC_SITE_URL=https://minasbrasil.app
NEXT_PUBLIC_SUPABASE_URL=SUBSTITUIR_SUPABASE_URL
NEXT_PUBLIC_SUPABASE_ANON_KEY=SUBSTITUIR_ANON_KEY
NEXT_PUBLIC_URL_WHATSAPP=SUBSTITUIR_URL_WHATSAPP
NEXT_PUBLIC_URL_MAGISTRAL=SUBSTITUIR_URL_MAGISTRAL
NEXT_PUBLIC_URL_PROMO=SUBSTITUIR_URL_PROMO
SUPABASE_SERVICE_ROLE_KEY=SUBSTITUIR_SERVICE_ROLE_KEY
ENV

# SUPABASE_SERVICE_ROLE_KEY = service_role secret do Supabase Dashboard
# NUNCA logar, commitar, ou expor este valor — acesso total ao banco.
# Obter em: Supabase Dashboard > Project Settings > API > service_role

# Permissoes restritivas (so o owner le)
chmod 600 /opt/minas-portal/.env.production

# Validar presenca de todas as 7 envs antes do build
set -a; source /opt/minas-portal/.env.production; set +a
node -e "
  const required = [
    'NEXT_PUBLIC_SITE_URL',
    'NEXT_PUBLIC_SUPABASE_URL',
    'NEXT_PUBLIC_SUPABASE_ANON_KEY',
    'NEXT_PUBLIC_URL_WHATSAPP',
    'NEXT_PUBLIC_URL_MAGISTRAL',
    'NEXT_PUBLIC_URL_PROMO',
    'SUPABASE_SERVICE_ROLE_KEY'
  ];
  let ok = true;
  required.forEach(k => {
    if (!process.env[k] || process.env[k].startsWith('SUBSTITUIR')) {
      console.error('MISSING ou PLACEHOLDER: ' + k);
      ok = false;
    } else {
      console.log('OK: ' + k + ' (len ' + process.env[k].length + ')');
    }
  });
  if (!ok) process.exit(1);
  console.log('Todas as 7 envs presentes — pode prosseguir com o build.');
"
# Esperado: 7x "OK: NOME (len N)" + mensagem de sucesso
# Se algum "MISSING" aparecer, editar .env.production antes de continuar

# Build de producao com envs exportadas no shell
npm run build
# Esperado: "Compiled successfully" + rota .next/standalone/ gerada
# Verificar que NEXT_PUBLIC_URL_* foram inlined no bundle:
node -e "
  const fs = require('fs');
  const dir = '.next/static/chunks';
  const files = fs.readdirSync(dir);
  const siteUrl = process.env.NEXT_PUBLIC_SITE_URL;
  if (!siteUrl) { console.log('NEXT_PUBLIC_SITE_URL nao exportada — executar source .env.production primeiro'); process.exit(1); }
  const found = files.some(f => {
    const content = fs.readFileSync(dir + '/' + f, 'utf8');
    return content.includes('minasbrasil.app');
  });
  console.log(found ? 'OK: minasbrasil.app encontrado em bundle JS (NEXT_PUBLIC_SITE_URL inlined)' : 'ERRO: URL nao encontrada no bundle — envs nao foram inlined corretamente');
"
```

**Sinais de sucesso da Fase 2:**
- `npm ci` sem erros
- `.env.production` criado com 7 envs (chmod 600 verificado)
- Validacao de envs imprime 7x "OK" sem "MISSING"
- `npm run build` completa com "Compiled successfully"
- `.next/standalone/` presente no output
- Script de verificacao confirma URL inlined no bundle

---

## Fase 3 — Iniciar com PM2

```bash
cd /opt/minas-portal

# Carregar nvm
source ~/.bashrc && nvm use 22

# Iniciar via ecosystem.config.js
# IMPORTANTE: usa `node .next/standalone/server.js` — NAO `npm start`
# `npm start` (next start) nao funciona com output:standalone (ver 04-03-SUMMARY.md)
pm2 start ecosystem.config.js

# Verificar status
pm2 status
# Esperado: minas-portal | online | N/N | 0 restart | uptime X

# Ver logs de inicializacao
pm2 logs minas-portal --lines 50
# Esperado: "Ready in N ms" sem erros

# Smoke test interno (no proprio VPS)
curl -I http://localhost:3000/login
# Esperado: HTTP/1.1 200 OK

# ============================================================
# CRITICO (Pitfall 6): Habilitar restart automatico apos reboot
# Sem isso, o portal fica offline apos qualquer restart do VPS.
# ============================================================

# 1. Gerar comando de startup para systemd
pm2 startup systemd
# O comando acima IMPRIME um comando sudo — COPIAR e EXECUTAR esse comando exato.
# Exemplo de saida: sudo env PATH=$PATH:/root/.nvm/versions/node/v22.x.x/bin pm2 startup systemd -u root --hp /root

# 2. EXECUTAR o comando impresso (substituir pelo exato que apareceu):
# sudo env PATH=$PATH:/root/.nvm/versions/node/v22.x.x/bin pm2 startup systemd -u root --hp /root

# 3. Salvar lista de processos atual
pm2 save
# Esperado: [PM2] Saving current process list...

# 4. Verificar servico systemd
systemctl status pm2-root
# Esperado: active (running)
```

**Sinais de sucesso da Fase 3:**
- `pm2 status` mostra `minas-portal` como `online`
- `curl -I http://localhost:3000/login` retorna `HTTP/1.1 200 OK`
- Comando `pm2 startup systemd` executado e `pm2 save` retornou sucesso
- `systemctl status pm2-root` retorna `active (running)`

---

## Fase 4 — Nginx + TLS (Let's Encrypt)

```bash
# No VPS, como root

# Copiar config do repo para sites-available
# (O repo ja foi clonado em /opt/minas-portal na Fase 2)
cp /opt/minas-portal/deploy/nginx-portal-minasbrasil.conf \
   /etc/nginx/sites-available/portal-minasbrasil

# Habilitar site (symlink em sites-enabled)
ln -sf /etc/nginx/sites-available/portal-minasbrasil \
        /etc/nginx/sites-enabled/portal-minasbrasil

# Remover default se ainda existir (evita conflito)
rm -f /etc/nginx/sites-enabled/default

# Testar config ANTES de recarregar
nginx -t
# Esperado: "syntax is ok" + "test is successful"
# SE nginx -t falhar: NAO recarregar — verificar erros e corrigir primeiro

# Recarregar nginx
systemctl reload nginx

# Obter certificado Let's Encrypt para minasbrasil.app + www
# --nginx: certbot edita o nginx config automaticamente para apontar pros certs
# --redirect: certbot configura redirect HTTP -> HTTPS automaticamente
# -d: dominio principal + www
# --agree-tos --no-eff-email: aceitar termos sem interatividade
# -m: email para notificacoes de renovacao (SUBSTITUIR pelo email real)
certbot --nginx -d minasbrasil.app -d www.minasbrasil.app \
  --redirect --agree-tos --no-eff-email \
  -m ADMIN_EMAIL@SUBSTITUIR.COM
# Esperado: "Successfully received certificate"
# Certbot configura renovacao automatica via systemd timer

# Verificar config pos-certbot
nginx -t && systemctl reload nginx

# Teste externo (do laptop ou de fora do VPS)
curl -I https://minasbrasil.app/login
# Esperado: HTTP/2 200 (ou HTTP/1.1 200) + headers de seguranca

# Verificar headers de seguranca
curl -sI https://minasbrasil.app/login | grep -iE \
  'strict-transport-security|x-frame-options|x-content-type-options|referrer-policy'
# Esperado: 4 headers presentes
```

**Sinais de sucesso da Fase 4:**
- `nginx -t` retorna `syntax is ok` + `test is successful`
- `systemctl reload nginx` sem erro
- `certbot --nginx ...` retorna "Successfully received certificate"
- `curl -I https://minasbrasil.app/login` retorna `200 OK` + headers de seguranca
- Browser mostra cadeado (HTTPS valido sem aviso)

---

## Fase 5 — Smoke test final (humano via Task 4)

Ver checkpoint Task 4 do plano 04-04. Executar no smartphone real (nao emulacao — D-23).

Roteiro: /login → autenticar → landing com 3 cards → click cada card → logout → reset password → OG preview WhatsApp → security headers no DevTools desktop.

---

## Rollback (se algo der errado)

```bash
# Voltar ao commit anterior
cd /opt/minas-portal
git log --oneline -10
git checkout HASH_DO_COMMIT_ANTERIOR

source ~/.bashrc && nvm use 22
npm ci
npm run build
pm2 restart minas-portal

# Verificar
pm2 status
curl -I http://localhost:3000/login

# Se Nginx config quebrar:
# Fazer backup antes de editar (preventivo):
cp /etc/nginx/sites-available/portal-minasbrasil \
   /etc/nginx/sites-available/portal-minasbrasil.bak
# Restaurar backup:
cp /etc/nginx/sites-available/portal-minasbrasil.bak \
   /etc/nginx/sites-available/portal-minasbrasil
nginx -t && systemctl reload nginx

# Se PM2 nao reiniciar apos reboot:
pm2 logs minas-portal --lines 200
pm2 delete minas-portal
pm2 start ecosystem.config.js
pm2 save

# Se TLS expirar ou certbot falhar:
certbot renew --dry-run  # testar renovacao
certbot renew --force-renewal -d minasbrasil.app -d www.minasbrasil.app
```

---

## Comandos uteis pos-deploy

```bash
# Status e logs
pm2 status                          # status dos processos
pm2 logs minas-portal               # logs em tempo real
pm2 logs minas-portal --lines 200   # ultimas 200 linhas
pm2 monit                           # dashboard TTY interativo

# Operacoes
pm2 reload minas-portal             # zero-downtime reload (graceful restart)
pm2 restart minas-portal            # restart com downtime breve
pm2 stop minas-portal               # parar processo
pm2 delete minas-portal             # remover do PM2

# Nginx
nginx -t                             # validar config antes de aplicar
systemctl reload nginx               # aplicar mudancas sem downtime
systemctl restart nginx              # restart completo (downtime breve)
journalctl -u nginx -n 50            # logs Nginx via systemd
tail -f /var/log/nginx/error.log     # erros Nginx em tempo real
tail -f /var/log/nginx/access.log    # acessos em tempo real

# TLS
certbot renew --dry-run              # testar renovacao automatica (Certbot systemd timer)
certbot certificates                 # listar certs e datas de expiracao
openssl s_client -connect minasbrasil.app:443 -brief  # inspecionar cert

# Debug envs no servidor (sem logar valores sensiveis)
cd /opt/minas-portal
node -e "
  require('dotenv').config({ path: '.env.production' });
  ['NEXT_PUBLIC_SITE_URL','NEXT_PUBLIC_SUPABASE_URL','NEXT_PUBLIC_SUPABASE_ANON_KEY',
   'NEXT_PUBLIC_URL_WHATSAPP','NEXT_PUBLIC_URL_MAGISTRAL','NEXT_PUBLIC_URL_PROMO',
   'SUPABASE_SERVICE_ROLE_KEY'].forEach(k => {
    const v = process.env[k];
    console.log(k + ': ' + (v ? 'PRESENT (len ' + v.length + ')' : 'MISSING'));
  });
"
```

---

_Runbook gerado em 2026-04-26 | Phase 04-04 | Portal Minas Brasil_
_VPS: 187.77.48.59 | Dominio: minasbrasil.app | Stack: Node.js 22 LTS + PM2 + Nginx + Certbot_
