# zeneto.app — Personal Portfolio

Static personal site of **José Neto**, hosted on GitHub Pages at
**https://zeneto.app**. The home page is a portfolio; each project gets its own
section of the site.

## Structure

| Path | Purpose |
|------|---------|
| `index.html` | Portfolio home — intro + project cards |
| `football/index.html` | Just Football landing page (English) |
| `football/pt/index.html` | Just Football landing page (Brazilian Portuguese) |
| `tinderela/index.html` | Tinderela (SC Trade Intel) project page |
| `privacy.html` | Just Football privacy policy, English — **linked from the App Store, do not move** |
| `pt/privacy.html` | Just Football privacy policy (Brazilian Portuguese) — same, do not move |
| `pt/index.html` | Redirect stub → `/football/pt/` (the PT landing page's old URL) |
| `styles.css` | All styling (light + dark mode, responsive) — shared by every page |
| `assets/` | Just Football icon and screenshots (`assets/screenshots/en/` and `pt/`) |
| `CNAME` | Custom domain for GitHub Pages (`zeneto.app`) |
| `.nojekyll` | Tells GitHub Pages to serve files as-is (no Jekyll build) |

## Projects

- **Just Football** — iOS / Apple Watch app for the 2026 tournament.
  Site at `/football/` (EN) and `/football/pt/` (PT), source at
  [joselinoneto/football](https://github.com/joselinoneto/football).
  The EN page auto-redirects Portuguese-speaking visitors to the PT version on
  first visit (`jf-lang` in localStorage remembers a manual choice).
- **Tinderela (SC Trade Intel)** — grounded AI trading assistant for Star
  Citizen: MCP server, subagents and a Discord bot on a Raspberry Pi.
  Page at `/tinderela/`, source at
  [joselinoneto/tinderela](https://github.com/joselinoneto/tinderela); the page
  is a summary of that repo's `docs/project-report.md`.

To add a new project: create `<project>/index.html` (reuse `styles.css` — the
portfolio/report classes are at the bottom), then add a card to the
`.project-grid` in `index.html`.

## Deploy

Pushing to `main` deploys automatically (GitHub Pages, branch `main` / root).
The `CNAME` file sets the custom domain; DNS A records point the apex at GitHub
Pages (185.199.108–111.153).

## Local preview

```sh
python3 -m http.server 8000
# open http://localhost:8000
```
