# CLAUDE.md

Engineering guide for any contributor or AI assistant working in this repo. It defines how code is written here — layout, style, error handling, concurrency, testing, and the project's hard constraints. Keep it current; link to `docs/` for long-form detail rather than duplicating it.

## What this is

**threadweave** is a stateful Gmail relationship-graph MCP server written in Go. It pulls Gmail once, builds a persistent local index and relationship graph in Postgres, and exposes analysis tools an LLM can call over the Model Context Protocol — the stateful layer Google's official (stateless) Gmail MCP does not provide.

## Architecture

A single Go binary with three subcommands (`auth`, `index`, `serve`) over one set of `internal` packages:

```
Client ──MCP/JSON-RPC──▶ threadweave ──▶ Gmail API (gmail.readonly)
                              │
                              ├──▶ Postgres + pgvector       (index, graph, embeddings)
                              ├──▶ Ollama                    (local embeddings)
                              └──▶ structured logs + /metrics
                                       └──▶ Loki + Prometheus ──▶ Grafana
```

| Concern        | Choice                                                       |
| -------------- | ----------------------------------------------------------- |
| Language       | Go 1.25, single binary                                      |
| MCP            | `github.com/modelcontextprotocol/go-sdk` — stdio + HTTP/SSE transports |
| Gmail          | `google.golang.org/api/gmail/v1` + `golang.org/x/oauth2`    |
| Storage        | Postgres + `pgvector` via `pgx`; migrations via `golang-migrate` |
| Embeddings     | Ollama (`nomic-embed-text`), self-hosted                    |
| CLI            | `github.com/spf13/cobra`                                    |
| Config         | `.env` via `github.com/joho/godotenv`                       |
| Logging        | stdlib `log/slog`                                           |
| Observability  | Prometheus + Loki + Grafana (self-hosted, in the compose stack) |
| Rate limiting  | `golang.org/x/time/rate`                                    |

The server speaks MCP over **two transports**: stdio for local clients and HTTP/SSE for networked clients. Both run the same tool handlers; the transport is chosen at startup, not baked into the logic.

**Official SDKs only.** The MCP SDK owns transport and JSON-RPC; the Gmail SDK owns HTTP. No orchestration framework (no LangChain). The system is **one in-process binary** — packages call each other directly; gRPC is deliberately out of scope, a boundary to cross only if a separate service ever needs to share the embedder.

## Repository layout

Follows the standard Go layout — `cmd/` for entrypoints, `internal/` for private packages that cannot be imported by other modules.

```
cmd/server/main.go     # cobra root: auth | index | serve
internal/
  auth/                # OAuth2 flow + token cache
  gmail/               # API client, pagination, header parsing
  store/               # Postgres: queries, migrations (pgx)
  store/migrations/    # golang-migrate .sql files (NNNN_name.up/.down.sql)
  graph/               # relationship computation
  embed/               # Ollama client
  mcp/                 # MCP tool definitions + registration
  config/              # env loading + validated Config struct
deploy/                # docker-compose.yml, systemd unit
docs/                  # architecture, branching, runbooks
```

Each `internal/*` package owns one concern and exposes a narrow surface. No God packages, no cyclic imports. Wiring (constructing and connecting packages) happens in `cmd/server`, not inside the packages themselves.

## Code style

Non-negotiable baseline — CI enforces all of it:

- **`gofmt` / `goimports` clean**, `go vet` clean, and `golangci-lint run` green. Run before every PR.
- **Effective Go + Go Code Review Comments** are the style authority. When in doubt, match the standard library.

Naming:

- Packages: short, lowercase, no underscores or camelCase (`gmail`, not `gmailClient`). The package name is part of the API — avoid stutter (`gmail.Client`, not `gmail.GmailClient`).
- Exported identifiers carry doc comments starting with the identifier name. Keep unexported anything that doesn't need to be public.
- Interfaces describing behavior end in `-er` (`Indexer`, `Embedder`). Sentinel errors are `ErrFoo`; error types are `FooError`.
- Receivers are short and consistent (`func (c *Client) ...`), never `this` or `self`.

Design:

- **Accept interfaces, return concrete types.** Define interfaces at the consumer, not the producer.
- **Zero-value useful** where practical; otherwise provide a `New…` constructor that validates its inputs and returns `(*T, error)`.
- Keep functions small and single-purpose; prefer early returns over deep nesting.

## Error handling

- Wrap with context and `%w`: `fmt.Errorf("index messages: %w", err)`. Never discard an error with `_` unless it is provably safe, and say why in a comment.
- Inspect with `errors.Is` / `errors.As`, never string matching.
- Define sentinel errors (`var ErrNotFound = errors.New("not found")`) for conditions callers branch on.
- **No `panic` in library code.** Panic only for truly unreachable states; recover at goroutine boundaries if a panic could otherwise crash the server.
- Validate and bound every external input (Gmail payloads, MCP tool params) before it propagates inward.

## Context & concurrency

- `context.Context` is the first parameter of any function doing I/O: `func (s *Store) Get(ctx context.Context, id string)`. Propagate it; never store it in a struct.
- Honor cancellation and deadlines on every Gmail call, DB query, and Ollama request.
- The indexer is a bounded worker pool (goroutines + channels) behind a `golang.org/x/time/rate` limiter. Use `errgroup` for fan-out that must collect errors. No unbounded goroutine spawning.
- Guard shared state with the right primitive (`sync.Mutex`, `atomic`); the build must pass `go test -race`.

## Logging (`log/slog`)

- Structured logging only. JSON handler in production, text in dev; level from `LOG_LEVEL`.
- One log line per MCP tool call: tool name, a **summary** of params (never raw bodies), duration in ms, outcome. Thread a correlation/request ID through `context.Context` so a request is traceable end to end.
- **Never log PII or secrets.** Log message IDs and counts — never subjects, bodies, or email addresses. Redact tokens and keys. This is the most important rule in the repo: the data source is personal mail.
- **Observability is part of the system, not an afterthought.** The code emits structured logs and exposes Prometheus metrics, staying agnostic to where they go. The `deploy/` compose stack runs **Loki + Prometheus + Grafana** — brought up locally to dogfood dashboards during development and run always-on in the homelab for production (which is *why* production uses the JSON handler: Loki ingests it). Instrument handlers as they're written, never retrofit. See `docs/` runbooks for the stack.

## Persistence (Postgres + pgx)

- **Parameterized queries only** — bound parameters via `pgx`. Never string-concatenate SQL.
- Schema changes are forward-only `golang-migrate` migrations in `internal/store/migrations/`, paired `.up.sql` / `.down.sql`. Never edit a shipped migration; add a new one.
- Indexing is **idempotent** — re-running over the same mail must not duplicate rows (upsert on natural keys).
- Sync is incremental via Gmail `historyId`, persisted in `sync_state`; a `404` from the history API triggers a full resync.
- Embeddings are `vector(768)` (`nomic-embed-text`) with an HNSW index for similarity search.

## MCP tool conventions

- Each tool has a typed input and output struct with a clear JSON schema; the SDK handles JSON-RPC.
- **Validate and bound every parameter** (result limits, date ranges, query length) before it reaches the DB. Reject out-of-range input with a typed error, don't clamp silently.
- Tools are read-only over the index; they never mutate Gmail.
- Register tools in `internal/mcp`; keep tool handlers thin — delegate to `store`/`graph`/`embed`.

## Configuration & secrets

- All config flows through a single validated `Config` struct loaded in `internal/config` from environment / `.env`. Fail fast on missing or malformed values at startup.
- Secrets never live in the binary or the repo. The OAuth refresh token is cached `0600` (owner-only), never committed, never logged.
- `.env`, `*.pem`, `token.json`, `credentials.json` are gitignored. `.env.example` documents every required key.

## Security & privacy (non-negotiable)

- **Least privilege:** request `gmail.readonly` only — no write/send scopes.
- **Never log PII** (see Logging).
- **Parameterized SQL only** (see Persistence).
- **Authenticated transport:** the local stdio transport is trusted; the HTTP/SSE transport requires a bearer token (or mTLS) before any tool runs, with inbound per-client rate limiting and TLS terminated at a reverse proxy. The networked endpoint is never exposed unauthenticated on the LAN.

## Testing

- **Table-driven tests** with `t.Run` subtests are the default. Keep cases as a slice of structs with a `name`.
- Run `go test ./...` and `go test -race ./...`; the race detector is mandatory given the concurrent indexer.
- Unit-test pure logic (header parsing, graph computation) with no external services. Gate tests that need Postgres/Ollama behind a build tag or testcontainers, so the default `go test ./...` stays hermetic and fast.
- Use golden files for stable serialized output. Mock external boundaries (Gmail, Ollama) at the interface, not by hitting the network.
- Tests, structured logging, and input validation are written **alongside** the code, never retrofitted.

## Git workflow

- **GitHub Flow:** single `main`, short-lived `type/topic` branches via PR (`feat/`, `fix/`, `docs/`, `refactor/`, `chore/`, `test/`). Never commit directly to `main`. Full detail in [`docs/branching.md`](docs/branching.md).
- **Conventional Commits:** `type(scope): summary`, imperative subject under ~72 chars; body explains the *why* with a bulleted *what*.
- **Vertical slices:** every commit leaves the tree buildable and the tests green.
- SemVer tags on `main`; stay on `0.x` until genuinely stable.

## Before opening a PR

```bash
gofmt -l .          # must print nothing
go vet ./...        # must be clean
golangci-lint run   # must be green
go build ./...      # must build
go test -race ./... # must pass
```

## Commands

```bash
go build ./...                       # build
go test ./...                        # run tests
go test -race ./...                  # tests with the race detector
go vet ./...                         # static checks

go run ./cmd/server auth             # cache OAuth refresh token
go run ./cmd/server index --limit N  # backfill / incremental index
go run ./cmd/server serve            # start the MCP server
```

## References

- `README.md` — public overview and phase roadmap.
- `docs/branching.md` — branching and commit convention.
- `docs/` — architecture notes and runbooks.
