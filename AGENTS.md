# my-obsidian-vault — Root

This repo is primarily an **Obsidian vault** for personal knowledge management, with two software projects documented as subdirectories. Language is pt-BR throughout.

## Vault layout

- **`.obsidian/`** (root) — active vault config; runs the `mcp-tools-istefox` (MCP Connector) plugin v0.21.5 with bearer-token auth. Obsidian Sync and `bases` enabled. No `.gitignore` — all tracked files are committed.
- **`obsidian/`** — vault content (notes, knowledge base, project docs, bugs)
  - `Desenvolvimento de Software/` — software engineering knowledge base (architecture, best practices, infra, AI). Contains `claude_desktop_config.json` (legacy MCP config for `obsidian-local-rest-api`).
  - `Projetos/` — project documentation (boletimnotasapi, fariasbrito-services, gestor360-meta-migration)
  - `Bugs/` — bug reports
- **`Obsidian Vault/`** — secondary/alternate vault directory (empty, default config only)

## Sub-project directories (docs only — no source code in this repo)

| Directory | Stack | Read this first |
|-----------|-------|-----------------|
| `fariasbrito-api/` | .NET Framework 4.8, ASP.NET Web API 2, OWIN, EF 6 | `fariasbrito-api/AGENTS.md` |
| `Lojaweb/` | PHP 7.4, Yii 2, Codeception | `Lojaweb/AGENTS.md` |

These directories contain **documentation only** (feature specs, architecture plans) — the actual source code lives in external repos elsewhere.

## External repos (not embedded)

- **`fariasbrito-services`** — .NET Framework 4.8 API, same observability pattern. Docs at `obsidian/Projetos/fariasbrito-services.md`

## Git

- Remote: `https://github.com/marcusnog/my-obsidian-vault.git`
- Branch: `main`
- No `.gitignore` — git tracks everything committed.

## Notes for agents

- **No Dataview plugin is installed** — only the MCP Connector plugin. DQL queries via `obsidian_execute_dataview_query` fail with `dataview_not_installed`. Use `obsidian_search_vault_simple` (plain-text substring) or `obsidian_search_vault_smart` (semantic/local model) instead.
- Read sub-project `AGENTS.md` files before editing in those directories.
- Vault notes use `[[wiki-links]]` with `newLinkFormat: absolute` (set in `obsidian/.obsidian/app.json`).
- Root MCP connector (`.obsidian/`) is the active vault integration. The `obsidian/` subdirectory has its own legacy `.obsidian/` config using `obsidian-local-rest-api` on port 27124 — prefer the root MCP connector instead.
- MCP semantic search uses a local `native-minilm-l6-v2` model with live indexing; results are available without external API calls.
