<div align="center">

<img src="assets/banner.svg" alt="dotnet-skills" width="800"/>

# dotnet-skills

**Production-grade AI agent skills for .NET development.**

Works with Claude Code, Cursor, Codex, and any coding agent that reads `SKILL.md` files.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Skills](https://img.shields.io/badge/skills-7-green.svg)](#the-skills)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

</div>

---

## Why this exists

AI coding agents write .NET code that compiles and still misses the point: tracked EF Core queries on read endpoints, controllers full of business logic, N+1 queries, tests that mock DbContext and lie to you. Senior review fixes it, but senior time is scarce.

These skills give your agent the review checklist and the conventions up front, so the first draft is closer to the code you would actually merge.

## The skills

| Skill | What it does |
| --- | --- |
| [aspnet-core-api-review](skills/aspnet-core-api-review/SKILL.md) | Reviews controllers and minimal APIs: routing, status codes, validation, async, pagination, authorization |
| [ef-core-performance](skills/ef-core-performance/SKILL.md) | Finds and fixes the seven EF Core patterns that cause almost all production slowdowns |
| [clean-architecture-scaffold](skills/clean-architecture-scaffold/SKILL.md) | Scaffolds features as vertical slices that respect the dependency rule |
| [modern-csharp-idioms](skills/modern-csharp-idioms/SKILL.md) | Modernizes C#: records, pattern matching, nullable reference types, collection expressions |
| [dotnet-observability](skills/dotnet-observability/SKILL.md) | Structured logging, OpenTelemetry traces and metrics, and health checks that mean something |
| [dotnet-security-review](skills/dotnet-security-review/SKILL.md) | Audits for the vulnerabilities that actually ship: BOLA, weak JWT validation, leaked secrets, broken CORS |
| [xunit-testing-patterns](skills/xunit-testing-patterns/SKILL.md) | Idiomatic xUnit: naming, theories, fixtures, Testcontainers, and tests that fail for the right reason |

## Quick start

### Claude Code

Copy the skills you want into your project's `.claude/skills/` directory (or `~/.claude/skills/` to use them everywhere):

```bash
git clone https://github.com/AhmedMohamedGaber/dotnet-skills.git
cp -r dotnet-skills/skills/* .claude/skills/
```

### Cursor

Copy the skill folders into `.cursor/rules/` or reference them from your `.cursorrules` file.

### Any other agent

Each skill is a plain Markdown file with YAML frontmatter. Paste it into your agent's system prompt or instruction file and it works the same way.

## Repository structure

```
dotnet-skills/
├── skills/
│   ├── aspnet-core-api-review/
│   │   └── SKILL.md
│   ├── clean-architecture-scaffold/
│   │   └── SKILL.md
│   ├── dotnet-observability/
│   │   └── SKILL.md
│   ├── dotnet-security-review/
│   │   └── SKILL.md
│   ├── ef-core-performance/
│   │   └── SKILL.md
│   ├── modern-csharp-idioms/
│   │   └── SKILL.md
│   └── xunit-testing-patterns/
│       └── SKILL.md
├── CONTRIBUTING.md
└── LICENSE
```

## Contributing

Skills get better with real-world mileage. If you found a case a skill missed, open an issue or a PR. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE) - use these anywhere, including commercial projects.

---

<div align="center">

If a skill saved you a review round, a star helps other .NET developers find it.

</div>
