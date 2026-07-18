# File Reading Order

## Junior path

| File | Why it matters | Look for | Do not get distracted by |
| --- | --- | --- | --- |
| `README.md` | product/domain overview | major product nouns | marketing copy |
| `.github/workflows/ci.yml` | tells you what "done" means | install, lint, test jobs | YAML syntax trivia |
| `pyproject.toml` | Python entry points | `indico` CLI, Python version | packaging edge cases |
| `package.json` | frontend stack/tooling | React version, scripts | every dependency |
| `indico/web/flask/app.py` | app startup | extension wiring, blueprint registration | every template helper |
| `indico/web/flask/util.py` | route discovery and RH wrapping | `discover_blueprints`, `make_view_func` | helper functions you do not need yet |
| `indico/web/rh.py` | universal request contract | CSRF, `_check_access`, commit/rollback | URL normalization details at first pass |
| `indico/modules/events/registration/blueprint.py` | feature map | public vs management vs API routes | every single endpoint name |
| `indico/modules/events/registration/controllers/display.py` | end-to-end public flow | GET vs POST, access checks | participant list details on first read |
| `indico/modules/events/registration/util.py` | real business logic | dynamic schema, create/modify registration | CSV import on day 1 |
| `indico/modules/events/registration/models/forms.py` | form-level invariants | privacy, login, moderation fields | every column |
| `indico/modules/events/registration/models/registrations.py` | registration state model | uniqueness, publishability, token ids | wallet helpers on first read |

## Mid-level path

Continue with:

| File | Why it matters | Look for | Avoid |
| --- | --- | --- | --- |
| `indico/modules/events/registration/client/js/form_submission/RegistrationFormSubmission.jsx` | UI submit behavior | hidden field stripping, consent, captcha | Safari workaround rabbit hole |
| `indico/modules/events/registration/controllers/api/checkin.py` | external API surface | token scope + event permission layering | picture endpoint details at first pass |
| `indico/modules/events/management/controllers/base.py` | event management access contract | `PERMISSION` handling | unrelated person list mixins |
| `indico/modules/oauth/controllers.py` | authz and token lifecycle | trusted apps, consent, token reset | admin template rendering |
| `indico/modules/files/controllers.py` | generic upload contract | file context, signed download token | MIME details |
| `indico/modules/files/tasks.py` | cleanup loop shape | retries, rollback, debug behavior | storage backend specifics |
| `indico/modules/events/registration/tasks.py` | data retention | purge boundaries, file deletion, form closing | every helper on first read |
| `indico/testing/pytest_plugin.py` | test architecture | fixture loading, temp dir setup | pytest internals |
| `indico/modules/events/registration/controllers/api/checkin_test.py` | permission regression coverage | auth headers fixture, snapshots | YAML snapshot format details |
| `indico/modules/events/registration/util_test.py` | utility invariants | conditional fields, manager-only fields | long fixture setup noise |

## Senior path

Finish with:

| File | Why it matters | Look for | Senior noticing |
| --- | --- | --- | --- |
| `indico/web/flask/session.py` | session security/lifetime | hard expiry, refresh policy, cookie flags | pickle-backed session storage and upgrade cost |
| `indico/modules/categories/controllers/display.py` | query shaping and public rendering | eager loading choices, lazy data APIs | possible query fan-out and UX coupling |
| `indico/web/flask/app.py:372-461` | platform security defaults | bad host handling, NUL rejection, CSP injection | legacy concessions like `unsafe-eval` |
| `indico/migrations/versions/*.py` | schema evolution style | reversible migrations, retention/privacy changes | migration debt and naming consistency |

## Pause-and-predict questions

1. Before reading `util.py:1175-1199`, predict how hidden conditional fields are validated.
2. Before reading `checkin.py:32-39`, predict whether event permission alone is enough for API access.
3. Before reading `files/tasks.py:22-48`, predict how the cleanup task behaves in debug mode and storage failure cases.

## Verification Notes

- Files inspected directly during this pass are the ones listed above unless noted otherwise.
- Reading order is opinionated for learning value, not historical importance.
