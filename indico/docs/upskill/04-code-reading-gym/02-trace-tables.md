# Trace Tables

## UI to API trace: Registration submit

| Step | File/line | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| Form state | `RegistrationFormSubmission.jsx:171-180` | Final Form values | browser | hidden and privacy-only values omitted | stale hidden fields |
| POST handler | `display.py:403-411` | request payload | controller | schema selected, parsed, then persisted | trusting UI |
| Schema parse | `util.py:1175-1199` | raw request -> validated dict | validation layer | hidden fields excluded on second pass | false required failures |
| Create | `util.py:424-450` | dict -> ORM graph | domain layer | fields mapped to `RegistrationData` rows | manager-only leakage |

## Persistence trace: Registration visibility

| Step | File/line | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| Form config | `forms.py:141-168` | enum settings | regform model | public/participant visibility rules stored | confusing config |
| User choice | `util.py:460-461` | consent enum | create flow | persisted on registration | default mismatch |
| Publishability | `registrations.py:345-382` | registration + viewer type | model/hybrid | Python and SQL implementations | drift between implementations |

## Auth trace: Check-in API access

| Step | File/line | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| Bearer token | `web/rh.py:388-403` | OAuth scope requirement | RH layer | scope attached to endpoint | missing scope enforcement |
| Event permission | `management/controllers/base.py:30-38` | user/event -> bool | domain auth | event ACL check | overbroad manager rights |
| Endpoint load | `checkin.py:101-111` | scoped route IDs -> registration | controller | parent-scoped lookup | cross-regform access |

## Error trace: File cleanup failure

| Step | File/line | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| Task select | `files/tasks.py:24-29` | candidate file rows | task | unclaimed, old, not failed before | over-selection |
| Delete failure | `files/tasks.py:38-45` | exception | task | rollback + flag/log | infinite retries or silent leaks |
| Metadata mark | `files/tasks.py:39-42` | file.meta | persistence | sets `deletion_failed` | stale dead-letter state |
