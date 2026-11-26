---
name: dotnet-observability
description: Add logging, tracing, metrics, and health checks to .NET applications. Use when asked to add logging, diagnose production issues, set up OpenTelemetry or Serilog, or make a service observable.
---

# .NET Observability

Make a .NET service answer three questions in production: what happened, how long it took, and is it healthy right now.

## Structured logging

- Use `ILogger<T>` with message templates: `logger.LogInformation("Order {OrderId} created for {CustomerId}", id, customerId)`. Never string interpolation in log messages; it destroys querying and costs allocations.
- Log levels mean something: Debug for developer detail, Information for business events, Warning for handled anomalies, Error for failures needing attention. No stack traces at Information.
- One enrichment pass at startup (application name, version, environment) instead of repeating context in every message.
- Serilog is the standard when the project already uses it; otherwise the built-in provider is fine. Match the codebase, do not introduce a second logging stack.

## OpenTelemetry

- Instrument with `ActivitySource` for traces and `Meter` for metrics, wired through `AddOpenTelemetry().WithTracing().WithMetrics()`.
- ASP.NET Core and HttpClient instrumentation come first; they cover most of the latency story with zero business-code changes.
- Add custom spans around the operations that matter (external calls, heavy computations), named as verbs: `orders.create`, `payments.authorize`.
- Baggage and trace context must flow through outgoing HttpClient calls; check this before blaming downstream services.

## Metrics to expose first

- Request rate, error rate, and duration per endpoint (the RED method) before anything custom.
- Business counters that answer product questions: orders created, payments failed, jobs queued.

## Health checks

- Map `/health` with `MapHealthChecks` and split liveness (`/health/live`: process is up) from readiness (`/health/ready`: database and dependencies reachable).
- A readiness check per hard dependency (database, message bus, critical external API), each with a timeout.

## What to flag in review

- `Console.WriteLine` or `Debug.WriteLine` in service code.
- Catching exceptions to log and rethrow at every layer; log once at the boundary.
- Sensitive data (tokens, passwords, full card numbers, national IDs) in log messages.

Deliver configuration first (Program.cs wiring), then the smallest set of custom instrumentation that covers the request at hand.
