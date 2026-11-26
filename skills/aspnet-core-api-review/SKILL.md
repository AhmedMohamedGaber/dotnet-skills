---
name: aspnet-core-api-review
description: Review ASP.NET Core Web APIs for design, performance, and correctness issues. Use when asked to review, audit, or improve a controller, minimal API, or endpoint.
---

# ASP.NET Core API Review

Review ASP.NET Core endpoints the way a senior backend engineer would in a pull request. Work through the layers in this order and report findings grouped by severity.

## 1. Contract and routing

- Route templates use plural nouns and kebab-case (`/api/orders/{id}`, not `/GetOrder`).
- HTTP verbs match semantics: GET is safe and idempotent, PUT replaces, PATCH modifies, DELETE removes.
- Status codes are precise: 201 with a `Location` header on create, 204 on successful delete, 400 for validation, 404 for missing resources, 409 for conflicts. Flag controllers that return 200 with error bodies.
- Action return types use `ActionResult<T>` or `Results<T1, T2>` so OpenAPI metadata is accurate.

## 2. Input handling

- Every external input is validated. Prefer FluentValidation or DataAnnotations over hand-rolled `if` chains in controllers.
- Controllers stay thin: no business logic, no DbContext usage directly in controller actions when a service/handler layer exists.
- Model binding sources are explicit (`[FromRoute]`, `[FromQuery]`, `[FromBody]`) when ambiguous.

## 3. Async and performance

- All I/O is `async` end to end. Flag `.Result`, `.Wait()`, and `Task.Run` wrapping of EF calls.
- EF Core queries use `AsNoTracking()` for read-only endpoints and project with `Select` instead of returning full entities.
- N+1 patterns: look for `await` inside `foreach` loops; recommend batching or a single query with `Include`.
- Pagination exists on every collection endpoint (`skip/take` or cursor-based). Flag unbounded `ToListAsync()` on tables that grow.

## 4. Cross-cutting concerns

- Authorization attributes sit on controllers or endpoints, not only checked in the UI.
- Exceptions flow through middleware or `IExceptionHandler`, not try/catch blocks returning 500 with stack traces.
- Cancellation tokens are accepted and passed down to EF Core and HttpClient calls.

## Output format

Report as: Critical (bugs, security holes), Should fix (design or performance problems), and Consider (style and consistency). Quote the line, name the file, and propose the corrected code for each finding.
