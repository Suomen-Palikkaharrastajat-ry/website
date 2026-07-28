# AGENTS.md

Instructions for coding agents working on `website` — the association's main site
(<https://palikkaharrastajat.fi>) for *Suomen Palikkaharrastajat ry*.

## Overview

This is a **content-only repository**: Markdown pages + `config.toml` + images.
There is **no build tooling here**. The site is built and deployed by the
[`master-builder`](https://github.com/Suomen-Palikkaharrastajat-ry/master-builder)
pipeline at CI. Do not add a Makefile, `package.json`, `devenv`, or `elm.json` —
all of that lives in master-builder.

## Content contract

Each `*.md` file is a page. Frontmatter fields (see master-builder's `AGENTS.md` →
"Content architecture" for the authoritative contract):

- `title` (quoted), `description` — required
- `published` (bool) — set `false` for drafts
- `nav` — `true` (show in nav), `false`, or `"mobile"` (mobile nav only)
- `navTitle` — optional shorter nav label
- `order` — nav sort order (default 999)

Routing: root `index.md` → `/`, `<slug>.md` → `/<slug>`. The `slug` frontmatter
field is **ignored** — the filename is the slug, so do not add `slug:`.

## config.toml

Site-wide settings: `url` (the apex domain), navigation, `robots`, the multi-line
footer disclaimer. **Repo-specific:** this site uniquely enables the in-browser
content editor via an `[admin]` block (`enabled = true`, `content_repo = "website"`)
— edits made there commit back to this repo.

## CI / deploying

`.github/workflows/deploy.yml` calls master-builder's reusable `deploy-content.yml`
workflow. **Push to `main` to publish.** To test against a specific master-builder
branch, run the workflow via `workflow_dispatch` with the `builder_ref` input.

## Git rules

- Conventional Commits (`feat:`, `fix:`, `docs:`, …).
- Do not commit `.claude/`, `reference/`, or `TODO*` (gitignored).
