# Type System And Contracts

## Python contracts here

- Database constraints define hard invariants:
  - regform publish visibility relationship: `models/forms.py:52-53`
  - lowercase emails and uniqueness windows: `models/registrations.py:103-112`
- Enum-backed state is pervasive:
  - registration states: `models/registrations.py:45-52`
  - publish visibility: `models/registrations.py:85-97`

Why it matters:

- In this repo, “type safety” often means a mix of DB constraints, enums, schema validation, and disciplined controller contracts.

## Schema contracts

- Registration request contract is dynamically created from active fields: `util.py:386-397`
- Check-in API response contracts are schema-backed: `controllers/api/checkin.py:23-24`, `:45-57`, `:89`, `:114`, `:123`

Junior pitfall checklist:

- Do not change enum meaning casually.
- Do not weaken uniqueness logic without checking DB constraints and API assumptions.
- Do not assume UI payload shape equals DB shape.

## TypeScript/JS contracts

- TS exists but the repo is mixed JS/TS; `tsc --noEmit` is enforced in CI (`.github/workflows/ci.yml:98-100`).
- Jest module aliases in `jest.config.js:39-50` reflect how feature-local JS/TS files are imported.

Drill:

- Find one place where a DB-level uniqueness rule protects a bug that pure UI validation would miss.
