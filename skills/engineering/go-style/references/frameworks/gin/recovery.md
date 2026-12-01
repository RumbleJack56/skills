# Gin recovery

Gin's recovery middleware is Gin's documented way to keep the server running after a panic. Inside the Gin chain it replaces the SKILL.md rule "do not `recover`". Outside the chain, that rule holds.

- `gin.New()` has no recovery. Add exactly one recovery middleware to every engine. Without it, the client gets a closed connection and no status.
- Recovery catches panics only in the handlers after it. Register in this order: request ID, tracing, access log, recovery, error middleware, then the rest.
- A custom recovery handler calls `c.Abort*` on every path. Otherwise the next handler runs: a panic in auth middleware still runs the protected route.
- Use `gin.CustomRecoveryWithWriter(nil, handler)` and log the panic in the handler with `slog`. The default log is colored text on stderr, and on a client disconnect it writes the request headers with cookies unmasked.
- If `c.Writer.Written()` is true, the status is already sent. Log the panic and call `c.Abort()` only.
- A client disconnect (`EPIPE`, `ECONNRESET`) does not reach your handler. Gin adds it to `c.Errors` and keeps the status, often 200. Log it at info level; it is not a server error.
- Recovery does not cover goroutines that a handler starts. A panic there stops the process.
- Do not call `recover` in handlers, services or stores, and do not panic to return an HTTP error. Call `c.Error(err)`.

The recovery middleware:
```go
func recovery(log *slog.Logger) gin.HandlerFunc {
	return gin.CustomRecoveryWithWriter(nil, func(c *gin.Context, rec any) {
		log.ErrorContext(c.Request.Context(), "panic", slog.Any("panic", rec),
			slog.String("route", c.FullPath()), slog.String("stack", string(debug.Stack())))
		if c.Writer.Written() {
			c.Abort()
			return
		}
		c.AbortWithStatusJSON(http.StatusInternalServerError, gin.H{"error": http.StatusText(http.StatusInternalServerError)})
	})
}
```

Test it through the router: add a route that panics, call `r.ServeHTTP`, and check the status and that later handlers did not run.
