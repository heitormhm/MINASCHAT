# Reference — Deploy artifacts from the Minas Brasil Portal

These files are the *working* deploy artifacts from the sibling project
**Minas Brasil — Portal de Acesso** (`../MINAS WEBSITE/`), copied here so
this project can reuse the same Hostinger VPS infrastructure without
re-discovering it.

**Do NOT execute these files as-is for MINASCHAT.** They target the portal
domain, port, and `/opt/minas-portal` app path. The deploy phase for this
project must adapt them — typically:

| Field | Portal (current) | MINASCHAT (target) |
|---|---|---|
| Domain | `minasbrasil.app` (apex) | `magistral.minasbrasil.app` (subdomain) |
| App path on VPS | `/opt/minas-portal` | `/opt/minas-chat` (proposed) |
| PM2 process name | `minas-portal` | `minas-chat` (proposed) |
| Internal port | 3000 | 3001 (proposed — portal already on 3000) |
| Nginx server block | `nginx-portal-minasbrasil.conf` | new file for `magistral.*` |

## VPS facts (carried over verbatim — same physical server)

| Item | Value |
|---|---|
| Provider | Hostinger VPS KVM 2 (2 vCPU, 8 GB RAM, 100 GB NVMe — Brasil/Campinas) |
| OS | Ubuntu 24.04 LTS |
| IP | `187.77.48.59` |
| Hostname | `srv1621019.hstgr.cloud` |
| SSH user | `root` (key alias `macbook` configured in Hostinger) |
| TLS | Let's Encrypt via `certbot --nginx` |
| Stack | PM2 + Nginx (no Docker) |
| Apex DNS | `A  minasbrasil.app  ->  187.77.48.59` (already propagated) |

## DNS still needed for MINASCHAT

A new DNS record must be created **before** running `certbot` for the
subdomain:

```
A  magistral.minasbrasil.app  ->  187.77.48.59
```

(or `CNAME magistral.minasbrasil.app -> minasbrasil.app` — both work for
HTTPS issuance.)

## Files in this folder

- `DEPLOY-RUNBOOK.md` — portal's full runbook (Phase 1 server setup, Phase 2
  release deploy, Phase 3 health checks, troubleshooting). Phase 1 has
  **already been executed on this VPS** — `nvm`, Node 22, PM2, Nginx,
  Certbot, UFW are all installed. MINASCHAT only needs Phase 2-equivalent
  steps (clone, env, build, PM2 register, new Nginx server block, certbot
  for subdomain).
- `nginx-portal-minasbrasil.conf` — working nginx config for the apex
  domain. The MINASCHAT deploy phase should write a parallel
  `nginx-magistral-minasbrasil.conf` proxying to its own port. Critical
  carryovers: `proxy_buffering off` and `proxy_request_buffering off` (Next.js
  Server Actions / RSC streaming break without these).
- `.env.production.template` — portal's runtime env shape. MINASCHAT will
  have a different shape (likely Supabase + AI provider key + chat-specific
  config), to be defined when the phase plan lands.
- `portal.env.example` — committed env template from the portal repo.
