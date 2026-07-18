# Data Model And Persistence

## Key entities

| Entity | Purpose | Important anchors |
| --- | --- | --- |
| `RegistrationForm` | configurable event form with privacy, moderation, ticketing, retention rules | `models/forms.py:42-308` |
| `Registration` | one submitted registration with lifecycle state | `models/registrations.py:99-265` |
| `RegistrationData` | field answer rows | `models/registrations.py` later in file; usage at `util.py:445-449` |
| `RegistrationInvitation` | invitation and access-bypass tokening | `controllers/display.py:314-385` |
| `File` | generic uploaded file abstraction | `files/controllers.py:41-49`, `:77-109` |

## Relationships and constraints

- One event -> many regforms: `forms.py:309-319`
- One regform -> many registrations: `forms.py:341-351`
- One regform -> many form items: `forms.py:330-340`
- Lowercase email and uniqueness for active registrations: `registrations.py:103-112`
- Ticket UUID and registration UUID are separate identifiers: `registrations.py:119-126`, `:211-218`

## Transaction and consistency expectations

- Request-time DB work is committed once in `web/rh.py:315-317`.
- Utility functions may `flush()` to get IDs or trigger hooks before outer commit; example `create_registration` uses `db.session.flush()` at `util.py:463`.
- Cleanup tasks may commit per-item or per-task depending on blast radius:
  - per file cleanup loop: `files/tasks.py:31-48`
  - batch registration purge: `registration/tasks.py:76-107`

## Safely changing schema here

1. Read `DEVELOPMENT.md:9-27`.
2. Create an Alembic revision.
3. Implement upgrade and downgrade.
4. Test both directions.
5. For non-null columns, use the staged `server_default` approach described in `DEVELOPMENT.md:24-27`.

## What a junior might miss

- The DB already encodes critical uniqueness rules; changing application checks alone is not enough.
- Retention/purge semantics are part of the schema model, not just business logic.
