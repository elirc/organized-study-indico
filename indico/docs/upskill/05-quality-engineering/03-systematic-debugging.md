# Systematic Debugging

## General method

1. Reproduce reliably.
2. Narrow the faulty layer.
3. Form the cheapest falsifiable hypothesis.
4. Probe with logs, debugger, or focused test.
5. Fix the root cause, not the visible symptom.
6. Add regression coverage.

## Scenario: Registration submit says a hidden field is required
**Reproduction:** Submit a form where a conditional field should be hidden.
**First question:** Is the bug in client visibility logic or server conditional validation?
**Narrowing path:**
1. Check hidden field stripping in `RegistrationFormSubmission.jsx:175-180`.
2. Check conditional exclusion logic in `util.py:1175-1199`.
3. If server still sees the field as active, inspect condition inputs and `get_hidden_conditional_fields`.
**Useful probes:**
- Browser network payload
- Breakpoint in `load_registration_schema`
**Likely root causes:**
- Incorrect condition field IDs/values
- Frontend hidden state and backend hidden computation diverged
**Regression test to add:**
- Extend `util_test.py:838-1001`
**Senior lesson:** Never debug conditional forms from the UI alone; verify server visibility logic.

## Scenario: Check-in API returns 403 for a manager
**Reproduction:** Manager uses personal token against check-in API and gets forbidden.
**First question:** Missing scope or missing domain permission?
**Narrowing path:**
1. Check token scopes like `checkin_test.py:25-29`.
2. Check event ACL for `registration_checkin` in `management/controllers/base.py:30-38`.
3. Confirm endpoint requires both via `checkin.py:32-39`.
**Useful probes:**
- Log request auth source
- Inspect token scopes
**Likely root causes:**
- Personal token missing `registrants`
- User has management rights but not explicit check-in permission
**Regression test to add:**
- Mirror `checkin_test.py:41-66`
**Senior lesson:** API auth failures are often multi-layered; do not stop at the first plausible gate.

## Scenario: File cleanup task keeps skipping files
**Reproduction:** Old unclaimed files remain in storage.
**First question:** Is debug mode on, or did storage deletion fail earlier?
**Narrowing path:**
1. Check `files/tasks.py:33-35` for debug short-circuit.
2. Inspect `file.meta['deletion_failed']` behavior in `files/tasks.py:27-28`, `:39-42`.
3. Verify storage backend errors in logs.
**Useful probes:**
- Task logs
- DB row metadata
**Likely root causes:**
- Local debug mode
- Read-only storage backend
- Prior deletion failure flag suppressing retries
**Regression test to add:**
- Task branch tests for debug and storage failure modes
**Senior lesson:** Cleanup code often contains operational safety valves that look like bugs until you inspect them.

## Scenario: Registration edit silently drops a value
**Reproduction:** Edit a registration; one field does not persist.
**First question:** Was the field hidden, manager-only, locked, or deleted?
**Narrowing path:**
1. Check `modify_registration` branch selection at `util.py:506-540`.
2. Confirm whether the field is in a manager-only section.
3. Confirm conditional visibility from merged old+new data.
**Useful probes:**
- Print `all_data_by_id`
- Inspect `hidden_fields`
**Likely root causes:**
- Field became hidden
- Field got locked
- Partial update omitted unchanged-but-needed context
**Regression test to add:**
- Extend `util_test.py:567-679` or `:927-1001`
**Senior lesson:** For partial updates, you often debug reconstructed logical state, not just payload shape.

## Scenario: Category page feels slow
**Reproduction:** Category display or search has poor latency.
**First question:** Query count issue or too much data per request?
**Narrowing path:**
1. Inspect eager loading choices in `categories/controllers/display.py:243-250`, `:297-306`.
2. Check whether a deferred endpoint is being loaded too early.
3. Profile exact query count around event-list requests.
**Useful probes:**
- Query logging
- Timing around `event_query.all()`
**Likely root causes:**
- N+1 from missing eager load
- loading too many months/events
- expensive search ordering
**Regression test to add:**
- performance-focused query-count test if available in local tooling
**Senior lesson:** Public pages often fail from accumulated “small” query costs, not dramatic bugs.
