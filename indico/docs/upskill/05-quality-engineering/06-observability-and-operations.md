# Observability And Operations

## What exists

- Structured logging through module loggers across RHs/tasks, e.g. `web/rh.py:303-328`, `files/tasks.py:30-47`
- Request stats setup during app init: `web/flask/app.py:495`
- Sentry setup: `web/flask/app.py:481-482`
- JSON error wrapping in APIs like check-in: `checkin.py:32-34`

## How would I know this broke?

- Registration submit:
  - failed POST or missing redirect
  - email/log discrepancies
  - utility and controller tests
- Check-in API:
  - 403/serialization changes
  - snapshot test failures in `checkin_test.py:32-123`
- File cleanup:
  - task logs
  - growing unclaimed-file rows
- Category display:
  - endpoint latency
  - query count spikes

## Local vs production differences

- File cleanup intentionally no-ops in debug mode (`files/tasks.py:33-35`)
- Tests use alternate DB/session/runtime setup (`pytest_plugin.py:12-47`, `app.py:285-294`)

## Rollback mindset

- Prefer changes that keep route contracts stable.
- For schema changes, maintain downgrade path.
- For cleanup/privacy logic, stage behind tests before behavior expansion.
