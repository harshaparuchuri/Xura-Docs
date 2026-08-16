# Xura documentation

Powered by [Mintlify](https://mintlify.com). Content is MDX; navigation is in `mint.json`.

This repo is the single source of truth for docs shown at
[docs.xuralabs.com](https://docs.xuralabs.com) — used by both the marketing
site's "Docs" link and the in-product help surface.

## Local preview

```bash
npm i -g mintlify
mintlify dev
```

Opens `http://localhost:3000` with hot reload on file changes.

## Structure

```
Xura-Docs/
├── mint.json                # nav + theme config
├── introduction/            # welcome, quickstart, core concepts
├── getting-started/         # onboarding, data, API key
├── ai-studio/               # data sources, governance, LLM config, tools, skills, MCPs
├── flows/                   # what/how/edit/run/history/cost
├── dashboards/              # ask xura, building, saving, refining
├── signals/                 # overview, sources, window, cost
├── agents/                  # creating, skills, running
├── integrations/            # gmail, hubspot, jira/asana/notion/linear/monday, MCP, whatsapp
├── tasks/                   # tasks page, AI-generated
├── settings/                # profile, company, LLM, activity, admin
├── reference/               # api keys, models, cost, troubleshooting, FAQ
├── changelog.mdx
└── images/                  # logo + screenshots (add these)
```

## Deploying to docs.xuralabs.com

1. Sign in at [dash.mintlify.com](https://dash.mintlify.com) with GitHub.
2. Create a new project, point at this repo (root — no subdirectory).
3. In your DNS provider (Cloudflare/Route53/etc.), add a CNAME: `docs.xuralabs.com` → `cname.mintlify.app`.
4. In Mintlify dashboard → Domains → add `docs.xuralabs.com`. Wait for SSL provisioning (~5 min).
5. Push to `main` — Mintlify auto-deploys.

## Adding a page

1. Create `<section>/<slug>.mdx` with frontmatter:
   ```
   ---
   title: "Page title"
   description: "One-line description shown in search + previews."
   ---
   ```
2. Add the path to `mint.json` under the right `navigation.group.pages` array.
3. Commit + push — Mintlify picks it up on next build.

## Adding images

Drop into `images/`. Reference with absolute paths from doc root: `/images/foo.png`.

For dark-mode-friendly logos, provide separate `logo-light.svg` and `logo-dark.svg`.

## Style guide

- **Voice** — direct, no marketing puffery. "Xura does X" not "Xura empowers you to X".
- **Length** — 200-500 words per page. If you're going longer, split.
- **Code blocks** — use language tags: ` ```bash `, ` ```json `, ` ```tsx `.
- **Callouts** — `<Note>`, `<Tip>`, `<Warning>` for asides. Sparingly.
- **Cards** — `<CardGroup>` + `<Card>` for navigation moments.
- **Steps** — `<Steps>` + `<Step>` for procedural how-tos.

## What's still TODO

- Add real screenshots to `images/` and reference them from key pages.
- Add favicon.png and logo SVGs.
- Populate API reference (currently a tab in `mint.json` but no pages yet).
- Community links (Slack invite URL) once available.
