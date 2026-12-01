---
name: go-style
description: "Google-style Go and the tools that enforce it. Gives rules for naming, errors, APIs, concurrency, documentation and tests, and sets up the gates: formatters, golangci-lint v2, govulncheck, the race detector, a Makefile and GitHub Actions. Also covers Gin, GORM, pgx, sqlc and OpenTelemetry. Use whenever you write, review, refactor, test or lint Go code (.go files, go.mod, _test.go), name Go identifiers or packages, handle or wrap errors, design a Go API, add goroutines or context, or set up a Go Makefile, linting or CI, even if the user does not say 'style'. Also use for 'idiomatic Go', 'Go best practices', 'golangci-lint config', 'Go Makefile', 'table-driven tests', 'fuzz test', 'Effective Go', 'Go code review' or 'readability review'."
---

# Go Style

Write Go that a reader understands at the first read. Prove it with the gates.
Sources: the Google Go Style Guide, Style Decisions and Best Practices; Effective Go; the Google Testing Blog.
Where this guide is silent, match the nearby code. Do not copy a rule-breaking pattern into new files or APIs.

## Definitions

| Term | Definition |
|---|---|
| Reader | The next person who changes the code, without its author. |
| Least mechanism | The first that works: a language feature, the standard library, an existing dependency, new code. |
| Gate | A `make` target that must pass: `fmt-check`, `tidy-check`, `fix-check`, `lint`, `test`, `vuln`. `make ci` runs all six. |

## Where things live

| Directory | Committed? | Use |
|---|---|---|
| `.scratchpad/go-style/` | No | Lint output, coverage profiles, review notes. |
| `docs/go-style.md` | Yes | A deviation from this guide that the project chose. Ask first. |
| `.mynotes/` | No | Not used. |

Before you write to `.scratchpad/`, run `git check-ignore -q .scratchpad/`. If it fails, add `.scratchpad/` and `.mynotes/` to `.gitignore`. Tell the user.
Put Go source, the Makefile, `.golangci.yml` and CI files where the project keeps them.

## Workflow

1. **Read** `go.mod` for the Go version, `.golangci.yml`, the `Makefile` and one nearby file of the same kind.
2. **Check** with `make ci`, and change the code until it passes. Without a Makefile, run `go vet ./...` and `go test -race ./...`, and treat any file that `gofmt -l .` prints as a failure.
3. **Report** in the [Report](#report) format.

## Priorities

When rules conflict, the higher one wins:

1. **Clarity.** The reader can tell what the code does and why. Names say what; comments say why.
2. **Simplicity.** Use least mechanism. Add complexity only for a measured need, and comment it.
3. **Concision.** Remove repetition, extra syntax, opaque names and needless abstraction. Keep what the reader needs.
4. **Maintainability.** Make the next change easy and safe: few dependencies, no surprising side effects, tests with clear failures.
5. **Consistency.** Match the package, then the project, then this guide.

## Rules

The gates already enforce formatting, import cleanup, error-string case, `any`, receiver kinds, keyed literals, `defer cancel()` and doc comment presence. The rules below cover what the gates cannot see.

### Layout

- There is no line length limit. If a line is too long, extract a variable or a function. Do not wrap a signature, an `if` condition or a string literal.
- Extract a condition into named variables only when evaluation order does not matter (`p != nil && p.ok` must stay one expression).
- Handle errors and edge cases first, and return. Keep the normal path unindented.
- Declare a variable before the `if` when the code after the `if` uses it.
- `:=` in an inner block declares a new variable that hides the outer one. To update the outer one, declare the other results first and assign with `=`.
- `break` in a `switch` or `select` leaves only that statement. Use a labeled `break` to leave the loop.
- Group imports: standard library, then all others. Put blank imports (`_`) only in `main` and tests, except `embed`.
- When code looks like a common idiom but differs, say so in a comment: `if err == nil { // if NO error`.

### Naming

- Judge a name at its call site. Make it longer as its scope grows and shorter as its use grows.
- Do not repeat what the call site shows: the package (`widget.New`), receiver (`c.WriteTo`), type (`users`) or context (`count` in `UserCount`).
- Drop words that fit any name: `data`, `info`, `value`, `object`, `manager`, `helper`.
- Do not drop letters to save typing (`Sbx` for `Sandbox`).
- A package name is one short lowercase word that says what the package provides. Split packages by feature. Avoid `util`, `common`, `helper`, `models`, `types` and layer packages (`services`, `repositories`).
- Do not give a local variable the name of an imported package (`url`, `path`).
- A receiver is one or two letters from its type, the same on every method. No `this` or `self`.
- An initialism has one case: `URL`, `userID`, `HTTPClient`. Mixed-case initialisms keep their spelling: `gRPC`, `iOS`; exported: `GRPC`, `IOS`.
- Name getters as nouns without `Get` (`JobName`) and actions as verbs (`WriteDetail`). Use `Fetch` or `Compute` for slow or remote work.
- Name constants by role, in MixedCaps: `MaxPacketSize`.
- Put shared test doubles in package `<pkg>test` and name them by behavior: `creditcardtest.Stub`, `creditcardtest.AlwaysDeclines`.

### Errors

- Exported functions return the `error` interface as the last result. A nil `*MyError` stored in an `error` is not nil.
- Act on every error: handle it, return it, or exit in `main`. Comment each `_` discard with the reason it cannot fail.
- After an error, treat the other results as unknown, unless the doc comment says otherwise.
- Wrap with the failed action and new facts only: `fmt.Errorf("load config: %w", err)`. No "failed to" or "unable to".
- Use `%w` when callers may inspect the cause, usually at the end of the message. Use `%v` at RPC, storage and public API boundaries.
- When callers must tell errors apart, export a sentinel (`ErrNotFound`) or an error type. Callers use `errors.Is` and `errors.As`, never the error text.
- Do not log an error you return.
- Log at error level only when someone must act. Use `log/slog` key-value attributes unless the project has its own logger.
- Report "not found" with `(v, ok bool)` or an error. Do not return `-1` as a signal.
- Do not panic for ordinary errors, and do not `recover` to keep a program alive. Use `MustX` functions only at program start-up and in test setup.
- In a library, return an error even for "impossible" states. In `main`, `log.Fatal` and `os.Exit` skip deferred calls, so call them after cleanup.

### Types and APIs

- Start with a concrete type. Add an interface only for two real implementations, a narrow view of a large type, or a protocol that many packages implement.
- The package that uses an interface defines it, with only the methods it calls.
- Return concrete types. Return an interface only for `error`, a choice between types at run time, or an import cycle.
- Libraries keep no mutable package-level state and define no flags. Callers create instances and pass them in.
- Make the zero value usable, or provide `New` that returns `*T`, plus an `error` if setup can fail.
- For many inputs, take an options struct as the last argument, with `ctx` first and outside it. Use variadic options only when most callers pass none and the options are many.
- Use a pointer receiver when the method changes the receiver, the type holds a lock, or the type is large. When in doubt, use a pointer.
- Pass small values and interfaces by value (`string`, `io.Reader`). Do not copy a value whose methods have pointer receivers, such as `bytes.Buffer`.
- Prefer nil slices (`var s []T`) and check `len(s) == 0`. Do not make an API depend on nil versus empty. Use `[]T{}` when JSON must print `[]`.
- Use generics only when two or more types use the code. Prefer an interface when types share behavior.
- Go has no one-type-per-file rule. Group code by topic so a maintainer can guess the file.

### Concurrency

- `ctx context.Context` is the first parameter. Store it in a struct only when an outside interface fixes the method signature. Never define a custom context type.
- Create a root context only in `main`, `init` and tests (`t.Context()`, Go 1.24+). HTTP handlers use `r.Context()`. Elsewhere, pass on the context you received.
- For work that must outlive the request, use `context.WithoutCancel(ctx)` (Go 1.21+). It keeps values and drops cancellation.
- Every goroutine has a visible end: `wg.Go` (Go 1.25+), `errgroup.Group` or a context it obeys. Document how a long-lived goroutine stops.
- Use `errgroup.WithContext` when goroutines can fail. `g.SetLimit(n)` bounds how many run at once.
- Prefer synchronous functions. The caller can add `go`; nobody can remove concurrency from inside an API.
- Use a channel to pass data or a signal, and a mutex to guard shared state. Give channel parameters a direction. Only the sender closes a channel.
- Declare a mutex as a value field directly above the fields it guards.
- Use `crypto/rand` for keys, tokens and IDs. Never `math/rand`.

### Documentation

- A doc comment is a full sentence that starts with the name: `// Encode writes ...`.
- Document what a caller cannot guess: required cleanup and returned error types. Document context or concurrency behavior only when it differs from the default: cancellation returns `ctx.Err()`, reads are safe to share, writes are not.

### Tests

- A good test fails when the code is broken (fidelity), passes when the code works (resilience), and points at the fault (precision).
- Test results (state). Check calls (interactions) only when their number or order is the behavior, such as one email sent.
- Use `testing` and `go-cmp`. Do not add assertion libraries or assertion helpers. If the project already uses one, keep it and record that in `docs/go-style.md`.
- A failure message names the function and input, then got and want: `Parse(%q) = %v, want %v`. Label diffs `(-want +got)`.
- Use `t.Error` to keep going and `t.Fatal` when the rest cannot run. Never call `t.Fatal` from a goroutine the test started.
- Write table-driven tests with keyed fields. Subtest names contain no spaces or slashes.
- Setup helpers call `t.Helper()` and `t.Fatal`. Check helpers return an error or a diff, and the test decides.
- Prefer real code, then a fake, then a stub. Test HTTP and RPC clients against a real test server, not a hand-written fake client.
- Each test sets up only what it needs and cleans up with `t.Cleanup`.

### Gates

- Pin every tool version in the Makefile. Never install `@latest` in CI.
- Copy missing files from `assets/` unchanged: `Makefile`, `golangci.yml` to `.golangci.yml`, `ci.yml` to `.github/workflows/ci.yml`. Ask before you replace a file.

## References

Each reference covers one tool. Read it only when the task uses that tool.

| File | Read it when you |
|---|---|
| [golangci-lint.md](references/golangci-lint.md) | change `.golangci.yml`, add a linter, suppress or explain a finding, or lint an old codebase |
| [make-and-ci.md](references/make-and-ci.md) | add or change a Make target, install or pin a tool, set up CI or a pre-commit hook, or a gate fails for a reason outside the code |
| [testing-tools.md](references/testing-tools.md) | use `go-cmp` options, `httptest`, `TestMain` or shared setup, fuzzing, benchmarks, `synctest` or coverage |
| [godoc.md](references/godoc.md) | write doc comment markup (headings, lists, links), a package comment, or an `Example` function |
| [frameworks/INDEX.md](references/frameworks/INDEX.md) | start a new service or database layer, or the project uses Gin, GORM, pgx, sqlc or OpenTelemetry |

## Report

End every Go change with this block. Omit empty lines.

```text
Changed:    <file: what changed>
Gates:      fmt-check ok | tidy-check ok | fix-check ok | lint ok | test ok | vuln ok
Not run:    <gate: why>
Deviations: <rule broken on purpose, or `//nolint` added, with the reason>
```
