# Gin middleware

How to write, order and test middleware, then one pattern for each common concern. A pattern applies whether you write the middleware or use a gin-contrib package. The last line of each pattern says where the package falls short.

## Design

- Write a middleware as a constructor that takes its dependencies and settings and returns `gin.HandlerFunc`. Check the settings in the constructor, at start-up.
- Code before `c.Next()` runs on the way in. Code after it runs on the way out and sees the final status and errors.
- On failure, call `c.Error(err)` and `c.Abort()`, then `return`. The error middleware writes the response.
- Put request-scoped values, such as the request ID or the user, in the request context with an unexported key type and a typed getter. Code below the handler cannot see values set with `c.Set`.
- To change the response, wrap `c.Writer` in a type that embeds `gin.ResponseWriter`, so `Status`, `Written`, `Size` and `Flush` keep working. A wrapper that buffers the body breaks streaming routes.
- Register in this order: request ID, tracing, access log, recovery, error middleware, request deadline. Put sessions and auth on route groups, and a response cache on single routes.
- Test each middleware with a small engine: the middleware, a stub handler and `r.ServeHTTP`. Check the status, the headers, and whether the stub ran. Run the tests with `-race`.

## Request ID

- Accept a client-sent ID only when it matches your format, for example at most 64 characters of letters, digits and `-`. Otherwise generate one with `crypto/rand`.
- Set the ID on the response header and in the request context. A `slog.Handler` then adds it to every log line from `ctx`.

```go
type requestIDKey struct{}

// RequestID returns the request ID that the requestID middleware stored in ctx.
func RequestID(ctx context.Context) string {
	id, _ := ctx.Value(requestIDKey{}).(string)
	return id
}

func requestID() gin.HandlerFunc {
	return func(c *gin.Context) {
		id := c.GetHeader("X-Request-ID")
		if !validRequestID(id) {
			id = rand.Text()
		}
		c.Header("X-Request-ID", id)
		c.Request = c.Request.WithContext(context.WithValue(c.Request.Context(), requestIDKey{}, id))
		c.Next()
	}
}
```

- gin-contrib/requestid copies the client value unchecked, keeps the ID out of the context, and stores its header name in a package variable. Write the middleware above, or add the check and the context value in its `WithHandler` and use one header name for every engine.

## Access log

- Log one line for every response after `c.Next()`, with the app's `*slog.Logger` and `InfoContext`: method, route from `c.FullPath()`, status, latency and size. Log it at info level, whatever the status; the error middleware writes the one error line for a 5xx.
- Do not log query strings, bodies, cookies, `Authorization` or error text in the access line.
- Skip noisy routes, such as health checks, by `c.FullPath()`. The raw path changes with the query and IDs.
- gin-contrib/slog: pass `WithLogger`, `WithClientErrorLevel(slog.LevelInfo)`, `WithServerErrorLevel(slog.LevelInfo)` and `WithSkipper`. It logs the raw query and the error text with no switch to turn them off, so write your own when a query can hold tokens or personal data.

## Request deadline

- Bound request work with a context deadline, and pass that `ctx` to every call. A deadline stops only code that takes `ctx`.

```go
func deadline(d time.Duration) gin.HandlerFunc {
	return func(c *gin.Context) {
		ctx, cancel := context.WithTimeout(c.Request.Context(), d)
		defer cancel()
		c.Request = c.Request.WithContext(ctx)
		c.Next()
	}
}
```

- Map `context.DeadlineExceeded` to 503 in the error middleware. 408 means the client was too slow to send the request, and some clients retry it.
- Keep `ReadHeaderTimeout` and `WriteTimeout` on the `http.Server` as the backstop for code that ignores `ctx`. To answer at the deadline whatever the handler does, wrap the engine in `http.TimeoutHandler`; it buffers, so keep stream routes out of it.
- Do not use gin-contrib/timeout. The client gets the response only when the handler ends, an error through the error middleware comes back as an empty 200, it races with `c.Set`, and in debug mode a panic sends the stack to the client.

## Graceful shutdown

- On SIGTERM, call `srv.Shutdown` with a timeout and wait for it to return before `run` returns. `http.ErrServerClosed` and `context.Canceled` are a normal stop.
- Stop in this order: the server, then background workers, then the database pool, then telemetry.
- `Shutdown` waits for running handlers but does not cancel them. A long handler, such as a stream, also watches a channel that `srv.RegisterOnShutdown` closes.

```go
srv := &http.Server{Addr: addr, Handler: r, ReadHeaderTimeout: 5 * time.Second}
errc := make(chan error, 1)
go func() { errc <- srv.ListenAndServe() }()
select {
case err := <-errc:
	return fmt.Errorf("serve: %w", err)
case <-ctx.Done():
}
sctx, cancel := context.WithTimeout(context.Background(), 20*time.Second)
defer cancel()
if err := srv.Shutdown(sctx); err != nil {
	return fmt.Errorf("shut down server: %w", err)
}
return nil
```

- Do not use gin-contrib/graceful. It adds nothing to `http.Server`, `RunWithContext` returns before requests drain, and `graceful.Default()` is `gin.Default()`.

## Sessions

- Load the signing key (32 or 64 random bytes) and the encryption key (32 bytes) from config. Never use a key from an example.
- Set every cookie option: `Path: "/"`, `MaxAge`, `Secure: true`, `HttpOnly: true`, `SameSite: http.SameSiteLaxMode`. An options value replaces all of them, so a partial value clears the rest.
- Save the session before you write the response, and handle the error. After the body is written, the cookie cannot be sent.
- Issue a new session ID at login, so a session planted before login is useless after it. gin-contrib/sessions cannot rotate the ID; check that your store can before you use it for login sessions.
- A cookie store cannot revoke a session at logout. Use a short `MaxAge`, or a server-side store when revocation matters.
- Store IDs in the session, not structs, and put the session middleware on the route group that uses it.

## Caching

- Cache data in the service or store, keyed by what the data depends on. Cache whole HTTP responses only on public routes that give every user the same response.
- Never cache responses on a route with auth, sessions or cookies. A cached `Set-Cookie` hands one user's session to the next user.
- A response cache keys on everything that changes the response (sorted query, `Accept`, `Accept-Language`), stores only GET responses with a 2xx status, and never stores per-request headers such as `Set-Cookie` and `X-Request-ID`.
- On a miss, let one request fill the entry and make the others wait, with `golang.org/x/sync/singleflight`.
- Give each cache call a deadline from `ctx`. When the cache fails, serve from the source.
- Prefer `Cache-Control` and `ETag` headers when a CDN or the browser can cache for you.
- gin-contrib/cache keys on the request URI only and replays every stored header. Use it only on public routes, with `CachePageWithoutHeader`, and invalidate by deleting each exact key.

## Server-sent events

- Write each event with `c.SSEvent` and flush it with `c.Writer.Flush()`. Without a flush the event waits in the buffer.
- Loop with `select` on `c.Request.Context().Done()`, the shutdown channel and your event source. Return when the client or the server goes away.
- Before each write, extend the write deadline with `http.NewResponseController(c.Writer).SetWriteDeadline`. The server `WriteTimeout` otherwise ends the stream.
- Keep stream routes out of the request deadline, gzip and any body-buffering middleware, and send `X-Accel-Buffering: no` for nginx.
- Only the handler goroutine writes to `c`. A producer goroutine gets `ctx` and a channel.
- Test streams against `httptest.NewServer`. `c.Stream` panics with `httptest.NewRecorder`, which is not an `http.CloseNotifier`.
