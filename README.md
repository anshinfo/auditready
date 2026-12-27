# AuditReady

Know exactly which controls are done before your auditor asks.

Functional MVP for startups preparing for SOC 2 / ISO 27001. Original code (single-file HTML/CSS/JS, localStorage) inspired by the problem space of [CISO Assistant](https://github.com/intuitem/ciso-assistant-community) (AGPL-3.0 (community)). No CISO Assistant code/branding/assets included — see attribution in the page footer/legal section. If forking CISO Assistant later, comply with its licence.

## Features
- Control tracker
- Framework mapping
- Owner & status
- Evidence-ready export
- Demo sign-in, add/edit/delete/search records, CSV export
- Landing page, pricing ($0/$99/$249/$499), FAQ, privacy, terms, SEO/OG meta, sitemap, robots

## Run locally
Open `index.html` in a browser, or: `python3 -m http.server 8000`

## Deploy (free)
GitHub Pages / Cloudflare Pages / Netlify / Vercel: publish this folder as a static site. No env vars, no backend, no secrets.

## Architecture
Static single-page app; state in browser localStorage (`auditready_v1`). Next step for production: real auth + Postgres + multi-tenancy + payments.

## Licence
MVP code: MIT (yours to rebrand). Attribution to CISO Assistant (AGPL-3.0 (community)) retained as above.
