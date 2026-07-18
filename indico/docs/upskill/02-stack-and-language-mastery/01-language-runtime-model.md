# Language And Runtime Model

## Python request/runtime model in this repo

Concept:

- Flask request handlers run inside a shared RH pipeline instead of exposing raw view functions everywhere.
- SQLAlchemy work is usually accumulated during request processing and committed once in `indico/web/rh.py:315-317`.
- Session, config, current user, and request are context-local objects, so helpers often rely on ambient context.

Why it matters:

- If you think every helper commits immediately, you will misunderstand rollback behavior.
- If you move logic from RHs into tasks, ambient request/session assumptions can break.

Real code:

- Request orchestration: `indico/web/rh.py:245-339`
- App context bootstrap: `indico/web/flask/app.py:479-506`
- Session-local current user: `indico/web/flask/session.py:61-84`

Failure modes:

- Utility functions that implicitly expect `session.user`
- Side effects triggered before outer transaction completion
- Accidentally querying the DB during app startup; guarded by `indico/web/flask/app.py:315-333`

Drill:

- Find one registration helper that reads `session.user` and explain what would happen if you called it from a Celery task without a request context.

Self-grade:

- Weak: “Flask handles requests.”
- Solid: can explain RH commit/rollback timing.
- Strong: can name ambient-context dependencies and how to remove or isolate them.

## Async/background runtime model

Concept:

- Celery tasks are used for periodic cleanup and delayed file deletion.

Real code:

- Registration retention jobs: `indico/modules/events/registration/tasks.py:44-120`
- Generic unclaimed file cleanup: `indico/modules/files/tasks.py:22-48`

Why it matters:

- Async code runs without the ergonomics of a browser request and should be written for retryability and partial failure.

Pitfall checklist:

- Do not rely on request globals in tasks.
- Prefer bounded loops with per-item commit or careful batching when failure blast radius matters.
- Decide explicitly whether cleanup should be immediate or deferred.

## Browser/runtime model

Concept:

- Browser code in this repo is split between React-based flows and older JS patterns.
- Client code shapes UX state, but the server revalidates invariants.

Real code:

- Registration submit UI: `indico/modules/events/registration/client/js/form_submission/RegistrationFormSubmission.jsx:171-246`
- Legacy/older JS still exists and influences CSP/build choices: `indico/web/flask/app.py:439-452`

Why it matters:

- React components are not the only frontend idiom you will encounter.
- A safe change often means respecting both modern and legacy constraints.

Verification Notes:

- This page is based on runtime wiring and representative feature files, not a full audit of every frontend idiom in the repo.
