---
description: Code Map — AIVAX public documentation sources, Hugo templates, search, and local tooling.
embeddable: true
issued-at: 2026-12-02
valid-until: 2027-01-01
---
# Code Map

Hugo builds the public documentation site. [hugo.toml](hugo.toml) defines languages and output layouts. [English content](content/en/) is the source of truth; `content/pt-br/` is translation-generated and is not edited by hand. [build.js](build.js) orchestrates site generation, Pagefind indexing and JSONL export. See [readme.md](readme.md) for the build and authoring flow.

| Area | Where to start |
| --- | --- |
| Public product docs | [content/en/docs/](content/en/docs/) includes [inference](content/en/docs/inference/) and [RAG](content/en/docs/rag/) guides. User-visible changes go in the [public changelog](content/en/docs/legal/changelogs.md) only when they meet the authoring rules. |
| Reusable presentation | Use existing Hugo templates and shortcodes under [layouts/](layouts/). Authored CSS is in [assets/styles/](assets/styles/) and browser JavaScript is in [assets/scripts/](assets/scripts/). |
| Search and export | Start at [build.js](build.js) and the [search output](readme.md#search-and-agent-outputs) and [JSONL export](readme.md#jsonl-export) docs. `_site/`, `resources/`, and `jsonl-exports/` are generated. |

## Validation and publication

- From this root, use `bun build.js build` for the static build without translation, `bun build.js status` to inspect translations without API calls, and `bun build.js serve` to preview. See [package.json](package.json) and [build and preview](readme.md#build-and-preview). Check for unresolved links; no automated test script is defined in the manifest.
- Translation and `all` use external AI APIs. A request to publish the documentation includes translating it; run `bun build.js translate pt-br` before pushing. [Publication](readme.md#publishing--separate-authorization-required) requires separate authorization and review by `docs-agents-enforcer` before publishing.
- Start with [AGENTS.md](AGENTS.md) for public-content, confidentiality and changelog rules. Consult the [Learn guide](.agents/AGENTS.Learn.md) only when working on Learn material.
