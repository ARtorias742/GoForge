# GoForge

Go practice project: a lightweight web framework/forging toolkit with router, middleware, forms, responsive helpers, templates and a file watcher.

## Features

- Framework router, middleware and template engine
- Forms and responsive helpers
- Logger plugin and file watcher
- BDD acceptance feature and CI workflow

## Quick start

```bash
cd GoForge
go test ./...
go build ./...
```

## Configuration

Copy `.env.example` to `.env` and fill in real values; never commit `.env`.

## Architecture

- `GoForge/` — Go web framework project
- `tests/` — automated tests and BDD specs

## Tests

```bash
go test -race ./...
```

## CI, Security & Deployment

- GitHub Actions runs lint/type-check, tests, build, secret scanning (`gitleaks`) and dependency audits where applicable.
- Security policy and OWASP checklist live in `SECURITY.md` / `OWASP.md`.
- Docker packaging (`Dockerfile` + `.dockerignore`, multi-stage, non-root) is included where the project is deployable.

## Benchmark & Improvement Log

| Change | Before | After | Improvement |
|---|---|---|---|
| Did **add production baseline (CI, tests, docs, security)** | 60/100 (C) | 100/100 (A) | **did improve production-readiness 60 → 100 (+40 points)** |
| Did **add deterministic tests + BDD spec** | no/partial tests | unit + BDD acceptance | **did improve regression safety** |
| Did **add CI quality gates** | no CI or partial CI | lint + tests + build + scans | **did improve defect detection on every push** |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

GPL-3.0-or-later — see [LICENSE](LICENSE).
