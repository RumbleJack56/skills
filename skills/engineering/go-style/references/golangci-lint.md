# golangci-lint

The bundled config is `assets/golangci.yml` (golangci-lint v2). It adds to the `standard` set (errcheck, govet, ineffassign, staticcheck, unused) only linters that enforce a rule of this skill.

## What each linter checks

| Linter | Checks |
|---|---|
| govet | printf args, copied locks, lost `cancel`, unkeyed literals of other packages' types, struct tags |
| staticcheck | bugs, deprecated APIs, simplifications, error-string case (ST1005), receiver names (ST1006) |
| errcheck, nilerr | ignored errors; `return nil` after a failed error check |
| errorlint, errname | `errors.Is`/`errors.As` and `%w`; `ErrX` and `XError` names |
| revive | doc comments, initialisms, receiver names, `else` after `return`, `ctx` first, dot and blank imports |
| gosec | `math/rand` for secrets, injection, file modes (off in `_test.go`) |
| bodyclose, noctx | unclosed response bodies; HTTP requests without a context |
| recvcheck, nakedret | mixed receiver kinds; naked returns in functions over 10 lines |
| thelper, usetesting | `t.Helper()` first and `ctx` before `t`; `t.TempDir`, `t.Setenv`, `t.Context` in tests |
| nolintlint | `//nolint` without a linter name or a reason |
| unconvert, usestdlibvars, misspell | needless conversions; `http.MethodGet` and similar constants; spelling |
| formatters: gofmt, goimports | layout, `gofmt -s` simplifications, `interface{}` to `any`, unused and ungrouped imports |

## Changing the config

- Do not set `default: all`. New releases then add linters that fail unchanged code, and some contradict this guide (`varnamelen`, `exhaustruct`, `wsl`).
- Add one linter at a time. Fix or justify each finding, and write in a comment which rule the linter enforces.
- revive runs its default rules, which include `unused-parameter`. When a function must match a signature (a handler, an interface method), name the unused parameter `_`.

## Handling a finding

1. Read the finding and `golangci-lint help linters`. Most findings are real.
2. Fix the code.
3. For a false positive on one line, add `//nolint:<linter> // <reason>`. nolintlint rejects it without both parts.
4. If a rule is wrong for the whole project, ask the user. Then change `.golangci.yml` with a comment and record the decision in `docs/go-style.md`.

## Adopting in an existing codebase

- Run `make fmt` and `go fix ./...` once, in a commit of their own.
- Lint only new code at first: `golangci-lint run --new-from-merge-base=origin/main`. Fix old code when you touch it.
