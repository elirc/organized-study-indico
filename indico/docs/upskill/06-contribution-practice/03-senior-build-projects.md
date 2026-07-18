# Senior Build Projects

## Project 1: Retention and deletion confidence pass
**Problem statement:** Privacy-critical retention jobs deserve stronger automated protection and clearer operational visibility.
**Product value:** Lowers risk of under-deletion and over-deletion.
**Design checklist:**
- cover field purge, registration purge, receipts, and file deletion branches
- define expected idempotency
- define logging expectations
**Likely files/modules:**
- `indico/modules/events/registration/tasks.py`
- `indico/modules/files/tasks.py`
**Migration plan:** none unless schema for observability is added
**Test plan:** new task tests, selective integration tests
**Security plan:** review data lifecycle edge cases
**Performance plan:** bound fixture size and task query cost
**Rollout/rollback plan:** tests first, behavior changes behind small commits
**Open questions:** do maintainers want metrics or just tests/logging?

## Project 2: Reduce ambient-session coupling in registration service helpers
**Problem statement:** Registration helpers depend on request/session context more than ideal.
**Product value:** Easier testing and safer reuse.
**Likely files/modules:** `registration/util.py`, `registration/notifications.py`
**Migration plan:** add explicit actor/user parameters while preserving wrappers
**Test plan:** no-request-context tests plus existing regression suite
**Rollback plan:** keep old call sites compatible until migration completes

## Project 3: Category display query extraction and performance hardening
**Problem statement:** Category display controller mixes query shaping and rendering heavily.
**Product value:** Better readability and safer performance work.
**Likely files/modules:** `categories/controllers/display.py`
**Migration plan:** extract read helpers, preserve route contracts
**Test plan:** response-shape and query-count regressions

## Project 4: OAuth flow test harness improvement
**Problem statement:** OAuth paths are important but less obviously tested than registration flows.
**Product value:** Reduces auth regressions.
**Likely files/modules:** `oauth/controllers.py`, oauth fixtures/tests
**Security plan:** ensure trusted-app behavior and scope handling are explicit

## Project 5: File lifecycle hardening review
**Problem statement:** Generic upload/download/cleanup subsystem is reusable but deserves a sharper test and risk model.
**Product value:** Better operational safety for every feature using uploads.
**Likely files/modules:** `files/controllers.py`, `files/tasks.py`, `files/models/files.py`
**Stretch goals:** dead-letter tooling or better failure observability
