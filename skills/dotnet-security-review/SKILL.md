---
name: dotnet-security-review
description: Security-focused review of .NET applications. Use when auditing code for vulnerabilities, before a release, or when handling auth, secrets, or user input.
---

# .NET Security Review

Review .NET code against the vulnerability classes that actually show up in production ASP.NET Core applications.

## Injection

- SQL: EF Core parameterized LINQ is safe; raw SQL must use `FromSql` with parameters or `Database.ExecuteSqlAsync` with parameter placeholders. Flag string concatenation into any SQL.
- No `Process.Start` with user-controlled arguments. No user input into file paths without `Path.GetFileName` or an allowlist.

## Authentication and authorization

- JWT validation sets `ValidateIssuer`, `ValidateAudience`, `ValidateLifetime`, and `ValidateIssuerSigningKey`. Flag any validation turned off.
- `[Authorize]` on controllers or minimal endpoints; flag endpoints reachable anonymously that touch user data and lack an explicit `[AllowAnonymous]` justification.
- Broken object-level authorization: every handler that loads an entity by user-supplied ID must check that the caller owns it. This is the most common real-world hole.

## Secrets and configuration

- No secrets in source: scan for connection strings, API keys, and passwords in code and appsettings. They belong in user-secrets, environment variables, or a vault.
- Flag committed `.env` files, private keys, and tokens in test data.

## Data exposure

- DTOs never include password hashes, tokens, or internal IDs the client does not need.
- Error responses in production carry no stack traces, SQL, or framework versions.
- CORS is restricted to known origins; `AllowAnyOrigin` combined with credentials is a critical finding.

## Crypto and transport

- Passwords use `PasswordHasher<T>` or BCrypt/Argon2. Flag MD5, SHA1, SHA256 for password storage.
- No homemade crypto. AES-GCM through the framework, never ECB, never a hardcoded IV.
- HTTPS redirection and HSTS are enabled in production configuration.

## Dependencies

- Recommend `dotnet list package --vulnerable` and treat known CVEs in the dependency tree as findings.

Report by severity: Critical, High, Medium, Low, each with file, line, exploit scenario in one sentence, and the fix.
