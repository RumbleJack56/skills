# Testing tools

Semantics of specific test APIs. The general test rules are in `SKILL.md`.

## go-cmp

- Compare whole values with `cmp.Diff(want, got)` and print the diff after a newline: `t.Errorf("Load(%q) mismatch (-want +got):\n%s", path, diff)`. For simple values, `==`, `slices.Equal` and `maps.Equal` are enough.
- Adjust the comparison with options:

| Need | Option |
|---|---|
| Protocol buffer messages | `protocmp.Transform()` |
| Floats within a tolerance | `cmpopts.EquateApprox(0, 1e-9)` |
| Ignore a noisy field | `cmpopts.IgnoreFields(T{}, "UpdatedAt")` |
| Compare errors with `errors.Is` | `cmpopts.EquateErrors()` |
| Treat nil and empty as equal | `cmpopts.EquateEmpty()` |
| Unexported fields | `cmp.AllowUnexported(T{})`, or compare through exported methods |

- `cmp` panics on purpose when a comparison is unsafe, so use it only in tests. Do not use `reflect.DeepEqual`; it compares unexported fields.
- Protobuf text and JSON output is randomized on purpose. Parse it and compare the values.

## Table-driven tests

```go
func TestSplitLabels(t *testing.T) {
    tests := []struct {
        name  string
        input string
        want  []string
    }{
        {name: "two_labels", input: "api.example", want: []string{"api", "example"}},
        {name: "single_label", input: "localhost", want: []string{"localhost"}},
    }
    for _, tc := range tests {
        t.Run(tc.name, func(t *testing.T) {
            got, err := SplitLabels(tc.input)
            if err != nil {
                t.Fatalf("SplitLabels(%q) returned error: %v", tc.input, err)
            }
            if diff := cmp.Diff(tc.want, got); diff != "" {
                t.Errorf("SplitLabels(%q) mismatch (-want +got):\n%s", tc.input, diff)
            }
        })
    }
}
```

- Put error cases in a separate test function when they need different checks. Do not branch on row fields inside the loop.
- Run one case with `go test -run 'TestSplitLabels/two_labels'`. The runner turns spaces in names into underscores.
- `t.Parallel()` cannot be combined with `t.Setenv` or `t.Chdir` in the same test; the test panics.

## Test servers and fakes

- HTTP client: run the real client against `httptest.NewServer(handler)`. HTTP handler: call it with `httptest.NewRequest` and `httptest.NewRecorder`.
- gRPC: start an in-process server on `bufconn` (`google.golang.org/grpc/test/bufconn`) and dial it with the real client.
- Use fakes from the standard library first: `fstest.MapFS` for files, `iotest` for failing readers.
- When others implement your interface, ship a check like `fstest.TestFS`: `func ExercisePlayer(b *Board, p Player) error` in `<pkg>test`. Their test decides to fail.

## Setup and cleanup

- `t.TempDir()`, `t.Setenv()`, `t.Chdir()` (Go 1.24+) and `t.Context()` (Go 1.24+) clean up after themselves. Register anything else with `t.Cleanup`.
- `t.Context()` is canceled before cleanup functions run. In a cleanup, use `context.WithoutCancel(ctx)`.
- Share expensive setup that needs no teardown with `sync.OnceValues` (Go 1.21+) inside the helper.
- Use `TestMain` only when every test in the package needs one setup with teardown. Return from it after `m.Run()`; deferred teardown then runs (Go 1.15+):

```go
func TestMain(m *testing.M) {
    db, err := startTestDB()
    if err != nil {
        log.Fatalf("Setup: start test database: %v", err)
    }
    defer db.Close()
    m.Run()
}
```

- Put test input files in `testdata/`. The go tool ignores that directory in builds.

## Fuzzing

Fuzz every function that parses input from outside the program: URLs, headers, files, wire formats.

```go
func FuzzParseShortCode(f *testing.F) {
    f.Add("abc123")
    f.Add("")
    f.Fuzz(func(t *testing.T, s string) {
        code, err := ParseShortCode(s)
        if err != nil {
            return
        }
        again, err := ParseShortCode(code.String())
        if err != nil || again != code {
            t.Errorf("ParseShortCode(%q).String() = %q does not parse back to the same code", s, code.String())
        }
    })
}
```

- Fuzz in the package directory with `go test -fuzz='^FuzzParseShortCode$' -fuzztime=30s`. The pattern must match one fuzz test.
- Plain `go test` runs only the seeds and the saved failures in `testdata/fuzz/`. Commit that directory.

## Benchmarks

- Write `for b.Loop() { ... }` (Go 1.24+). It keeps setup out of the timing and keeps the compiler from removing the work.
- Run `go test -bench=. -benchmem -count=10` before and after a change, and compare the outputs with `benchstat` (`golang.org/x/perf/cmd/benchstat`).

## synctest

- Test code with timers, timeouts or tickers inside `synctest.Test(t, func(t *testing.T) { ... })` (Go 1.25+). Time inside is fake and advances only when every goroutine is blocked.
- Call `synctest.Wait()` to let the other goroutines in the bubble finish their work. Do not use `time.Sleep` to wait for goroutines.

## Coverage

- Use `make cover` to find untested paths. High coverage from interaction tests can still miss every bug.
