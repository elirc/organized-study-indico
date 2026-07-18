# Performance Thinking

## Performance domains in this repo

- Request startup and middleware: `web/flask/app.py:465-506`
- DB query shape: `categories/controllers/display.py:243-250`, `checkin.py:82-89`
- Form rendering/state: `RegistrationFormSubmission.jsx:192-246`
- Worker cleanup batches: `files/tasks.py:31-48`, `registration/tasks.py:57-107`
- Asset build/runtime legacy cost: `web/flask/app.py:439-452`, `package.json`

## Measure first

- Start with query counts or slow endpoints before refactoring.
- For frontend flows, inspect network payloads and rerenders before memoizing.

## Likely hotspots

- Category display and event-list queries
- Registration participant list serialization (`display.py:196-211`, `:249-264`)
- Large registration exports/imports in `registration/util.py`
- Full-registration list endpoints for check-in (`checkin.py:78-89`)

## Hotspot checklists

- N+1 query smell: serialization loop over lazily loaded relationships
- Serial async work smell: cleanup or notification loops with external IO
- Oversized payload smell: “return full schema everywhere”
- Missing index smell: new lookup path without matching constraint/index review
