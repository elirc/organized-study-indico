# Mid-Level Feature Tickets

Each ticket here should start with a one-page design note before coding.

## Ticket 1: Add explicit task coverage for registration-retention purge
**Difficulty:** Medium
**Estimated time:** 1-2 days
**Skills practiced:** DB fixtures, privacy, async jobs
**Story:** As a maintainer, I want retention behavior protected by tests across registrations, files, and receipts.
**Risk:** privacy regression if incorrect
**Rollback:** revert tests only or task changes if behavior change was introduced

## Ticket 2: Add a query-count budget test for check-in registration list
**Difficulty:** Medium
**Estimated time:** 1 day
**Skills practiced:** performance, SQLAlchemy loading
**Anchors:** `checkin.py:78-89`

## Ticket 3: Extract category event-list query building into helper(s)
**Difficulty:** Medium
**Estimated time:** 1-2 days
**Skills practiced:** refactoring, test preservation
**Anchors:** `categories/controllers/display.py:282-314`
**Risk:** subtle ordering/filter regressions

## Ticket 4: Add better regression coverage for invitation-based restricted registration access
**Difficulty:** Medium
**Estimated time:** 1 day
**Anchors:** `display.py:367-385`, `:520-546`

## Ticket 5: Add cleanup retry observability for file deletion failures
**Difficulty:** Medium
**Estimated time:** 1-2 days
**Skills practiced:** ops, logging, task design
**Anchors:** `files/tasks.py:38-45`
**Risk:** changing operational semantics; keep default behavior stable

## Ticket 6: Create a reusable helper for parent-scoped nested resource loading in registration APIs
**Difficulty:** Medium
**Estimated time:** 1-2 days
**Anchors:** `checkin.py:63-68`, `:101-111`

## Ticket 7: Add tests for OAuth trusted-app and remembered-scope consent behavior
**Difficulty:** Medium
**Estimated time:** 1-2 days
**Anchors:** `oauth/controllers.py:79-102`

## Ticket 8: Add a targeted UI test around hidden-field stripping in registration submission
**Difficulty:** Medium
**Estimated time:** 1 day
**Anchors:** `RegistrationFormSubmission.jsx:171-180`

## Ticket 9: Make CI command parity easier with a contributor-friendly composite command or docs update
**Difficulty:** Medium
**Estimated time:** 1 day
**Anchors:** `.github/workflows/ci.yml:40-194`, `Makefile:18-126`

## Ticket 10: Add direct tests for signed file download expiry and mismatch cases
**Difficulty:** Medium
**Estimated time:** 1 day
**Anchors:** `files/controllers.py:100-109`
