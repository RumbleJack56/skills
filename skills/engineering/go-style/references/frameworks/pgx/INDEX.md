# pgx

Floor: `github.com/jackc/pgx/v5` v5.13.0 or later, for security fixes. Checked against v5.13.0.

## Principles

- Use `pgxpool` in servers. A `*pgx.Conn` is one connection and is not safe for concurrent use.
- Create the pool once in `main` with `pgxpool.ParseConfig` and `pgxpool.NewWithConfig`, then call `Ping`. The pool does not connect until first use.
- Set `MaxConns` so that MaxConns × instances stays below the Postgres `max_connections`.
- Stop every goroutine that uses the pool, such as a LISTEN loop, before `pool.Close()`. `Close` waits until every connection returns.
- Read rows with `pgx.CollectRows` and `pgx.RowToStructByName`. They close the rows and check `rows.Err()`.
- Match a column against a slice with `= ANY($1)`. `IN ($1)` does not expand a slice.
- In the store, convert `pgx.ErrNoRows` to your own `ErrNotFound`. After `Exec`, check `tag.RowsAffected()` to find a missing row.
- Get a Postgres error with `errors.As(err, &pgErr)`, where `pgErr` is a `*pgconn.PgError`, and compare `pgErr.Code` with `pgerrcode` constants. Do not send `pgErr.Detail` to clients; it can hold row values.
- Run a transaction with `pgx.BeginFunc`. It commits, or rolls back when the function returns an error. Inside it, run every statement on `tx`.
- Register custom types, such as enums and decimals, in `AfterConnect`, so every pooled connection has them.
- Store money as `numeric` and use a decimal type in Go. Never use `float64` for money.
- Insert many rows with `CopyFrom`.
- Behind PgBouncer in transaction mode, set `DefaultQueryExecMode` to `QueryExecModeExec` unless PgBouncer supports prepared statements (1.21+).
- Test SQL against Postgres in a container. Do not use pgxmock to test queries; it checks calls, not data.
