# Testing Strategy

## Current test layers

| Layer | Example | Best for |
| --- | --- | --- |
| Utility/unit-style tests | `registration/util_test.py:488-1001` | invariants and edge cases |
| Controller/API tests | `registration/controllers/api/checkin_test.py:41-123` | auth, serialization, mutation endpoints |
| Permission tests | `registration/controllers/management/permissions_test.py` | ACL semantics |
| Snapshot tests | `checkin_test.py:32-39` | stable response shapes |
| JS tests | `npm test`, `jest.config.js:39-74` | component and frontend utility behavior |

## What belongs where

- Unit/utility tests: field behavior, conditional logic, state transitions.
- Controller/API tests: route wiring, authz, request/response shape.
- Integration tests: any change touching request handling + DB + side effects.
- UI tests: components with non-trivial visibility or submit shaping.

## What not to test

- Pure framework behavior already covered upstream.
- Internal implementation details when a public behavior assertion is cleaner.

## Fixture/testing habits

- pytest fixture stack is centralized in `indico/testing/pytest_plugin.py:15-23`
- Snapshot cleanup removes dynamic data in `checkin_test.py:32-38`
- CI provisions Postgres extensions and Redis, so some tests are integration-heavy by design (`ci.yml:117-138`)
