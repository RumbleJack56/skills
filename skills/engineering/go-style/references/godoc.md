# Godoc

How `go doc` and pkg.go.dev read comments and examples. Preview with `go doc <pkg>.<Name>` before you finish.

## Comment form

- The name may follow "A", "An" or "The": `// A Request represents a request to run a command.`
- End-of-line comments on struct fields may be phrases. Put defaults there: `Retries int // default: 3`.
- Start unexported doc comments with the name too, so exporting later is a rename.
- Write one package comment, `// Package x ...`, directly above `package x` with no blank line. Put a long one in `doc.go`.
- For `package main`, start with `// Command <name>` and show a sample command line.
- Put notes for maintainers after the imports. Godoc does not show them.

## Markup (Go 1.19+)

| Result | Write |
|---|---|
| Paragraph break | a line with only `//` |
| Heading | `// # Heading`: one line, capitalized, no final period, with `//` lines above and below |
| List | `//   - item` |
| Code block | lines indented one extra tab after `//` |
| Link to a symbol | `[Name]`, `[pkg.Name]`, `[*bytes.Buffer]` |
| Link to a URL | `[text]` in the text and `// [text]: https://...` at the end |

## Runnable examples

```go
func ExampleConfig_WriteTo() {
    cfg := &config.Config{Name: "example"}
    if _, err := cfg.WriteTo(os.Stdout); err != nil {
        log.Fatal(err)
    }
    // Output:
    // {"name":"example"}
}
```

- Names attach the example to a symbol: `Example` (package), `ExampleT` (type), `ExampleT_Method` (method). Add a lowercase suffix for variants: `ExampleT_Method_retry`.
- `go test` runs an example only when it has an `// Output:` comment. Add one whenever the output is stable.
- Write examples in the external `_test` package, so they show the import a user needs.
