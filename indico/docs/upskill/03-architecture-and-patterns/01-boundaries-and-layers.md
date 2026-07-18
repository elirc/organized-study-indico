# Boundaries And Layers

## Layer map

| Layer | Owns | Examples | Must not own |
| --- | --- | --- | --- |
| Transport/routing | URL exposure and endpoint naming | `registration/blueprint.py:19-308` | domain invariants |
| RH/controller | request parsing, access checks, orchestration | `controllers/display.py:355-443`, `oauth/controllers.py:62-124` | raw SQL or template-heavy business rules |
| Domain/service | registration creation/modification logic | `registration/util.py:421-540` | HTTP-specific concerns |
| Persistence | schema, constraints, hybrid logic | `models/forms.py:42-308`, `models/registrations.py:99-406` | browser rendering |
| Async/ops | retention, delayed deletes | `registration/tasks.py:44-120`, `files/tasks.py:22-48` | request-session assumptions |
| Frontend | form rendering, client-side ergonomics | `RegistrationFormSubmission.jsx:137-246` | trust-boundary decisions |

## Good boundaries

- RH-level commit/rollback policy is centralized instead of open-coded (`web/rh.py:307-327`).
- Registration schema generation is in a utility layer, not the React component (`util.py:352-397`).
- Event management permission checks are shared via `ManageEventMixin` (`management/controllers/base.py:22-38`).

## Boundary leaks

- Some controller files blend view orchestration, query tuning, and serialization decisions in one place; category display is an example to read critically (`categories/controllers/display.py:240-314`).
- Registration utilities still rely on `session.user` in ways that make pure domain isolation harder (`util.py:423`, `:477`).

## Junior / mid / senior ladder

- Junior: identify which layer a change belongs in.
- Mid-level: move logic to the right layer and add the right test.
- Senior: spot when the current layering makes future changes risky or expensive.
