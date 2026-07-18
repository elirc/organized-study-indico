# Runtime And Tooling Map

## Runtime surfaces

| Surface | Code anchor | Notes |
| --- | --- | --- |
| Flask web app | `indico/web/flask/app.py:465-506` | bootstraps extensions, blueprints, plugins |
| Request handler framework | `indico/web/rh.py:41-339` | common controller lifecycle |
| Browser UI | `indico/web/client/js/`, `indico/modules/*/client/js/` | React + Redux + Final Form plus legacy JS |
| Celery workers | `indico/web/flask/app.py:483`, `indico/modules/*/tasks.py` | background cleanup and retention |
| CLI | `pyproject.toml:13-17` | `indico` entry point |
| Alembic migrations | `indico/migrations/env.py`, `DEVELOPMENT.md:9-27` | schema change workflow |

## Tooling map

| Concern | Tooling | Evidence |
| --- | --- | --- |
| Python packaging | Hatchling + uv | `pyproject.toml:19-47`, `DEVELOPMENT.md:42-54` |
| Python quality | `ruff`, `isort`, bespoke backref/header checks | `.github/workflows/ci.yml:40-88`, `Makefile:32-78` |
| JS quality | `eslint`, `biome`, `tsc`, `stylelint` | `.github/workflows/ci.yml:89-112`, `Makefile:55-92` |
| Python tests | `pytest` with a custom plugin and fixtures | `pytest.ini:1-28`, `indico/testing/pytest_plugin.py:1-47` |
| JS tests | `jest` + jsdom | `package.json:154-160`, `jest.config.js:1-74` |
| Bundling | `webpack` | `package.json:154-160`, `webpack.config.mjs` |
| CI | GitHub Actions | `.github/workflows/ci.yml:1-194` |

## Environment and secrets

- App config is loaded into `app.config['INDICO']` during startup (`indico/web/flask/app.py:474-477`).
- `SECRET_KEY` is mandatory and must be at least 16 chars (`app.py:67-74`).
- DB, Redis, SMTP, auth providers, CSP, upload size, and plugin lists all come from config wiring in `app.py:66-98`, `:282-308`.
- Session cookie policy defaults to `SameSite=Lax` (`app.py:80`), while secure/expiry handling lives in `indico/web/flask/session.py:172-273`.

## Local runtime boundaries a junior should remember

- Browser code can hide fields and shape payloads, but the server is still the trust boundary.
- RH classes can decide access, validation, and transaction behavior, but they rely on shared framework hooks.
- Celery tasks must not assume request context or interactive user state.
- Tests frequently replace normal config and runtime assumptions through fixtures; do not infer production behavior from tests without checking the fixture stack.

## Verification Notes

- No environment bootstrap was executed during this pass.
- Tooling claims are grounded in manifest and CI files, not local command success.
