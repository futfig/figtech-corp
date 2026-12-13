# AGENTS.md — Orvka Corporate Website

Shared Orvka rules live in `~/git/orvka/AGENTS.md`, but this is a separate company site: the Orvka root guide does not apply here beyond the Non-negotiables copied below (1 Secrets, 4 Go-ahead, 5 Shared machine), which apply even when that file is absent. Claude Code loads the root file automatically; Codex does not (it reads from this repo's Git root down). Don't import Orvka product rules here.

## Non-negotiables (from ~/git/orvka/AGENTS.md)

1. **Secrets.** Never open, `cat`, `grep` or otherwise read `config-local.yaml`
   or any `.env*` file — exclude them from recursive searches too (a
   2026-12-02 grep leaked every local key into a transcript). Never print,
   echo or log credentials, including the stage e2e test account
   (`orvka-web/.env.test`, used only through `just user=test run` / the web
   e2e recipes). Never put a token on a command line (`ps` exposes argv): use
   ADC, a credentials file, env or stdin.
4. **Go-ahead.** Commit, push, open PRs, merge and tag only when the owner
   says so for that work. Prod releases (`v*` tags, store uploads) are the
   owner's call; store uploads are the owner's step.
5. **Shared machine.** Several agents (Claude Code and Codex) work on this
   Mac at once: use only your own worktree slot (§ Worktrees), never a bare
   `git stash` (the stash stack is shared — use a WIP commit), and never run
   backend tests while a services CI run is in progress (CI uses the same
   local Postgres on 5444).

This file provides guidance to AI coding agents (Claude Code, Codex) when working in this repository.

---

## What this repo is

The corporate website for **Orvka** — a FIFA World Cup prediction app. Users create leagues, pick match winners, and compete with friends on leaderboards.

- **Live URL:** https://corp.orvka.com
- **GitHub:** https://github.com/futfig/figtech-corp
- **GCP project:** `orvka-predict`

> **Note:** `orvka.com` (root) is reserved for the **orvka-web** product app (deployed on Firebase). The corporate site lives at the `corp.` subdomain.

---

## Key commands

```bash
npm run dev        # Local dev server at http://localhost:5173
npm run build      # Production build → dist/
```

### Deploy manually
```bash
npm run build
gsutil -m cp -r dist/* gs://orvka-web-corp/
gsutil setmeta -h "Cache-Control:no-cache,no-store" gs://orvka-web-corp/index.html
```

Git push to `main` triggers automatic CI/CD deploy via GitHub Actions.

---

## Architecture

### Hosting
- **GCS bucket:** `gs://orvka-web-corp` (us-central1, public)
- **Custom domain:** `corp.orvka.com` via Cloudflare Worker named `orvka-com-proxy`
- The Worker proxies `corp.orvka.com` → `storage.googleapis.com/orvka-web-corp/`
- HTTPS is handled automatically by Cloudflare

### Redirect
- `figtech.app` and `www.figtech.app` redirect 301 → `https://corp.orvka.com` via the `figtech-app-proxy` Cloudflare Worker

### CI/CD
- GitHub Actions: `.github/workflows/deploy.yml`
- Auth: Workload Identity Federation (no secrets needed in repo) — OIDC provider `github-pool/github-provider` on orvka-predict
- Service account: `github-actions@orvka-predict.iam.gserviceaccount.com` (has `roles/storage.admin` on bucket)

---

## Domain & DNS

| Item | Value |
|------|-------|
| Domain | `orvka.com` |
| Registrar | Cloudflare |
| DNS | Managed by Cloudflare |

### Cloudflare Workers
- **`orvka-com-proxy`** — proxies `corp.orvka.com` → GCS bucket `orvka-web-corp`
- **`figtech-app-proxy`** — redirects `figtech.app` and `www.figtech.app` → `https://corp.orvka.com` (301)

---

## Contact form

- **Provider:** Formsubmit.co
- **Destination:** `hello@orvka.com`
- **Activation:** First submission sends a confirmation email to `hello@orvka.com` — must be clicked to activate delivery

---

## GCP accounts

| Account | Role |
|---------|------|
| `gcp-admin@orvka.com` | Project owner |
| `github-actions@orvka-predict.iam.gserviceaccount.com` | CI/CD deployments (via WIF) |

---

## Positioning & copy rules

- Product/company name: **Orvka**
- Legal entity: Orvka is a product of **FigTech LLC, a Minnesota limited liability company**. This line must stay visible in the Company section and the footer — Apple Developer Program enrollment (and similar verifications) checks that the website is tied to the enrolling legal entity. No mentions of Favo.
- No mentions of FIFA, World Cup, or specific tournament years
- Location: state only (Minnesota) as part of the legal-entity line — never a street address (the registered address is a private residence)
- No mailto: links — all contact routes to the form at `#contact`
- Tone: credible early-stage startup, product-focused, not overhyped

---

## Design system

Dark Stadium theme (shared with the Orvka product):
- Background: `#0B0C0F`
- Gold primary: `#F5A200`
- Teal accent: `#2DC4B2`
- See `design-system.md` in `futfig/orvka-specs` for full spec

---

## Related repos

| Repo | Purpose |
|------|---------|
| `futfig/orvka-specs` | Cross-platform specs + design system |
| `futfig/orvka-services` | Backend — Kotlin/Ktor, deployed on GCP Cloud Run |
| `futfig/orvka-web` | Web app — React/TypeScript |
| `futfig/orvka-ios` | iOS app — SwiftUI |
| `futfig/orvka-android` | Android app — Kotlin/Compose |
| `futfig/figtech-corp` | This repo — corporate website |
