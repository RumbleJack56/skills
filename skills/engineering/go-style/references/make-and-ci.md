# Make and CI

`assets/Makefile` holds every command and tool version. `assets/ci.yml` runs `make ci`, so CI and local runs match.

## Targets

| Target | Notes |
|---|---|
| `fmt` | Rewrites files. Run before you commit. |
| `fmt-check` | Prints the diff and fails. CI uses it. |
| `lint` | `golangci-lint run` with `.golangci.yml`. |
| `test` | `-race -shuffle=on`. Rerun a failing order with `-shuffle=<seed>` from the output. |
| `cover` | Writes `coverage.out`. Open it with `go tool cover -html=coverage.out`. |
| `vuln` | Fails on known vulnerabilities in code you call. It also lists ones you do not call, for information. |
| `tidy-check`, `fix-check` | Print the `go mod tidy` or `go fix` diff and fail. Fix with `go mod tidy` or `go fix ./...`. |
| `ci` | All six gates, cheapest first; `vuln` is last because it needs the network. |
| `tools`, `clean` | Download the pinned golangci-lint into `.bin/`; remove `.bin/` and `coverage.out`. |

## Tools

- golangci-lint: the Makefile runs the official install script from the same release tag and keeps the binary as `.bin/golangci-lint-<version>`. Its maintainers advise against `go install` and `go tool` for it.
- govulncheck: `go run golang.org/x/vuln/cmd/govulncheck@<version>`. It adds nothing to `go.mod`.
- Code generators (`stringer`, `mockgen`, `protoc-gen-go`): `go get -tool <pkg>@<version>` (Go 1.24+), then `go tool <name>`, usually in a `//go:generate` line.
- To update a tool, change its version in one place, run `make ci`, and commit the bump alone.

## Failures outside the code

| Symptom | Fix |
|---|---|
| `-race requires cgo` | Install a C compiler (`gcc`). macOS does not need one. |
| `fix-check` fails on code you did not change | Run `go fix ./...` once and commit it alone. A new Go version adds fixers. |
| `vuln` fails offline | Run it in CI and say so under "Not run". |
| `bash: not found` | The Makefile uses bash for `pipefail`. Install bash. |

## CI

- `ci.yml` installs Go from `go.mod`, caches modules and builds (the `setup-go` default) and runs `make ci` with read-only permissions.
- If the default branch is not `main`, change `branches` in `ci.yml`.
- Actions are pinned to major tags. Pin them to commit SHAs if the project requires it.
- For inline lint annotations on pull requests, replace the lint step with `golangci/golangci-lint-action@v9`, pinned to the Makefile's golangci-lint version.
- On other CI systems, keep the same steps: install Go from `go.mod`, cache the module and build caches, run `make ci`.

## Local hooks

- A pre-commit hook may run `make fmt-check lint`. Keep `test` and `vuln` out of it; slow hooks get skipped.
- Add `.bin/` and `coverage.out` to `.gitignore`.
