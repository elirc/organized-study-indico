# Writing Tests Here

## Recipes

### 1. Happy-path API test

- Model: `checkin_test.py:68-99`
- Use fixture-created auth headers and assert full schema response.

### 2. Validation failure test

- Model: add around `util.py:369-373` or `:1175-1199`
- Assert invalid email or hidden required field behavior.

### 3. Permission failure test

- Model: `checkin_test.py:41-66`
- Remove scope or permission and assert `403`.

### 4. Cross-resource rejection

- Suggested target: nested registration lookup in check-in API
- Assert a registration from another regform does not resolve.

### 5. Async side-effect behavior

- Suggested target: file deletion deferral in `modify_registration`
- Assert reference removal happens even before physical delete task.

### 6. Cache/query invalidation

- Suggested target: category/event display if you touch query-shaping or session-backed view state.

### 7. Migration/schema behavior

- Follow `DEVELOPMENT.md:14-27`
- Add migration tests if you change nullable/retention/uniqueness behavior.

### 8. UI state behavior

- Suggested target: hidden-field stripping or update-mode changed-values behavior in `RegistrationFormSubmission.jsx:175-180`

## Commands

```bash
# inferred
pytest indico/modules/events/registration/util_test.py -q
pytest indico/modules/events/registration/controllers/api/checkin_test.py -q
npm test
```

## Verification Notes

- Test commands were inferred from the repo layout and CI, not executed successfully during this pass.
