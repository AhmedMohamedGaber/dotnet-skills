---
name: xunit-testing-patterns
description: Write idiomatic xUnit tests for .NET code. Use when asked to add tests, improve coverage, or review existing test code.
---

# xUnit Testing Patterns

Write tests that read like specifications and survive refactors.

## Structure

- Naming: `MethodUnderTest_Scenario_ExpectedResult`, e.g. `Create_OrderExceedsLimit_Throws`. Match the codebase's existing convention if it has one.
- Arrange / Act / Assert with blank lines between the sections, or Given-When-Then comments if the team prefers that.
- One behavior per test. Multiple asserts on the same behavior are fine; multiple acts are not.

## Idiomatic xUnit

- `[Fact]` for a single case, `[Theory]` with `[InlineData]` for input tables, `[MemberData]` when cases are too complex for attributes.
- Share expensive setup with `IClassFixture<T>`; share across classes with collection fixtures. Do not rebuild a database per test if a fixture can reset it cheaply.
- Exceptions: `await Assert.ThrowsAsync<DomainException>(() => sut.Execute(cmd))`. Assert the exception type and, when it matters, the message or error code.

## What to test

- Domain logic and handlers first: they carry the business value and are cheap to test with fakes.
- Controllers and endpoints through WebApplicationFactory integration tests, hitting a real test database (Testcontainers) rather than mocking EF Core. Mocking EF Core produces tests that pass against LINQ-to-objects and fail against SQL.
- Do not test framework code: model binding, serialization, and EF mappings beyond a smoke test.

## Fakes and builders

- Test data comes from builder methods (`AnOrder().WithTotal(500).Build()`), never from copy-pasted object graphs.
- Fake at the application-layer interfaces, not at the DbContext, unless using the SQLite in-memory provider deliberately.

## Quality bar

- Tests fail for the right reason: temporarily break the code and confirm the test catches it.
- No `Thread.Sleep`; await conditions or use `Task.Delay` with timeouts.
- Test output explains the failure: prefer FluentAssertions messages or named variables over `Assert.Equal(expected, actual)` on anonymous values.

Deliver tests as complete, compiling files, and list any helper (fixture, builder, WebApplicationFactory) the suite depends on.
