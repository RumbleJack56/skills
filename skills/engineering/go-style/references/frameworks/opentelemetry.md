# OpenTelemetry

Floor: `go.opentelemetry.io/otel` and `otel/sdk` v1.47.0 or later, contrib v0.72.0 or later. Checked against these versions.

OpenTelemetry is an option. Add it only when the project uses it or the user asks.

## Setup

- Build every provider in one `setupOTel(ctx)` function that returns one `shutdown` function. Call it from `main`.
- Shut telemetry down last, after `srv.Shutdown` and `pool.Close`, with its own timeout. Earlier shutdown loses the last spans; no timeout lets a dead collector hold the process.
- Export with OTLP to an OpenTelemetry Collector, and use batching (`sdktrace.WithBatcher`, `sdkmetric.NewPeriodicReader`). `WithSyncer` exports on the request path.
- Set the endpoint, service name and sampler with environment variables: `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_SERVICE_NAME`, `OTEL_TRACES_SAMPLER`. A sampler set in code overrides the variable.
- Set the propagator: `otel.SetTextMapPropagator(propagation.NewCompositeTextMapPropagator(propagation.TraceContext{}, propagation.Baggage{}))`. Without it, incoming trace headers are ignored.
- Send OTel's own errors to the app logger with `otel.SetErrorHandler`.

## Gin

- Register `otelgin.Middleware(host)` first, before the access log and recovery. Its argument becomes `server.address`; the service name comes from `OTEL_SERVICE_NAME`.
- otelgin marks the span as an error for any entry in `c.Errors`. A 4xx is a client-side issue, so the error middleware removes it (see [gin/INDEX.md](gin/INDEX.md)).
- Pass `c.Request.Context()` to every call below the handler. Database spans become children of the request span only through it.

## Databases and outgoing calls

- pgx: set `cfg.ConnConfig.Tracer = otelpgx.NewTracer()` before `pgxpool.NewWithConfig`. Do not turn on query parameters in spans; they hold user data.
- sqlc: name pgx spans after the query with `otelpgx.WithSpanNameFunc`, reading the `-- name:` comment. The default name is only the SQL verb.
- GORM: register `db.Use(tracing.NewPlugin(tracing.WithoutQueryVariables()))`. By default the plugin writes SQL with the values filled in.
- Give outgoing `http.Client`s `Transport: otelhttp.NewTransport(http.DefaultTransport)`. Without it, the trace stops at this service.

## Your own spans, logs and metrics

- Declare one `var tracer = otel.Tracer("<import path>")` in each package that starts spans. OTel documents this package-level variable; it is safe before setup.
- Start a span only for work with its own latency or failure, such as a call to another system. Name it with a fixed string, and put IDs in attributes.
- When your span ends in an error, call `span.RecordError(err)` and `span.SetStatus(codes.Error, ...)` together. Do not record a 4xx or an error you handled.
- Log with the `slog` methods that take a context (`InfoContext`, `ErrorContext`). A bridge such as `otelslog` then adds the trace ID.
- Use only bounded values as metric attributes: route template, method, status code. Never user IDs, raw paths or error text.
- Create counters and histograms once, at package level or in a constructor, not per call.

A span in your own code:
```go
ctx, span := tracer.Start(ctx, "order.Checkout", trace.WithAttributes(attribute.Int64("app.order.id", id)))
defer span.End()
if err := s.pay(ctx, id); err != nil {
	span.RecordError(err)
	span.SetStatus(codes.Error, "payment failed")
	return fmt.Errorf("pay order %d: %w", id, err)
}
```
