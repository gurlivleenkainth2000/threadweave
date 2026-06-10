# threadweave

**A stateful Gmail relationship-graph MCP server, written in Go.**

threadweave pulls your Gmail once, builds a persistent local index and relationship graph, and exposes analysis tools that an LLM can call over the [Model Context Protocol](https://modelcontextprotocol.io). It answers questions the live Gmail API can't — *who introduced me to whom*, *which contacts have gone quiet*, *what did I commit to and never follow up on* — by reasoning over an index **you** own.

[![Go](https://img.shields.io/badge/Go-1.25-00ADD8?logo=go&logoColor=white)](https://go.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Status: early development](https://img.shields.io/badge/status-early%20development-orange.svg)](#project-status)

---

## About this project

threadweave is a learning project: a hands-on way to go deep on Go and the surrounding stack — OAuth, JSON-RPC, Postgres, graph modeling, vector search, and running a real service on a homelab. The end result is something genuinely useful that runs on my own network, built one vertical slice at a time.

It pulls mail once, builds a persistent local graph and topic index, and answers questions over a store you own:

- *Who introduced me to X?* — trace thread chains over time
- *Which contacts have gone quiet in the last six months?* — history plus aggregation
- *Cluster my last 2,000 emails by topic and show the themes* — embeddings over a local index
- *What commitments did I make that I never followed up on?* — semantic analysis

## Design principles

- **Honest by default.** This README claims only what ships. Anything not yet built lives in the [roadmap](#roadmap), not the feature list.
- **Official SDKs only.** The MCP SDK owns the transport; the Gmail SDK owns HTTP. No orchestration framework.
- **Privacy first.** Mail never leaves the network — embeddings run locally via Ollama. Subjects and bodies are PII and are never logged.
- **Production hygiene from commit one.** Structured logging, input validation, and tests are built in from the start, not retrofitted.

## Architecture

```
Client ──MCP/JSON-RPC──▶ threadweave ──▶ Gmail API (read-only)
                              │
                              ├──▶ Postgres + pgvector   (index, graph, embeddings)
                              └──▶ Ollama                (local embeddings)
```

### Tech stack

| Layer            | Choice                                              | Why                                             |
| ---------------- | --------------------------------------------------- | ----------------------------------------------- |
| Language         | Go 1.25                                             | single binary, strong concurrency, homelab-friendly |
| MCP framework    | `github.com/modelcontextprotocol/go-sdk`            | official SDK; handles JSON-RPC + transport      |
| Transport        | stdio → HTTP/SSE later                              | stdio for local clients; HTTP for LAN access    |
| Gmail            | `google.golang.org/api/gmail/v1` + `oauth2/google`  | official API and OAuth2                          |
| Storage          | Postgres + `pgvector` via `pgx` + `golang-migrate`  | production-grade; native indexed vector search  |
| Embeddings       | Ollama (`nomic-embed-text`), self-hosted            | privacy — mail never leaves the network         |
| Rate limiting    | `golang.org/x/time/rate`                            | stay under Gmail quotas                          |
| Logging          | `log/slog`                                          | stdlib structured logging                       |
| CLI              | `github.com/spf13/cobra`                            | `auth`, `index`, `serve` subcommands            |
| Config           | `.env` via `godotenv`                               | keep tokens and keys out of the binary          |
| Deploy           | single binary under systemd, or Docker Compose      | compose ties in Postgres + Ollama               |

> SQLite is kept as a documented single-binary alternative for a zero-external-services setup.

### Planned layout

```
threadweave/
├── cmd/server/        # cobra root: auth | index | serve
├── internal/
│   ├── auth/          # OAuth2 flow + token cache
│   ├── gmail/         # API client, pagination, header parsing
│   ├── store/         # Postgres: schema, queries, migrations (pgx)
│   ├── graph/         # relationship computation
│   ├── embed/         # Ollama client
│   └── mcp/           # tool definitions + registration
├── deploy/            # docker-compose.yml, systemd unit
├── .env.example
├── go.mod
└── README.md
```

## Project status

> **Early development.** The repository is scaffolded (module, license, tooling) and the design is settled. Tools and indexing are not yet functional. Follow the roadmap below for what's landing next.

## Roadmap

The build proceeds in vertical slices — each phase ends in something runnable.

- [ ] **Phase 0 — Hello-world MCP.** One dummy tool over stdio, connected to a client. *Done when the client lists the tool and gets a result.*
- [ ] **Phase 1 — Gmail auth + pull.** OAuth desktop flow, `auth` caches the refresh token, pull and parse ~100 messages. *Done when `index --limit 100` prints parsed messages.*
- [ ] **Phase 2 — Store + index.** Postgres schema via `pgx` + migrations, goroutine worker pool behind a rate limiter, idempotent indexing. *Done when thousands of messages survive a restart.*
- [ ] **Phase 3 — Relationship graph.** `edges` table computing frequency, recency, cc-graph, and thread chains. *Done when "who haven't I heard from in 6 months?" is answerable from the DB.*
- [ ] **Phase 4 — Expose as MCP tools.** `search_emails`, `get_thread`, `who_emails_about`, `contact_graph`, `summarize_relationship`, `quiet_contacts`.
- [ ] **Phase 5 — Semantic layer.** Per-message embeddings via Ollama into `pgvector`; `semantic_search` and `cluster_topics`.
- [ ] **Phase 6 — Homelab deploy.** HTTP/SSE transport, single binary under systemd or Docker Compose, TLS at the edge.

## Security & privacy

- **Least-privilege scope** — requests `gmail.readonly` only; no write or send scopes.
- **No secrets in the repo** — tokens and keys live in `.env` (gitignored); the OAuth refresh token is stored `0600`, owner-only, and never committed or logged.
- **Never log PII** — message IDs and counts are logged, never subjects or bodies; tokens and email addresses are redacted.
- **Parameterized SQL** — all queries use bound parameters via `pgx`; no string concatenation.
- **Input validation** — every MCP tool parameter is validated and bounded before it reaches the database.
- **Authenticated transport** — once served over HTTP/SSE, a bearer token (or mTLS) is required before any tool runs, with inbound per-client rate limiting and TLS terminated at a reverse proxy.

## Getting started

> Not yet runnable — see [project status](#project-status). These steps describe the intended workflow as phases land.

```bash
# clone
git clone https://github.com/gurlivleenkainth2000/threadweave.git
cd threadweave

# configure (copy the template, fill in OAuth client + DB settings)
cp .env.example .env

# authenticate, index, then serve (planned)
go run ./cmd/server auth
go run ./cmd/server index --limit 100
go run ./cmd/server serve
```

## License

[MIT](LICENSE) © 2026 Gurlivleen Singh Kainth
