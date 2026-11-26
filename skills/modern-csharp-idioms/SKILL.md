---
name: modern-csharp-idioms
description: Modernize C# code to current language idioms. Use when writing new C# or when asked to clean up, simplify, or modernize an existing codebase.
---

# Modern C# Idioms

Write C# that looks like it was written this year, not five years ago. Apply these idioms when writing new code and suggest them when reviewing old code.

## Type declarations

- File-scoped namespaces: `namespace Orders;` instead of a wrapping block. One less indent level everywhere.
- Records for immutable data carriers and DTOs: `public record OrderDto(int Id, decimal Total);`. Classes are for entities with identity and behavior.
- Primary constructors on services and handlers that only store injected dependencies. Do not use them on entities where constructor logic hides.
- `required` members over long constructors for objects built by initializers.
- Collection expressions: `int[] ids = [1, 2, 3];` and `List<string> names = [];` instead of `new List<string>()`.

## Nullability

- Nullable reference types are on (`<Nullable>enable</Nullable>`). Treat warnings as errors in review, not noise.
- Express absence with `?` annotations, not with null-forgiving `!` scattered through the code. Every `!` needs a justification the compiler cannot see.
- Guard clauses with `ArgumentNullException.ThrowIfNull(param)` instead of if-throw blocks.

## Control flow and matching

- Pattern matching over casts and `as` + null checks: `if (shape is Circle { Radius: > 10 } c)`.
- Switch expressions for mapping: concise, exhaustive, and the compiler warns on missed cases.
- Guard clauses at the top of methods; the happy path stays at the left margin.

## Async and LINQ

- `await using` and `IAsyncEnumerable<T>` for streaming data; do not buffer entire result sets into a List when the caller can stream.
- Prefer one clear LINQ pipeline over a loop with mutation when the transformation is the point; prefer a plain loop when the LINQ version needs `SelectMany` gymnastics.

## What to flag in review

- Mutable DTOs with setters that should be records or init-only.
- Constructors that only assign parameters one by one in a service class.
- `string.IsNullOrEmpty` chains that pattern matching or `ArgumentException.ThrowIfNullOrWhiteSpace` expresses better.
- New code written in an old idiom when the project targets .NET 8+.

Show the before and after for each change, one snippet per idiom, and note which C# version each requires.
