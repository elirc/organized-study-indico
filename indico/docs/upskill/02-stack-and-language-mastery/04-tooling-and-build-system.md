# Tooling And Build System

## Build/test/lint shape

| Need | Command | Evidence |
| --- | --- | --- |
| Install Python deps | `uv pip install --system -e '.[dev]'` | `.github/workflows/ci.yml:37-38` |
| Install JS deps | `npm ci` | `.github/workflows/ci.yml:25-31` |
| Run JS tests | `npm test` | `package.json:159`, `.github/workflows/ci.yml:183-186` |
| Build assets | `python bin/maintenance/build-assets.py indico --dev` | `.github/workflows/ci.yml:187-188` |
| Run Python tests | `pytest --color=yes` | `.github/workflows/ci.yml:136-139` |
| Run repo lint bundle | `make lint` | `Makefile:18-31` |

## Mental model

- CI is the source of truth for required checks.
- `Makefile` is a developer convenience wrapper, not the canonical definition.
- Python and JS tooling are both first-class; do not treat frontend checks as optional.

## Sharp edges worth teaching

- Generated-file validations exist: icons, moment locales, backref comments, headers (`ci.yml:50-88`).
- Stylelint runs differently on pushes vs PRs (`ci.yml:101-112`).
- JS ecosystem is intentionally conservative in some places; dependency caveats are documented in `DEVELOPMENT.md:55-84`.

## Drill

- Read `DEVELOPMENT.md:55-84` and write down three reasons this repo cannot blindly “upgrade everything.”
