# Fast Track: One Weekend

This path is for getting a real win quickly: run enough of the repo mentally or locally to stop feeling lost, trace one user-facing flow, and identify one safe contribution shape.

## Install / run / test

Verified by inspection:

- Python package entry point: `pyproject.toml:13-17`
- JS scripts: `package.json:154-160`
- CI install/test flow: `.github/workflows/ci.yml:20-194`
- Local lint shortcuts: `Makefile:1-126`

Commands:

```bash
# inferred from .github/workflows/ci.yml and DEVELOPMENT.md
uv pip install --system -e '.[dev]'
npm ci

# inferred app runtime commands
indico

# verified script names
npm test
npx eslint --ext .js --ext .jsx --ext .ts --ext .tsx indico/
pytest --color=yes
```

Notes:

- `uv pip install --system -e '.[dev]'` is verified in CI at `.github/workflows/ci.yml:37-38`, `:115-116`, `:161-162`.
- `npm ci`, `npm test`, and the asset build are verified in CI at `.github/workflows/ci.yml:25-31`, `:183-188`.
- Full Python test execution locally was not run during this documentation pass; see `08-reference/verification-log.md`.

## Two flows to trace

### Flow 1: Public event registration

Open these first:

1. `indico/modules/events/registration/blueprint.py:230-258`
2. `indico/modules/events/registration/controllers/display.py:355-443`
3. `indico/modules/events/registration/client/js/form_submission/RegistrationFormSubmission.jsx:137-246`
4. `indico/modules/events/registration/util.py:352-397`
5. `indico/modules/events/registration/util.py:421-470`
6. `indico/modules/events/registration/notifications.py:35-108`

What to notice:

- The frontend deliberately omits hidden fields before submit (`RegistrationFormSubmission.jsx:175-180`).
- The server still recomputes hidden fields and re-validates requiredness in two passes (`util.py:1175-1199`).
- Registration creation also triggers side effects before the RH-level commit flushes the email queue (`util.py:464-469`, `web/rh.py:307-317`).

### Flow 2: Check-in API update

Open these first:

1. `indico/modules/events/registration/blueprint.py:270-285`
2. `indico/modules/events/registration/controllers/api/checkin.py:32-123`
3. `indico/modules/events/management/controllers/base.py:22-47`
4. `indico/web/rh.py:220-339`
5. `indico/modules/events/registration/controllers/api/checkin_test.py:25-123`

What to notice:

- Access requires both OAuth scope and event permission (`checkin.py:32-39`, `management/controllers/base.py:30-38`).
- The PATCH handler mutates checked-in state and paid state separately (`checkin.py:116-123`).
- The test suite explicitly covers missing scope and missing permission (`checkin_test.py:41-66`).

## First 10 files to open

1. `README.md` - product identity and high-level features.
2. `.github/workflows/ci.yml` - what the project actually considers green.
3. `pyproject.toml` - Python entry point and packaging.
4. `package.json` - frontend toolchain and scripts.
5. `indico/web/flask/app.py` - app factory and runtime wiring.
6. `indico/web/flask/util.py` - dynamic blueprint discovery and RH wrapping.
7. `indico/web/rh.py` - request lifecycle, CSRF, commit/rollback policy.
8. `indico/modules/events/registration/blueprint.py` - a dense feature map.
9. `indico/modules/events/registration/controllers/display.py` - public registration flow.
10. `indico/modules/events/registration/util.py` - validation, schema generation, and stateful registration logic.

## One small safe change to attempt

Candidate exercise:

- Add or improve a docs comment, self-explanatory test name, or narrow regression test in the registration utility tests around conditional fields.
- Anchors: `indico/modules/events/registration/util_test.py:838-1001`.

Why it is safe:

- It stays within an already well-tested subsystem.
- It does not change public contracts.
- It teaches you how hidden conditional fields are enforced in both schema parsing and persistence.

## One test or check to run

Best narrow target:

```bash
# inferred; path and test names verified by inspection
pytest indico/modules/events/registration/controllers/api/checkin_test.py -q
```

Fallback if you are only reading:

- Compare the permission setup fixture in `checkin_test.py:25-29` with the production access gate in `checkin.py:32-39`.

## Teach-back exercise

Write a one-page answer to:

1. Why does the frontend drop hidden field values before submit?
2. Why does the backend still recalculate hidden fields anyway?
3. What would break if the backend trusted the UI completely?

Strong answer includes:

- `RegistrationFormSubmission.jsx:175-180`
- `util.py:1175-1199`
- `util.py:429-444`
- A note about tampered requests and invariant preservation

## What this fast path does not cover

- Alembic migrations and schema changes
- Plugin architecture beyond blueprint discovery
- Room booking and other large feature modules
- Production deployment details
- Observability, performance, and deeper security review
