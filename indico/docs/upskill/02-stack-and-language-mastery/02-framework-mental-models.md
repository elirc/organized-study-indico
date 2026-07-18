# Framework Mental Models

## Flask + RH mental model

Concept:

- Flask provides routing and context; Indico layers its RH abstraction on top for normalization, access checks, validation hooks, and transaction policy.

Code:

- RH base: `indico/web/rh.py:41-339`
- RH wrapping into Flask view functions: `indico/web/flask/util.py:70-100`
- Blueprint registration: `indico/web/flask/app.py:348-369`

Why this implementation works:

- Controllers can stay focused on feature logic while cross-cutting concerns live in one place.

Failure modes:

- Bypassing RH patterns for new endpoints creates inconsistent CSRF or transaction behavior.
- Overloading controllers with deep domain logic still hurts readability even with RHs.

Drill:

- Compare `RHRegistrationForm` in `controllers/display.py:355-443` with `RHCheckinAPIRegistration` in `controllers/api/checkin.py:92-123`. Which shared RH behaviors do both inherit?

## SQLAlchemy mental model

Concept:

- Models are authoritative for state shape, uniqueness rules, and some queryable business rules via hybrid properties.

Code:

- Registration form constraints: `models/forms.py:49-54`
- Registration uniqueness and publishability: `models/registrations.py:103-112`, `:345-406`

Why it matters:

- Good SQLAlchemy code here often expresses invariants both in Python and SQL form.

Sharp edges:

- Hybrid expressions can hide real query complexity.
- Backrefs and implicit lazy loading can become performance traps if you do not watch query options.

## Marshmallow/webargs mental model

Concept:

- Indico creates request schemas dynamically for customizable forms, then parses requests through them.

Code:

- Dynamic schema: `util.py:352-397`
- Request parsing with conditional exclusions: `util.py:1175-1199`

Why it matters:

- Validation is driven by configuration and current field visibility, not a static DTO file.

Pitfalls:

- Assuming a field is always required because the UI marks it required
- Forgetting that schema shape changes with `management`, `registration`, and `captcha_required`

## React + Redux + Final Form mental model

Concept:

- Registration UI composes static server-provided form structure with client-side selectors and Final Form state.

Code:

- Main submit component: `RegistrationFormSubmission.jsx:137-246`
- Hidden field derivation via selectors: `RegistrationFormSubmission.jsx:32-45`, `:153-156`

Why it matters:

- State is shaped in selectors and reducers, not only in components.
- Submit behavior differs between create and update modes.

Drill:

- Explain why update mode uses `getChangedValues(...)` in `RegistrationFormSubmission.jsx:178`.
