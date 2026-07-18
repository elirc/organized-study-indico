# Good First Tickets

## Ticket 1: Add targeted tests for unclaimed-file cleanup debug behavior
**Difficulty:** Easy
**Estimated time:** 1-2 hours
**Skills practiced:** pytest, task testing, operational reasoning
**Story:** As a maintainer, I want cleanup debug behavior covered so local development changes do not accidentally delete files.
**Why this is a good contribution:** Low-risk, high-signal, no product contract change.
**Acceptance criteria:**
- [ ] A test covers the debug-mode skip path in `delete_unclaimed_files`
- [ ] A test covers the normal deletion branch
**Read these anchors first:**
- `indico/modules/files/tasks.py:22-48` - task behavior
**Files likely touched:**
- `indico/modules/files/*_test.py` - new tests
**Implementation plan:**
1. Create a task test file if none exists.
2. Fixture an unclaimed file older than one day.
3. Assert skip/log behavior in debug mode.
**What could go wrong:**
- Overmocking storage instead of testing meaningful behavior.
**Suggested checks:**
- run the new narrow pytest target
**Review questions:**
- Does the test verify behavior, not implementation trivia?

## Ticket 2: Add parent-scope regression test for check-in registration lookup
**Difficulty:** Easy
**Estimated time:** 1-2 hours
**Skills practiced:** authorization, route tests
**Story:** As a maintainer, I want confidence that check-in endpoints cannot resolve registrations from another form.
**Why this is a good contribution:** Protects a security boundary.
**Acceptance criteria:**
- [ ] Test fails if a registration from another regform is requested
**Read these anchors first:**
- `indico/modules/events/registration/controllers/api/checkin.py:101-111`
- `indico/modules/events/registration/controllers/api/checkin_test.py:41-123`
**Files likely touched:**
- `indico/modules/events/registration/controllers/api/checkin_test.py`
**Implementation plan:**
1. Create a second regform/registration fixture.
2. Call the endpoint with mismatched IDs.
3. Assert 404 or equivalent rejection.
**What could go wrong:**
- Building the wrong fixture topology.
**Suggested checks:** targeted pytest
**Review questions:** Does the test prove containment, not just permission failure?

## Ticket 3: Add retention-task tests for field purge default-value behavior
**Difficulty:** Medium
**Estimated time:** 2-4 hours
**Skills practiced:** tasks, data lifecycle, field semantics
**Story:** As a maintainer, I want privacy purge behavior tested for structured defaults.
**Why this is a good contribution:** High-value privacy path with moderate blast radius.
**Acceptance criteria:**
- [ ] File fields and structured fields are covered
- [ ] Purged fields set `is_purged`
**Read these anchors first:**
- `indico/modules/events/registration/tasks.py:44-77`
**Files likely touched:**
- new `indico/modules/events/registration/tasks_test.py`

## Ticket 4: Add docs comment clarifying two-pass conditional validation
**Difficulty:** Easy
**Estimated time:** 30-60 minutes
**Skills practiced:** code reading, precise writing
**Story:** As a future contributor, I want the hidden-field validation rule easier to understand.
**Why this is a good contribution:** Tiny blast radius, real onboarding value.
**Acceptance criteria:**
- [ ] Comment explains why two parses exist without restating code mechanically
**Read these anchors first:**
- `indico/modules/events/registration/util.py:1175-1199`
**Files likely touched:**
- `indico/modules/events/registration/util.py`

## Ticket 5: Add file-download token expiry test
**Difficulty:** Easy
**Estimated time:** 1-2 hours
**Skills practiced:** signed URLs, security tests
**Story:** As a maintainer, I want a regression test that expired file tokens fail.
**Read these anchors first:**
- `indico/modules/files/controllers.py:100-109`
**Files likely touched:**
- new file controller test

## Ticket 6: Add check-in API test for picture endpoint CORS-safe path
**Difficulty:** Medium
**Estimated time:** 2-3 hours
**Skills practiced:** API testing, file fields
**Story:** As a maintainer, I want coverage for picture retrieval in check-in responses.
**Read these anchors first:**
- `indico/modules/events/registration/controllers/api/checkin.py:169-198`

## Ticket 7: Add category-search ordering test for exact-match preference
**Difficulty:** Easy
**Estimated time:** 1-2 hours
**Skills practiced:** query behavior tests
**Read these anchors first:**
- `indico/modules/categories/controllers/display.py:160-182`

## Ticket 8: Add explicit test for manager-only field ignoring on public registration create
**Difficulty:** Easy
**Estimated time:** 1 hour
**Skills practiced:** authorization invariants
**Read these anchors first:**
- `indico/modules/events/registration/util.py:435-442`
- `indico/modules/events/registration/util_test.py:532-565`

## Ticket 9: Add test for private regform token rejection without invitation
**Difficulty:** Medium
**Estimated time:** 2 hours
**Skills practiced:** access-control testing
**Read these anchors first:**
- `indico/modules/events/registration/controllers/display.py:88-99`, `:367-375`

## Ticket 10: Add test for trusted OAuth app auto-authorize branch
**Difficulty:** Medium
**Estimated time:** 2-4 hours
**Skills practiced:** auth flow testing
**Read these anchors first:**
- `indico/modules/oauth/controllers.py:79-99`
**What could go wrong:** OAuth test setup may be non-trivial; confirm existing fixtures first.

## Ticket 11: Add narrow docs/tests around session hard expiry semantics
**Difficulty:** Easy
**Estimated time:** 1-2 hours
**Skills practiced:** session security, tests
**Read these anchors first:**
- `indico/web/flask/session.py:143-195`
- `indico/web/flask/session_test.py`

## Ticket 12: Add test that `load_registration_schema` ignores hidden field payload
**Difficulty:** Easy
**Estimated time:** 1-2 hours
**Skills practiced:** server trust boundaries
**Read these anchors first:**
- `indico/modules/events/registration/util.py:1175-1199`
- `indico/modules/events/registration/util_test.py:838-1001`

## Ticket 13: Add task test for `delete_previous_registration_file` no-op safety check
**Difficulty:** Easy
**Estimated time:** 1-2 hours
**Skills practiced:** delayed task reasoning
**Read these anchors first:**
- `indico/modules/events/registration/tasks.py:110-120`

## Ticket 14: Improve command docs to mirror CI exactly
**Difficulty:** Easy
**Estimated time:** 1 hour
**Skills practiced:** contributor experience
**Read these anchors first:**
- `.github/workflows/ci.yml:20-194`
- `Makefile:1-126`

## Ticket 15: Add permission-failure test for personal-token management when disabled
**Difficulty:** Medium
**Estimated time:** 2 hours
**Skills practiced:** authz, user settings
**Read these anchors first:**
- `indico/modules/oauth/controllers.py:278-318`

## Ticket 16: Add comment or helper extraction for check-in PATCH dual update semantics
**Difficulty:** Easy
**Estimated time:** 1 hour
**Skills practiced:** readability refactoring
**Read these anchors first:**
- `indico/modules/events/registration/controllers/api/checkin.py:116-123`

## Ticket 17: Add test that signed file token must match file UUID, not just be valid
**Difficulty:** Easy
**Estimated time:** 1-2 hours
**Skills practiced:** capability-token security
**Read these anchors first:**
- `indico/modules/files/controllers.py:103-106`
