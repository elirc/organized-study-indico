# Validation, Auth, And Permissions

## Validation layers

| Layer | Example | Purpose |
| --- | --- | --- |
| Browser shaping | `RegistrationFormSubmission.jsx:174-180` | UX and payload hygiene |
| RH CSRF gate | `web/rh.py:220-233` | non-GET request protection |
| Request schema | `registration/util.py:352-397`, `:1175-1199` | structural validation |
| Domain checks | `registration/util.py:284-342` | uniqueness, user/email semantics |
| DB constraints | `registrations.py:103-112` | last-line invariant enforcement |

## Authentication

- Session-backed user identity: `web/flask/session.py:61-84`
- OAuth bearer token support and scopes at RH level: `web/rh.py:388-403`
- Personal token and OAuth app management: `oauth/controllers.py:208-345`

## Authorization

- Generic protected RH: `web/rh.py:371-380`
- Event management permission mixin: `management/controllers/base.py:22-38`
- Registration public/private access and invitation bypasses: `registration/controllers/display.py:88-99`, `:367-379`

## What a junior might miss

- “Logged in” is not the same as “authorized.”
- Invitation tokens and form tokens are special access capabilities and widen the security surface.
- Manager-only fields are authorization rules, not display preferences.

## What a senior checks

- Are hidden fields still validated server-side?
- Are private regforms and protected events both enforced?
- Does an API require both token scope and domain permission where appropriate?
- Is signed URL or token access time-bounded and scoped narrowly?

## IDOR-style checklist for this repo

- When loading a regform-specific object, is it loaded with `.with_parent(self.regform)` or equivalent containment check? Example: `checkin.py:104-111`.
- When using UUID/token lookup, is the parent object or route scope still validated? Example: `display.py:128-136`, `checkin.py:129-138`.
