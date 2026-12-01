# GORM

Floor: `gorm.io/gorm` v1.30.0 or later, for the generics API. Checked against v1.31.2.

## Principles

- Open one `*gorm.DB` in `main` with `TranslateError: true`, and pass it as a dependency. Set `SetMaxOpenConns` on `db.DB()`; `database/sql` has no limit by default.
- New code uses the generics API, `gorm.G[T](db)`. It takes `ctx` and returns the error, as GORM recommends. In a package that uses the chain API, keep the chain API.
- Start every chain-API call with `db.WithContext(ctx)`. Without it, the query ignores cancellation.
- With the chain API, call `.Session(&gorm.Session{})` before you reuse a partly built query. Otherwise the conditions add up.
- `First` and `Take` return `gorm.ErrRecordNotFound`; `Find` returns no error when nothing matches. The store converts not-found to its own `ErrNotFound`.
- For an update or delete by ID, treat `RowsAffected == 0` as not found.
- `Updates` with a struct skips zero values. To set `0`, `false` or `""`, use a map or name the columns with `Select`. Do not update with `Save`: it writes every column and inserts when the key is zero.
- Run a transaction with `db.Transaction(func(tx *gorm.DB) error { ... })`, and use only `tx` inside it. Return an error to roll back.
- Load related rows with `Preload` or `Joins`. Do not query inside a loop over parent rows.
- Pass user input only as `?` arguments. `Order`, `Select`, `Group` and `Table` do not escape their input, so map user-chosen names through an allow-list.
- Change a production schema with versioned migration files. Use `AutoMigrate` only in tests and prototypes.
- Embed `gorm.Model` only when you want soft delete. Its `DeletedAt` field changes every query and delete.
- Do not put business logic or I/O in GORM hooks. Call it from the code that writes.
- Log with `logger.NewSlogLogger` and `ParameterizedQueries: true`, so query values stay out of the logs.
- Test against Postgres in a container. Do not mock GORM, and do not use SQLite as a stand-in.
