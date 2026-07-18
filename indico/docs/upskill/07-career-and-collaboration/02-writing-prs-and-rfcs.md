# Writing PRs And RFCs

## PR description template for this repo

- What changed
- Why this approach fits existing patterns
- How it was tested
- Risks
- Follow-ups

Example headings:

```md
## Summary
## Why
## Testing
## Risks
## Follow-ups
```

## Commit message guidance

- Use imperative mood.
- Keep one logical change per commit when possible.
- Match project guidance in `CONTRIBUTING.md:45-74`.

## When to write an RFC

- Public API contract change
- Auth/permission model change
- Migration with notable rollback cost
- Cross-layer frontend/backend refactor
- Infra or plugin-extension-point change

## RFC template

```md
# Problem
# Current behavior
# Proposed change
# Alternatives considered
# Migration plan
# Test plan
# Security considerations
# Performance considerations
# Rollout and rollback
# Open questions
```
