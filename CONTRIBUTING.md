# Contributing to dotnet-skills

Thanks for helping make these skills better.

## What makes a good skill

- **Opinionated.** A skill should make the calls a senior engineer makes, not list every option.
- **Ordered.** Checks and steps run in the order that finds the most problems earliest.
- **Actionable.** Every finding or rule ends in corrected code, not just a warning.
- **Portable.** Plain Markdown, no tool-specific syntax beyond the SKILL.md frontmatter.

## Adding a skill

1. Create a folder under `skills/` named in kebab-case.
2. Add a `SKILL.md` with frontmatter: `name` (matching the folder) and `description` (one or two sentences saying what it does and when to use it).
3. Keep the body focused: what to check, in what order, and how to report or apply the result.
4. Update the table in `README.md`.

## Improving an existing skill

- Real cases beat hypotheticals. If a skill missed something in your codebase, add that check.
- Keep skills under roughly 150 lines. Long skills dilute the agent's attention.
- Match the existing tone: direct, second person to the agent, no filler.

## Pull requests

- One skill or fix per PR.
- Describe the real situation that motivated the change.
