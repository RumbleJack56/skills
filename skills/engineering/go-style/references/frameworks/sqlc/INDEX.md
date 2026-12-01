# sqlc

Floor: sqlc v1.31.1 or later, with pgx v5. Checked against sqlc v1.31.1 and pgx v5.13.0.

## Principles

- In `sqlc.yaml`, set `sql_package: "pgx/v5"` and point `schema` at the migrations directory. sqlc reads those files in name order, so zero-pad numbered names (`0009_`, `0010_`).
- Pin the sqlc version and commit the generated code. Do not edit generated files; change the SQL or `sqlc.yaml` and generate again. `sqlc diff` shows when they are out of date.
- Use `:one` for one row, `:many` for a list, and `:execrows` for an `UPDATE` or `DELETE` that may match no row. `:exec` hides a missing row.
- Name parameters with `@name`. Unnamed parameters become fields such as `Column1`.
- `SELECT *` and `RETURNING *` are safe in query files. sqlc expands them to columns when it generates code.
- Use `sqlc.narg(name)` for a parameter that may be NULL, and `= ANY(@ids::bigint[])` for a list.
- Keep the generated package inside one store package. The store converts `pgx.ErrNoRows` and Postgres errors to its own errors, as in [pgx/INDEX.md](../pgx/INDEX.md).
- For a transaction, call `q.WithTx(tx)` inside `pgx.BeginFunc`, and use only the returned `Queries` inside it.
- When a consumer needs a test double, set `emit_interface: true` and use the generated `Querier`. Do not write a repository interface by hand.
- Test store code against Postgres in a container with the migrations applied.

A query file:
```sql
-- name: GetOrder :one
SELECT * FROM orders WHERE id = @id;

-- name: ArchiveOrder :execrows
UPDATE orders SET archived_at = now() WHERE id = @id;
```
