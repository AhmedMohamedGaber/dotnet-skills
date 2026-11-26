---
name: clean-architecture-scaffold
description: Scaffold a new vertical slice, feature, or project following Clean Architecture conventions in .NET. Use when asked to add a feature, create a new service, or structure a solution.
---

# Clean Architecture Scaffold

Apply Clean Architecture consistently when adding features to a .NET solution. Respect the dependency rule: dependencies point inward, and inner layers never know about outer ones.

## Layer map

- **Domain**: entities, value objects, domain events, business rules. No framework references at all.
- **Application**: use cases (commands and queries), interfaces for infrastructure, DTOs, validators. References Domain only. MediatR handlers or plain handlers both work; keep the style already in the codebase.
- **Infrastructure**: EF Core, external APIs, file storage, message buses. Implements Application interfaces.
- **Api / Web**: controllers or minimal endpoints, authentication, DI wiring. References Application and Infrastructure only to compose.

## When adding a feature

1. Name the use case as a verb: `CreateOrder`, `GetInvoiceById`.
2. Create the request, handler, response, and validator in `Application/Features/<Feature>/`.
3. Put business rules in the Domain entity methods, not in the handler. The handler orchestrates; the domain decides.
4. Define the persistence interface in Application (`IOrderRepository` or `IApplicationDbContext`) and implement it in Infrastructure.
5. Add the endpoint in the Api layer; map it to the use case and nothing more.
6. Write the validator with FluentValidation and register it automatically.

## Conventions to preserve

- Match the existing folder layout instead of imposing a new one. If the codebase uses vertical slices, do not add horizontal layers on top.
- Every new type goes in the narrowest layer that can satisfy it.
- Result handling: use the pattern already present (`Result<T>`, exceptions, or OneOf); do not introduce a second one.

## Tests

- Unit tests target handlers and domain logic with the infrastructure interfaces faked.
- Keep one integration test per endpoint path at minimum.

Output the file tree first, then each file's full content, then a note on what DI registration the caller must add.
