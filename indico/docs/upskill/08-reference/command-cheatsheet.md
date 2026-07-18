# Command Cheatsheet

| Command | Status | Why |
| --- | --- | --- |
| `uv pip install --system -e '.[dev]'` | verified by CI | Python dev install |
| `npm ci` | verified by CI | JS deps |
| `pytest --color=yes` | verified by CI | full Python tests |
| `npm test` | verified by CI | JS tests |
| `python bin/maintenance/build-assets.py indico --dev` | verified by CI | asset build |
| `make lint` | verified by file | aggregate lint |
| `npx eslint --ext .js --ext .jsx --ext .ts --ext .tsx indico/` | verified by CI | JS lint |
| `npx tsc --noEmit` | verified by CI | TS check |
| `ruff check --output-format github .` | verified by CI | Python lint |
| `indico db revision -m "msg"` | verified by docs | create migration |
| `indico db upgrade` | verified by docs | apply migration |
| `indico db downgrade` | verified by docs | reverse migration |
| `python bin/maintenance/update_backrefs.py --ci` | verified by CI | model backref check |

Status legend:

- verified by CI: seen in `.github/workflows/ci.yml`
- verified by file: seen in repo tooling files but not executed here
- verified by docs: seen in `DEVELOPMENT.md`
