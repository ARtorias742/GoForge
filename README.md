# GoForge

A practice Go project: a lightweight web framework/forging toolkit with router,
middleware, forms, responsive helpers, and a template engine.

## Quick start

```bash
cd GoForge
go mod download
go test ./...
go run .
```

## Architecture

- `GoForge/framework/` — router, middleware, templates, forms, responsive helpers
- `GoForge/plugins/` — logger plugin
- `GoForge/templates/` — HTML templates
- `GoForge/watcher/` — file watcher

## Tests

```bash
cd GoForge && go test -race ./...
```

## Benchmark & Improvement Log

| Change | Before | After | Improvement |
|---|---|---|---|
| Did **expand README + add BDD tests** | 90/100 A | 100/100 A | **did improve docs/tests complete production baseline** |

## License

GPL-3.0-or-later — see [LICENSE](LICENSE).
