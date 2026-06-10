# Branching Convention

threadweave uses **GitHub Flow** — a single long-lived `main` branch plus short-lived, type-prefixed branches merged through pull requests. It's the modern default for solo and small-team work. This document is the source of truth; keep it in sync with the Notion Docs/Runbooks copy.

## Branch model

### The one permanent branch

`main` is the only long-lived branch. It is always in a known-good, runnable state. You never commit to it directly — every change arrives through a reviewed pull request, and release versions are marked with tags on `main`.

### Short-lived branches

All work happens on a short-lived branch cut from `main`, then merged back via PR and deleted. Name branches `type/topic`, where `type` matches the Conventional Commit type of the work:

```
feat/gmail-pull
feat/postgres-store
feat/relationship-graph
fix/historyid-404-resync
docs/branching-convention
refactor/store-query-layer
chore/ci-go-test
```

| Prefix      | For                                              |
| ----------- | ------------------------------------------------ |
| `feat/`     | a new feature or capability                      |
| `fix/`      | a bug fix                                         |
| `docs/`     | documentation only                               |
| `refactor/` | code change that neither fixes a bug nor adds a feature |
| `chore/`    | tooling, deps, CI, config                         |
| `test/`     | adding or reworking tests                         |

Keep each branch scoped to one coherent change so it reviews and merges on its own. Several branches in flight at once is fine — that's normal feature-based work; `main` is the shared integration point.

## Lifecycle of one change

```bash
# 1. Start from an up-to-date main
git checkout main
git pull
git checkout -b feat/postgres-store

# ... work, committing in small vertical slices ...

# 2. Push and open a pull request against main
git push -u origin feat/postgres-store
# open the PR on GitHub, let CI run, review, then merge

# 3. After merge, clean up
git checkout main
git pull
git branch -d feat/postgres-store
```

## Conventions

- **Everything goes through a pull request.** No direct commits to `main`, even solo — the PR is where CI runs and where you get a diff to review your own work against.
- **Conventional Commits** for every message: `type(scope): summary`, e.g. `feat(store): add idempotent message upsert`. Types: `feat`, `fix`, `docs`, `refactor`, `chore`, `test`, `perf`, `build`, `ci`. Keep the subject imperative and under ~72 chars; use the body for the *why* and a bulleted *what*.
- **Commit in vertical slices** — each commit should leave the branch in a coherent state, not a half-typed function.
- **Keep branches short-lived.** Merge within a day or two where possible. The longer a branch lives, the more it drifts from `main` and the bigger the merge conflict; pull `main` in periodically (`git merge main`) if it must live longer.
- **One topic per branch.** Don't reuse a single branch across several unrelated PRs — cut a fresh branch per change so history stays legible.

## Versioning & releases

SemVer, tagged on `main`. Cut a release when a coherent set of features has landed — minor bump (`0.2.0` → `0.3.0`) for new capabilities, patch (`0.2.0` → `0.2.1`) for fixes. Stay on the `0.x` line — which signals "pre-stable, the API may still change" — until the project is genuinely usable, then tag `v1.0.0`.

```bash
git checkout main
git pull
git tag -a v0.2.0 -m "Persistent Gmail store + indexing"
git push origin v0.2.0
```

Optionally cut a GitHub Release from the tag with notes generated from the merged PRs.

## Protect `main`

On a public portfolio repo, turn on branch protection for `main`:

- Require a pull request before merging.
- Require status checks (CI: lint + `go test`) to pass.
- Disallow direct pushes.

This makes the "everything via PR" rule structural rather than a thing you have to remember.

## Why GitHub Flow

GitHub Flow is the workflow most modern teams use: one always-deployable trunk plus short-lived branches, with CI and pull-request review carrying the weight that Git Flow's extra long-lived branches used to. It keeps history legible and matches how this project is actually built — one capability at a time, several in flight.
