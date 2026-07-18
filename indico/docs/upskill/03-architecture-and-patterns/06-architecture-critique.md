# Architecture Critique

## Strong design choices

1. The RH pipeline is a strong foundation.
   Evidence: `indico/web/rh.py:245-339`
   Why it helps: access, CSRF, commit/rollback, and response shaping stay consistent.

2. Feature-local organization is practical.
   Evidence: `indico/modules/events/registration/blueprint.py:19-308` plus colocated `client/js`, `models`, `tasks`, `templates`, `tests`
   Why it helps: learners and contributors can trace behavior without hunting across unrelated folders.

3. Registration validation respects server trust boundaries.
   Evidence: `registration/util.py:1175-1199`
   Why it helps: configurable forms stay safe even if the client lies.

4. API authorization is layered.
   Evidence: `checkin.py:32-39`, `management/controllers/base.py:30-38`
   Why it helps: token scope and domain permission are separated cleanly.

## Confirmed risks

1. Ambient request/session coupling in utility logic raises the cost of extraction and reuse.
   Evidence: `registration/util.py:423`, `:477`; `notifications.py:26`, `:68`
   Impact: harder to test in isolation and to reuse safely from tasks/CLI.

2. Some controller files mix transport, query tuning, and presentation policy heavily.
   Evidence: `categories/controllers/display.py:160-314`
   Impact: harder onboarding, trickier review, more accidental regressions.

3. Privacy/retention paths are important and appear to have less obviously visible direct task-test coverage than core request flows.
   Evidence: direct task test files were not confirmed for `registration/tasks.py` or `files/tasks.py`
   Impact: high-value deletion logic may be under-protected. Confidence: medium.

## Hypotheses to investigate, not confirmed bugs

- Pickle-backed server-side sessions (`web/flask/session.py:160-163`) may complicate compatibility and security review compared with a safer serializer, but this needs broader context before calling it a defect.
- CSP still allows `unsafe-eval` because legacy JS/build constraints remain (`web/flask/app.py:439-452`); reducing this likely requires frontend modernization work.

## Priority improvements if owning the repo for 3 months

1. Add focused regression tests for retention and cleanup jobs.
   Migration path: start with task-level tests around selection predicates and file-deletion branches.
   Test strategy: fixture-backed unit/integration tests using dummy regforms/files.

2. Reduce ambient session coupling in registration utility entry points.
   Migration path: pass explicit actor/user objects into create/modify/notify helpers while keeping wrapper compatibility.
   Test strategy: preserve current tests, add no-request-context tests for pure helpers.

3. Carve read-only query builders out of large controller files.
   Migration path: extract category/search/check-in query helpers without changing endpoint contracts.
   Test strategy: existing endpoint tests plus new helper-focused query behavior tests.

4. Plan a gradual frontend modernization path to remove CSP exceptions and older router/build constraints.
   Migration path: identify legacy script-loader/jQuery dependencies first; do not rewrite blindly.
   Test strategy: asset build, high-value UI tests, CSP smoke testing.
