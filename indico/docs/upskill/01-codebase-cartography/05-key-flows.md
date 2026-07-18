# Key Flows

## Flow: Public Registration Submission
**Why this flow matters:** This is the best first full-stack teaching flow in the repo. It shows UI state shaping, server-side validation, authorization nuance, persistence, notifications, and request-level transaction handling.
**Open these files first:**
- `indico/modules/events/registration/client/js/form_submission/RegistrationFormSubmission.jsx:171-190` - submit shaping and redirect behavior
- `indico/modules/events/registration/controllers/display.py:355-443` - GET/POST handling and access rules
- `indico/modules/events/registration/util.py:352-397` - dynamic schema creation
- `indico/modules/events/registration/util.py:421-470` - persistence and side effects
- `indico/web/rh.py:307-317` - commit and queued email flush
**Trace:**
| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | UI | `RegistrationFormSubmission.jsx:171-180` | Hidden fields and privacy checkbox are stripped; update mode sends only changed values | final-form state -> JSON | trusting UI only would be unsafe |
| 2 | Controller | `display.py:403-411` | POST checks registerability, builds schema, parses form data, creates registration | request -> validated dict | stale assumptions on form state |
| 3 | Validation | `util.py:352-397` | Schema is generated from active fields and regform settings | regform metadata -> Marshmallow schema | field config drift |
| 4 | Conditional validation | `util.py:1175-1199` | Data is parsed twice to exclude currently hidden conditional fields | raw form -> filtered validated data | hidden required fields |
| 5 | Persistence | `util.py:422-470` | Registration rows and field data rows are created; invitation may be bound | dict -> ORM graph | manager-only or hidden-field leakage |
| 6 | Side effects | `util.py:464-469`, `notifications.py:76-108` | creation signal, notifications, logs | ORM objects -> queued emails/logs | sending wrong locale or wrong attachments |
| 7 | Transaction | `web/rh.py:315-317` | DB commit then flush queued email work | unit of work -> committed state | failure ordering assumptions |
**Validation and authorization:**
`display.py:367-379` layers private-form token checks, invitation bypass logic, restricted protected-event access, and login-required enforcement. `util.py:369-373` validates email uniqueness/ownership through `check_registration_email`, while `util.py:1175-1199` prevents hidden conditional fields from producing false required-field errors.
**Persistence and side effects:**
`util.py:424-450` creates the `Registration` object and attaches `RegistrationData` rows. `util.py:457-466` marks invitations accepted, synchronizes state, emits signals, and triggers notification functions before the RH-level commit completes.
**Tests that cover it:**
- `indico/modules/events/registration/util_test.py:488-565`
- `indico/modules/events/registration/util_test.py:838-1001`
**What juniors usually miss:**
- The frontend and backend both remove hidden fields for different reasons.
- `require_login` and `require_user` are not the same invariant.
- Notifications are orchestrated before the outer RH commits, but actual email flush happens later.
**What seniors notice:**
- Dynamic schema generation means field configuration is effectively part of the runtime contract.
- Invitation-based bypasses widen the auth surface and deserve targeted regression tests.
- The RH-level transaction wrapper means utility functions may look committed when they are not.
**Drill:**
Explain why `load_registration_schema` needs two parses and what attack or bug it prevents.
**Self-grade:**
- Basic: can name the POST controller and the create helper.
- Solid: can trace hidden conditional fields through UI and server validation.
- Strong: can explain invariants, side-effect timing, and the failure mode if backend validation trusted the UI.

## Flow: Registration Modification With Conditional Fields
**Why this flow matters:** It teaches partial updates, hidden-field cleanup, manager-only fields, and safe mutation of existing state.
**Open these files first:**
- `indico/modules/events/registration/controllers/display.py:475-503`
- `indico/modules/events/registration/util.py:473-540`
- `indico/modules/events/registration/util_test.py:567-679`
- `indico/modules/events/registration/util_test.py:927-1001`
**Trace:**
| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Controller | `display.py:483-498` | Access checks ensure modifiable registration or redirect | request -> registration | editing via wrong token/user |
| 2 | Mutation helper | `util.py:489-536` | Existing data is merged with partial payload | partial payload -> full logical state | accidental data loss |
| 3 | Conditional cleanup | `util.py:493-524` | Hidden fields are removed; file deletion can be deferred | hidden field ids -> delete/remove actions | orphaned files or stale answers |
| 4 | Tests | `util_test.py:613-679`, `:971-1001` | Manager-only and hidden-field invariants are asserted | fixtures -> invariant proof | false confidence if edge cases missing |
**Validation and authorization:**
Access is enforced by `display.py:483-486`. Partial update semantics are protected by merging existing values before computing hidden fields in `util.py:491-494`.
**Persistence and side effects:**
For file fields that become hidden, the previous file may be deleted asynchronously via Celery countdown in `util.py:518-523`.
**Tests that cover it:**
- `indico/modules/events/registration/util_test.py:567-679`
- `indico/modules/events/registration/util_test.py:927-1001`
**What juniors usually miss:**
- PATCH-like updates still need the server to reason over the full logical field state.
- Hidden fields are not just ignored; existing persisted data may need deletion.
**What seniors notice:**
- Asynchronous cleanup after field hiding creates a consistency window that is acceptable only because the reference is removed first.
- Manager-only fields are an authorization concern, not just a UI concern.
**Drill:**
Describe what should happen if a user submits a value for a field that is currently hidden due to unmet conditions.
**Self-grade:**
- Basic: can point to the modify helper.
- Solid: can explain why existing data is merged before hidden-field calculation.
- Strong: can explain file cleanup timing and the invariant around manager-only fields.

## Flow: Check-in API Authorization And Update
**Why this flow matters:** It shows a real API surface with token scope, event permission, eager loading, and update semantics.
**Open these files first:**
- `indico/modules/events/registration/blueprint.py:270-290` - route exposure
- `indico/modules/events/registration/controllers/api/checkin.py:32-123` - authz and PATCH logic
- `indico/modules/events/management/controllers/base.py:22-47` - event permission gating
- `indico/modules/events/registration/controllers/api/checkin_test.py:25-123` - regression coverage
**Trace:**
| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Transport/auth | `checkin.py:32-39` | RH is CORS-enabled, JSON-errors-wrapped, and requires OAuth scope `registrants` | bearer token -> request user | under-protected API |
| 2 | Domain auth | `management/controllers/base.py:30-38` | event permission must also allow check-in | user/event -> boolean | token-only access mistake |
| 3 | Read path | `checkin.py:101-114` | registration is loaded with related data for serialization | event/regform/id -> ORM object | N+1 or missing fields |
| 4 | Write path | `checkin.py:116-123` | checked-in and paid are updated independently | JSON patch -> state change | mixed semantic update bugs |
| 5 | Tests | `checkin_test.py:41-123` | scope, permission, snapshots, and mutation are asserted | fixture tokens -> API responses | auth gaps |
**Validation and authorization:**
This flow is explicitly two-layered: OAuth scope via `@oauth_scope('registrants')` and event permission via `PERMISSION = ('registration', 'registration_checkin')`.
**Persistence and side effects:**
Check-in emits `signals.event.registration_checkin_updated` on attendance changes (`checkin.py:118-120`). Payment toggling delegates to payment utilities (`checkin.py:121-122`).
**Tests that cover it:**
- `indico/modules/events/registration/controllers/api/checkin_test.py:41-123`
**What juniors usually miss:**
- Scope and permission are both required.
- `ticket_uuid` lookup is a separate endpoint with a different identifier surface.
**What seniors notice:**
- API update handlers that mix attendance and payment should be reviewed for audit/logging expectations.
- The picture endpoint avoids signed-URL redirects because CORS headers would be lost (`checkin.py:190-198`).
**Drill:**
If a personal token has `registrants` scope but the user lacks `registration_checkin`, should the request pass? Explain using file anchors.
**Self-grade:**
- Basic: can point to the access decorators.
- Solid: can explain the dual authorization requirement.
- Strong: can identify why the picture endpoint does not reuse a generic send helper.

## Flow: Public Category Display
**Why this flow matters:** This is a good example of public-page controller composition, query shaping, and progressive data loading.
**Open these files first:**
- `indico/modules/categories/controllers/display.py:240-314`
- `indico/modules/categories/controllers/display.py:218-237`
- `indico/modules/categories/controllers/display.py:160-182`
**Trace:**
| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Controller args | `display.py:252-256` | current time and flat-view mode are derived | request -> category view params | timezone confusion |
| 2 | Render | `display.py:261-269` | root and non-root categories render different templates | category -> template context | accidental root-only assumptions |
| 3 | Deferred data | `display.py:234-237` | subcategory event counts are loaded separately | category children -> JSON | extra request complexity |
| 4 | Search | `display.py:160-182` | title match query prefers favorites and exact matches | query text -> JSON list | unbounded search |
| 5 | Incremental event list | `display.py:272-314` | before/after month loading returns HTML blocks | date window -> HTML fragment | duplicated filtering logic |
**Validation and authorization:**
These are public display paths, so the main concerns are category visibility and query correctness rather than identity-bound authorization.
**Persistence and side effects:**
Primarily read-only; the main engineering concern is query shape and rendering cost.
**Tests that cover it:**
- `indico/modules/categories/controllers/display_test.py`
**What juniors usually miss:**
- Not all expensive data is loaded in the first request.
- Category pages are assembled from multiple endpoints and templates.
**What seniors notice:**
- The controller is doing a lot of view orchestration and query tuning in one file, which is productive but increases cognitive load.
- Search ordering bakes in UX policy.
**Drill:**
List three different places in this controller where eager loading is used to control query behavior.
**Self-grade:**
- Basic: can explain root vs non-root rendering.
- Solid: can name the separate AJAX-style endpoints that support the display page.
- Strong: can identify likely query hotspots and why they exist.

## Flow: OAuth Authorization Consent
**Why this flow matters:** This is the clearest repo-local example of protocol logic, consent memory, and trusted-client shortcuts.
**Open these files first:**
- `indico/modules/oauth/controllers.py:38-124`
- `indico/modules/oauth/controllers.py:127-205`
**Trace:**
| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Metadata | `controllers.py:38-59` | RFC 8414 metadata is exposed | config -> JSON | bad protocol metadata |
| 2 | Consent grant | `controllers.py:65-77` | authorization requests are converted into a grant or error page | request -> authlib grant | grant parsing bugs |
| 3 | Consent policy | `controllers.py:79-102` | trusted apps auto-authorize; prior scopes suppress prompts | app + prior link -> UI/decision | overbroad consent |
| 4 | Token issuance | `controllers.py:105-124` | token/introspect/revoke endpoints delegate to auth server | OAuth request -> response | protocol misuse |
**Validation and authorization:**
`RHOAuthAuthorize` inherits `RHProtected`, so user login is required (`controllers.py:62-63`, `web/rh.py:371-380`).
**Persistence and side effects:**
User-authorized scopes are inferred from `OAuthApplicationUserLink` (`controllers.py:91-100`); admin routes create, modify, reset, and revoke apps (`controllers.py:135-205`).
**Tests that cover it:**
- No direct OAuth controller test file was confirmed during this pass. Mark as investigate.
**What juniors usually miss:**
- Trusted applications bypass interactive consent by design.
- Repeated consent is scope-sensitive, not just app-sensitive.
**What seniors notice:**
- Trusted-app shortcuts are a sharp edge and deserve disciplined admin controls.
- OAuth endpoints intentionally disable CSRF because they rely on protocol secrets or non-browser clients (`controllers.py:63`, `:107`, `:114`, `:121`).
**Drill:**
Explain why CSRF is disabled on token endpoints but not globally across the repo.
**Self-grade:**
- Basic: can identify authorize vs token endpoints.
- Solid: can explain prior-scope reuse.
- Strong: can discuss trusted-client tradeoffs and required admin discipline.

## Flow: Generic File Upload And Download
**Why this flow matters:** This is a reusable subsystem pattern: upload validation, context-aware storage, signed downloads, and delayed cleanup.
**Open these files first:**
- `indico/modules/files/controllers.py:26-50`
- `indico/modules/files/controllers.py:77-109`
- `indico/modules/files/tasks.py:22-48`
**Trace:**
| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Upload RH | `controllers.py:33-39` | file presence, size, and allowlist validation run | multipart upload -> file object | oversized or invalid uploads |
| 2 | Storage | `controllers.py:41-49` | file is persisted with a storage context and optional metadata | stream -> File row/object | incorrect storage scoping |
| 3 | Info/delete | `controllers.py:77-97` | only authenticated users can inspect/delete by UUID | file uuid -> file row | deleting claimed file |
| 4 | Download | `controllers.py:100-109` | signed token must match file UUID | query token -> response | insecure direct object reference |
| 5 | Cleanup | `tasks.py:22-48` | unclaimed files older than 1 day are deleted | old file rows -> storage deletes | storage failure or dev-mode assumptions |
**Validation and authorization:**
Size validation uses `validate_upload_file_size` (`controllers.py:35-36`) and app-wide upload max is wired in `indico/web/flask/app.py:75-76`. Downloads require a timed signature via `secure_serializer.loads(..., max_age=86400)` (`controllers.py:103-106`).
**Persistence and side effects:**
Cleanup is a periodic Celery task that skips deletion in debug mode and rolls back DB changes on storage errors (`tasks.py:31-48`).
**Tests that cover it:**
- No direct file controller/task tests were confirmed during this pass. Mark as investigate.
**What juniors usually miss:**
- Upload acceptance and durable claim/ownership are separate concerns.
- Signed download URLs are a capability mechanism, not just obscurity.
**What seniors notice:**
- Cleanup loops that commit per file reduce rollback blast radius.
- `meta['deletion_failed']` is a lightweight dead-letter marker.
**Drill:**
Why does `RHDeleteFile` forbid deleting claimed files, and what background mechanism handles abandoned ones?
**Self-grade:**
- Basic: can explain upload vs download paths.
- Solid: can explain the purpose of signed download tokens and unclaimed-file cleanup.
- Strong: can discuss failure handling and blast radius in the cleanup task.

## Flow: Registration Retention Purge
**Why this flow matters:** It teaches privacy-driven deletion, file cleanup, and scheduled data lifecycle enforcement.
**Open these files first:**
- `indico/modules/events/registration/tasks.py:44-120`
- `indico/modules/events/registration/models/forms.py:291-307`
**Trace:**
| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Field purge task | `tasks.py:44-77` | expired field data is reset or deleted, file fields are deleted | field retention rules -> scrubbed answers | wrong default replacement |
| 2 | Registration purge task | `tasks.py:79-107` | expired registrations are deleted and forms marked purged | expired regforms -> deleted registrations | accidental over-deletion |
| 3 | Form model | `forms.py:291-307` | regforms define retention policy and purged state | schema columns -> job policy | missing migration/test coverage |
**Validation and authorization:**
No request auth here; safety comes from precise query predicates and idempotent-ish deletion behavior.
**Persistence and side effects:**
Files and receipts are specially handled before deleting registrations. Forms are also closed and marked purged.
**Tests that cover it:**
- No direct task tests were confirmed during this pass. Mark as investigate.
**What juniors usually miss:**
- Retention work is not just DB row deletion; files and receipts matter.
- "Purged" is a durable state that changes future behavior.
**What seniors notice:**
- Privacy deletion jobs should be among the first places to inspect for correctness and auditability.
- Default-value replacement during field purge is a compatibility choice for frontend consumers.
**Drill:**
Explain why file fields are treated differently from scalar field data in retention purge.
**Self-grade:**
- Basic: can identify the two scheduled registration-retention tasks.
- Solid: can explain why purged forms are also closed.
- Strong: can discuss privacy, compatibility, and rollback implications.

## Flow: CI Validation Pipeline
**Why this flow matters:** Senior contributors learn a codebase partly by seeing what the maintainers enforce automatically.
**Open these files first:**
- `.github/workflows/ci.yml:20-194`
- `Makefile:1-126`
- `pytest.ini:1-28`
- `jest.config.js:1-74`
**Trace:**
| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Install | `ci.yml:20-38` | Python and Node deps are installed | lock/manifests -> env | version skew |
| 2 | Lint | `ci.yml:40-112` | style, headers, i18n, typecheck, CSS checks run | source tree -> annotations | local/CI mismatch |
| 3 | Python tests | `ci.yml:113-159` | postgres + redis backed pytest job runs | fixtures -> test outcomes | env setup drift |
| 4 | JS tests/build | `ci.yml:160-194` | Jest then asset build | frontend source -> bundle/test results | build-only regressions |
**Validation and authorization:**
Not a product flow, but it defines what maintainers will reject before review completes.
**Persistence and side effects:**
The Python test job provisions Postgres extensions `unaccent` and `pg_trgm` (`ci.yml:126-135`), which is a strong hint about real DB dependencies.
**Tests that cover it:**
- The flow is itself the test harness.
**What juniors usually miss:**
- CI checks more than unit tests.
- Repo-specific generated-file validations can fail even when logic is correct.
**What seniors notice:**
- Production-grade repos often enforce translation, headers, and asset integrity, not just formatting.
- Local contributor docs should mirror CI to reduce surprise.
**Drill:**
List three checks from CI that are not just "run the tests."
**Self-grade:**
- Basic: can name pytest and jest.
- Solid: can explain the extra lint/generated-file checks.
- Strong: can infer why Postgres extensions and Redis are part of the test environment.
