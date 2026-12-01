# Gin

Floor: `github.com/gin-gonic/gin` v1.12.0 or later. Checked against v1.12.0.
gin-contrib packages were checked at their latest releases (timeout, graceful, slog v1.2.5; cache v1.4.9; sessions v1.1.4; requestid v1.0.10; sse v1.2.1). Those releases need Go 1.26.10 or later.

| Read | When you |
|---|---|
| [recovery.md](recovery.md) | add, remove or change panic recovery, or a panic gives a closed connection, a 200 or a stack in the logs |
| [middleware.md](middleware.md) | write or order middleware, or add a request ID, access log, request deadline, graceful shutdown, sessions, caching or server-sent events |

## Principles

- Run the engine inside an `http.Server` with `ReadHeaderTimeout`, and stop it with `srv.Shutdown`. `r.Run` sets no timeouts and cannot shut down.
- Build the engine with `gin.New()` and add the middleware you need. `gin.Default()` adds a text logger and the default recovery.
- Call `SetTrustedProxies` with your proxy addresses, or with `nil` when no proxy is in front. By default Gin trusts every address, so a client can set its own `c.ClientIP()`.
- Register global middleware before the first route. Put auth on the route group that needs it.
- After `c.Abort` or `c.AbortWithStatus*`, `return`. Abort stops only the handlers that come later.
- Pass `c.Request.Context()` down. `*gin.Context` compiles as a `context.Context`, but by default it never cancels.
- Do not pass `*gin.Context` below the handler or into a goroutine. Gin reuses it after the handler returns.
- Bind with `ShouldBind*` into a request struct, and write the 400 yourself. `Bind*` writes a plain-text 400 first, and a database model as the target lets clients set fields such as `ID`.
- `binding:"required"` rejects the zero value. For a `bool` or number where zero is valid, use a pointer field.
- Limit each request body with `http.MaxBytesReader`. Gin sets no limit.
- `c.Error(err)` only records the error. Without an error middleware, the client gets 200 and an empty body.
- Handlers call `c.Error(err)` and return. One error middleware reads `c.Errors` after `c.Next()`, maps the error to a status, writes the response and logs once.
- Log every failed request. A 4xx is a client-side issue, so log it at info level, not error, and remove it from `c.Errors` so tracing does not mark the span as an error.
- Do not send internal error text to the client. Gin's error-middleware example sends `err.Error()`; Gin's security guide forbids it.

The error middleware, registered after recovery:
```go
func errorMiddleware(log *slog.Logger) gin.HandlerFunc {
	return func(c *gin.Context) {
		c.Next()
		e := c.Errors.Last()
		if e == nil || c.Writer.Written() {
			return
		}
		status := statusFor(e.Err)
		level := slog.LevelError
		if status < http.StatusInternalServerError {
			level = slog.LevelInfo
			c.Errors = c.Errors[:0]
		}
		log.LogAttrs(c.Request.Context(), level, "request failed", slog.Int("status", status), slog.Any("err", e.Err))
		c.JSON(status, gin.H{"error": http.StatusText(status)})
	}
}
```

- Hold handler dependencies in a struct, and make the handlers its methods. Do not use package variables or `c.Set` for dependencies.
- Build the router in a function that takes the dependencies. Tests then call `r.ServeHTTP` on the same router with `httptest.NewRecorder`.
- Set `gin.SetMode` once in `main` (`gin.TestMode` in `TestMain`). Mode and binding flags are package-level settings.
- In logs and metrics, use the route from `c.FullPath()`, not the raw path.
