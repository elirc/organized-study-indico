# Review Katas

## Kata 1: “Simplify registration submit by trusting hidden fields”
**Author intent:** Reduce backend complexity.
**Fake diff summary:**
- Removes second parse in `load_registration_schema`
- Trusts frontend hidden-field stripping
**Files this resembles:**
- `indico/modules/events/registration/util.py:1175-1199`
**Your task:** Review this PR.
**Expected findings:**
Blocking:
- Removes a server-side trust-boundary check.
Important:
- Likely breaks conditional required-field behavior.
Optional:
- Add explicit comment if refactor keeps behavior.
**Good review comment example:**
> This looks smaller, but it removes the backend’s protection against tampered payloads. Can we keep the two-pass parse or replace it with an equivalent server-side visibility check?

## Kata 2: “Load registration by ID directly”
**Author intent:** Make code shorter.
**Fake diff summary:**
- replaces `.with_parent(self.regform)` with global ID lookup
**Files this resembles:**
- `indico/modules/events/registration/controllers/api/checkin.py:101-111`
**Your task:** Review this PR.
**Expected findings:**
Blocking:
- Possible cross-regform access / IDOR.
Important:
- Loses parent-scoped containment guarantee.
Optional:
- None.
**Good review comment example:**
> We should keep the parent-scoped lookup here. The shorter query widens the access surface because a valid registration ID from another form could be resolved.

## Kata 3: “Send email immediately after create”
**Author intent:** Make notifications more obvious.
**Fake diff summary:**
- calls direct send before outer transaction completes
**Files this resembles:** `registration/util.py:464-469`, `web/rh.py:315-317`
**Expected findings:**
Blocking:
- Email may send for a transaction that later rolls back.
Important:
- Violates existing transaction/side-effect ordering.
Optional:
- Improve docs/comments instead.

## Kata 4: “Drop OAuth scope check because event managers are trusted”
**Author intent:** Reduce auth confusion.
**Files this resembles:** `checkin.py:32-39`
**Expected findings:**
Blocking:
- Weakens API boundary.
Important:
- Conflates session-based management with token-based API access.
Optional:
- Improve docs/test naming.

## Kata 5: “Delete all unclaimed files in one transaction”
**Author intent:** Make cleanup atomic.
**Files this resembles:** `files/tasks.py:31-48`
**Expected findings:**
Blocking:
- Not strictly blocking, but high-risk operational regression if one bad file aborts whole batch.
Important:
- Larger blast radius on storage failures.
Optional:
- Benchmark before changing commit pattern.

## Kata 6: “Return minimal JSON from check-in PATCH”
**Author intent:** Smaller responses.
**Files this resembles:** `checkin.py:113-123`
**Expected findings:**
Blocking:
- Maybe not blocking, but likely a contract break for clients.
Important:
- Existing schema-backed response should be treated as public contract.
Optional:
- Add versioning discussion.

## Kata 7: “Remove trusted-app auto authorize”
**Author intent:** Make OAuth safer.
**Files this resembles:** `oauth/controllers.py:87-99`
**Expected findings:**
Blocking:
- None by default.
Important:
- Behavior change for system apps; needs migration/product discussion.
Optional:
- Add audit trail/rationale docs.

## Kata 8: “Inline category query options into template code”
**Author intent:** Keep controller shorter.
**Files this resembles:** `categories/controllers/display.py:240-314`
**Expected findings:**
Blocking:
- None necessarily.
Important:
- Moves persistence decisions into rendering path; worse separation.
Optional:
- Suggest extracting query helpers instead.
