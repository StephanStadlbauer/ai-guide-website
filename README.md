# COST Action CA25157 — AI-GUIDE Public Website

Standalone static website for **COST Action CA25157 (AI-GUIDE)** (*Generative AI Governance, Use and Impact in the European Research and Innovation Ecosystem, 2026–2030*), built with [Hugo](https://gohugo.io/).

> **Note:** This repository contains **only** the public-facing Hugo website (completely decoupled from internal Action administration tools).

## Structure

- `hugo.toml` — site configuration, navigation menus, COST/EU funding acknowledgement
- `content/` — Markdown pages (`_index.md`, `about.md`, `working-groups.md`, `grants.md`, `events/`, `hub.md`, `news/`, `join.md`, `imprint.md`, `privacy.md`)
- `data/` — structured YAML (`action.yaml`, `working_groups.yaml`, `grants.yaml`)
- `layouts/` & `assets/` — custom theme templates and CSS (no external JS/CDN dependencies, self-hosted fonts)
- `static/` — official COST & EU emblems, SVG marks, self-hosted fonts
- `docs/hugo-pages.yml` — ready-to-enable GitHub Pages workflow (Hugo `0.166.0`)

## Local Preview

Install Hugo (tested with `v0.166.0`) and run:

```bash
hugo server -D
```

Then open <http://localhost:1313/>.

## Production Build

```bash
hugo --minify --environment production --baseURL "https://your-domain.example/"
```

Before public launch:
1. Update `baseURL`, `params.draft_notice = ""`, and `params.noindex = false` in `hugo.toml`.
2. Fill in hosting-institution details in `content/imprint.md` and `content/privacy.md`.
3. Enable **Settings → Pages → Source: GitHub Actions** (or connect your custom domain / host of choice).

## Transferring to an AI-GUIDE GitHub Organisation

Maintainers can transfer this repository directly into a dedicated AI-GUIDE GitHub organisation at any time under **Settings → General → Danger Zone → Transfer**.
