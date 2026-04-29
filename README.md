# MINASCHAT

WhatsApp-style chat web app for the **Minas Brasil** brand — mobile-first PWA
where authenticated users message a contact wired up to a compound-medication
quoting AI.

- **Hosted destination:** `https://magistral.minasbrasil.app/login`
- **Sibling repo (auth portal):** `../MINAS WEBSITE/` — that project links
  *out* to this one as one of its three landing destinations.
- **Architectural note:** per the portal's `CLAUDE.md`, the three Minas
  Brasil destinations are **separate applications**, not a monorepo. This
  repo is the Magistral destination.

## Status

🚧 Bootstrap. About to run `/gsd-new-project` to define the spec, stack,
roadmap, and first milestone. Until that lands there is no source code.

## What's already in the repo

- `deploy/reference-from-portal/` — working VPS deploy artifacts from the
  sibling portal project, carried over so this app can reuse the same
  Hostinger VPS infrastructure (`187.77.48.59`, Ubuntu 24.04, Node 22 +
  PM2 + Nginx + Let's Encrypt). Adapt for the `magistral.minasbrasil.app`
  subdomain when the deploy phase runs. See the folder's README.
