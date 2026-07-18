# Pattern Catalog

## Pattern: Central Request Transaction Wrapper
**Problem it solves:** Keeps controllers from open-coding commit/rollback behavior.
**General shape:** Do all request work through a common handler that owns CSRF, access checks, commit, rollback, and response shaping.
**Real example:** `indico/web/rh.py:291-339`
**Second example:** `indico/web/http_api/hooks/base.py:189-198`
**Why this implementation works:** All RH subclasses inherit the same transaction policy.
**Failure modes:**
- Helper code assumes it already committed.
- New endpoints bypass RH and lose consistency.
**Use it when:**
- You want cross-cutting request guarantees.
**Avoid it when:**
- A task or CLI path has no request context.
**Drill:** Find one place where a utility flushes but does not commit and explain why.

## Pattern: Dynamic Blueprint Discovery
**Problem it solves:** Avoids a giant manual route registry.
**General shape:** Walk package directories, import only `blueprint.py` modules, and register discovered `Blueprint` objects.
**Real example:** `indico/web/flask/util.py:30-67`
**Second example:** Plugin blueprints are added later via signals in `indico/web/flask/app.py:357-369`
**Why this implementation works:** New feature modules can participate without central edits.
**Failure modes:**
- Import-time side effects in discovered modules.
- Naming collisions.
**Use it when:** Feature modules are numerous and follow convention.
**Avoid it when:** Startup determinism or import cost becomes dominant.
**Drill:** Explain why compatibility blueprints are split into a second set.

## Pattern: RH Access Hook
**Problem it solves:** Makes authorization a first-class controller concern.
**General shape:** Load objects in `_process_args`, then gate in `_check_access`.
**Real example:** `indico/modules/events/registration/controllers/display.py:126-141`, `:367-379`
**Second example:** `indico/modules/events/management/controllers/base.py:30-38`
**Why this implementation works:** Object loading and access control are separated but ordered.
**Failure modes:**
- Loading the wrong parent object before access checks.
- Forgetting containment checks.
**Use it when:** Access depends on loaded domain objects.
**Avoid it when:** Purely static public endpoint.
**Drill:** Find a controller where `_process_args` and `_check_access` together prevent IDOR-style access.

## Pattern: Two-Pass Conditional Validation
**Problem it solves:** Hidden conditional fields should not block submit, but active required fields should.
**General shape:** Parse loosely first to discover visibility, then parse again excluding hidden fields.
**Real example:** `indico/modules/events/registration/util.py:1175-1199`
**Second example:** Creation logic also recomputes hidden fields before persistence in `util.py:428-444`
**Why this implementation works:** It avoids trusting the browser’s hidden-field decisions.
**Failure modes:**
- One-pass validation incorrectly rejects or accepts data.
**Use it when:** Field requiredness depends on user-selected values.
**Avoid it when:** Schema is static.
**Drill:** Describe a tampered payload this pattern neutralizes.

## Pattern: Config-Driven Schema Synthesis
**Problem it solves:** Registration form fields are user-configurable.
**General shape:** Generate a schema from current form item definitions and runtime flags.
**Real example:** `indico/modules/events/registration/util.py:352-397`
**Second example:** Initial values derive from the same active field set in `util.py:203-223`
**Why this implementation works:** Form config and validation stay aligned.
**Failure modes:**
- Field config changes without matching validation behavior.
**Use it when:** Admin-defined forms drive request shape.
**Avoid it when:** Contract must stay static and versioned externally.
**Drill:** Which runtime flags change the generated schema?

## Pattern: Parent-Scoped Object Loading
**Problem it solves:** Prevents cross-resource access by ensuring child objects are fetched through their parent.
**General shape:** `.with_parent(parent)` or parent-specific filter plus local ID.
**Real example:** `checkin.py:65-68`, `:104-111`
**Second example:** `display.py:113-118`
**Why this implementation works:** Even valid object IDs from another scope fail lookup.
**Failure modes:**
- Direct global lookup by ID.
**Use it when:** Nested resources are exposed in routes.
**Avoid it when:** Object is globally scoped by design.
**Drill:** Find another nested lookup that uses containment.

## Pattern: Layered Authorization
**Problem it solves:** One auth mechanism rarely captures the full security intent.
**General shape:** Require transport credential scope plus domain permission.
**Real example:** `checkin.py:32-39` plus `management/controllers/base.py:30-38`
**Second example:** Private regform token plus event protection logic in `display.py:88-99`
**Why this implementation works:** Separate “can call API” from “can act on this domain object.”
**Failure modes:**
- Granting access based on token possession alone.
**Use it when:** API tokens and user permissions both matter.
**Avoid it when:** Static public route.
**Drill:** Explain the two layers in the check-in API.

## Pattern: Invitation Capability Token
**Problem it solves:** Allows controlled bypass of normal event access in targeted cases.
**General shape:** Tokenized invitation object with explicit flags like `skip_access_check` and `lock_email`.
**Real example:** `display.py:314-385`, `util.py:436-439`, `:451-460`
**Second example:** Decline flow in `display.py:520-546`
**Why this implementation works:** Capability is explicit and scoped to invitation state.
**Failure modes:**
- Broad bypass without test coverage.
**Use it when:** You need narrow, auditable access exceptions.
**Avoid it when:** Standard login/permission paths are sufficient.
**Drill:** What does `lock_email` protect against?

## Pattern: Signed Download Capability
**Problem it solves:** Allows time-bounded access to a file without exposing raw storage internals.
**General shape:** Generate tokenized URL and verify signature + object identity on download.
**Real example:** `indico/modules/files/controllers.py:100-109`
**Second example:** event logo signed downloads referenced by search results in `rg` output `indico/modules/events/models/events.py:535`
**Why this implementation works:** The token is bound to the file identifier and max age.
**Failure modes:**
- Unlimited token lifetime.
- Missing object/token identity comparison.
**Use it when:** Download access should be delegated safely.
**Avoid it when:** Normal session auth is enough and easier.
**Drill:** Why is UUID comparison after deserialization important?

## Pattern: Per-Item Cleanup Commit
**Problem it solves:** One bad delete should not abort cleanup for the whole batch.
**General shape:** Process each item, rollback on failure, commit each loop iteration.
**Real example:** `indico/modules/files/tasks.py:31-48`
**Second example:** registration field purge logs per item but commits at task end, showing a contrasting batch pattern (`registration/tasks.py:57-77`)
**Why this implementation works:** Lowers blast radius for storage cleanup.
**Failure modes:**
- Too many commits in very large batches.
**Use it when:** External storage failures are expected and items are independent.
**Avoid it when:** Strong all-or-nothing semantics are required.
**Drill:** Compare the blast radius of file cleanup vs registration purge.

## Pattern: Deferred Deletion After Reference Removal
**Problem it solves:** Prevents deleting a file still referenced if the current transaction fails.
**General shape:** Remove reference now, schedule physical deletion later, re-check before delete.
**Real example:** `registration/util.py:518-523`
**Second example:** `registration/tasks.py:110-120`
**Why this implementation works:** The delayed task aborts if the same file is still current.
**Failure modes:**
- Orphaned files if the task never runs.
**Use it when:** Physical deletion is riskier than reference removal.
**Avoid it when:** Delete must be synchronous and atomic.
**Drill:** What failure mode is explicitly described in `tasks.py:114-117`?

## Pattern: Hybrid Property + SQL Expression Pair
**Problem it solves:** Keeps business predicates usable both in Python and SQL.
**General shape:** define Python implementation plus `.expression`.
**Real example:** `models/registrations.py:345-406`
**Second example:** `models/registrations.py:384-406`
**Why this implementation works:** The same concept drives runtime checks and database filtering.
**Failure modes:**
- Python and SQL implementations drift apart.
**Use it when:** Querying by a derived rule is common.
**Avoid it when:** Simpler explicit helper functions are clearer.
**Drill:** Explain how `is_publishable` differs for participants vs public viewers.

## Pattern: Eager Loading For Serialization Endpoints
**Problem it solves:** Avoids N+1 queries and late lazy-load surprises during JSON serialization.
**General shape:** attach `joinedload`, `selectinload`, `undefer`, or `contains_eager` close to query creation.
**Real example:** `checkin.py:82-89`, `:104-110`
**Second example:** `categories/controllers/display.py:243-250`, `:297-306`
**Why this implementation works:** Serialization code gets predictable object graphs.
**Failure modes:**
- Over-eager loading of too much data.
**Use it when:** Response shape is known.
**Avoid it when:** Query fan-out would explode memory.
**Drill:** Identify which relations the check-in registration endpoint preloads and why.

## Pattern: Centralized Session Security Policy
**Problem it solves:** Keeps cookie, expiry, refresh, and CSRF behavior consistent.
**General shape:** custom session interface owns secure-cookie decisions and refresh heuristics.
**Real example:** `indico/web/flask/session.py:108-120`, `:175-273`
**Second example:** app-level SameSite default in `indico/web/flask/app.py:80`
**Why this implementation works:** Security behavior is not scattered across controllers.
**Failure modes:**
- Custom endpoints bypassing CSRF assumptions.
- Session refresh bugs around asset endpoints.
**Use it when:** Session semantics are application-specific.
**Avoid it when:** default framework behavior is enough.
**Drill:** Why does `csrf_protected` include auth endpoints even for unauthenticated users?

## Pattern: CI-As-Architecture-Constraint
**Problem it solves:** Keeps repo-specific invariants visible and enforced.
**General shape:** encode formatting, generated-file, i18n, and build expectations in CI.
**Real example:** `.github/workflows/ci.yml:40-112`
**Second example:** `Makefile:18-126`
**Why this implementation works:** Reviewers do not need to catch every mechanical issue manually.
**Failure modes:**
- CI and local workflows drift apart.
**Use it when:** Repo has many non-obvious invariants.
**Avoid it when:** Checks are too noisy to maintain trust.
**Drill:** Name two CI checks that reflect architectural choices, not style preferences.
