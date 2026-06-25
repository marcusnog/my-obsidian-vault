# my-obsidian-vault — Root

This repo is primarily an **Obsidian vault** for personal knowledge management, with two software projects embedded as subdirectories. Language is pt-BR throughout.

## Vault layout

- **`.obsidian/`** (root) — active vault config; runs the `mcp-tools-istefox` (MCP Connector) plugin with bearer-token auth
- **`obsidian/`** — vault content (notes, knowledge base, project docs, bugs)
  - `Desenvolvimento de Software/` — software engineering knowledge base (architecture, best practices, infra, AI)
  - `Projetos/` — project documentation (boletimnotasapi, fariasbrito-services, gestor360-meta-migration)
  - `Bugs/` — bug reports
- **`Obsidian Vault/`** — secondary/alternate vault directory (mostly empty, minimal config)

## Embedded projects (each has its own `AGENTS.md`)

| Directory | Stack | Read this first |
|-----------|-------|-----------------|
| `fariasbrito-api/` | .NET Framework 4.8, ASP.NET Web API 2, OWIN, EF 6 | `fariasbrito-api/AGENTS.md` |
| `Lojaweb/` | PHP 7.4, Yii 2, Codeception | `Lojaweb/AGENTS.md` |

## External repos (not embedded — stored elsewhere)

- **`fariasbrito-services`** — .NET Framework 4.8 API, same observability pattern. Doc at `obsidian/Projetos/fariasbrito-services.md`

## Git

- Remote: `https://github.com/marcusnog/my-obsidian-vault.git`
- Branch: `main`

## Notes for agents

- Read sub-project `AGENTS.md` files before editing code in those directories — they contain build/test/arch specifics
- Vault notes reference each other via `[[wiki-links]]` with `newLinkFormat: absolute`
- MCP tools are available via the root `.obsidian/` plugin config
- The `obsidian/` subdirectory has its own `.obsidian/` config (legacy) using `obsidian-local-rest-api` on port 27124 — prefer the root MCP connector instead
