# System Map

## Repo shape

Indico is a single application repository with multiple runtime surfaces rather than a package monorepo. The main code lives under `indico/`, with feature modules grouped under `indico/modules/`, web framework glue under `indico/web/`, migrations under `indico/migrations/`, test infrastructure under `indico/testing/`, and frontend assets colocated inside feature modules and `indico/web/client/js/`.

Evidence:

- `indico/web/flask/app.py:465-506`
- `indico/web/flask/util.py:30-67`
- `pyproject.toml:1-47`
- `package.json:1-160`

## ASCII map

```text
repo/
├─ indico/
│  ├─ web/                    Flask app, RH pipeline, shared JS, templates
│  ├─ modules/
│  │  ├─ auth/                Login, identities
│  │  ├─ categories/          Public category pages and navigation
│  │  ├─ events/              Large feature family; registration is here
│  │  ├─ files/               Generic upload/download/cleanup
│  │  ├─ oauth/               OAuth server + personal tokens
│  │  ├─ rb/                  Room booking
│  │  └─ ...
│  ├─ migrations/             Alembic revisions
│  └─ testing/                pytest plugin + fixtures
├─ docs/                      Existing project docs
├─ .github/workflows/         CI
├─ webpack/                   Asset build config
└─ package.json / pyproject.toml
```

## Runtime ownership map

| Area | Primary location | Owns | Must not own |
| --- | --- | --- | --- |
| App bootstrap | `indico/web/flask/app.py:465-506` | framework wiring, extensions, blueprint registration | feature-specific business rules |
| Request lifecycle | `indico/web/rh.py:41-339` | CSRF, URL normalization, commit/rollback, common access hooks | feature-specific persistence details |
| Feature routes | `indico/modules/*/blueprint.py` | URL map and route exposure | core transaction policy |
| Controllers | `indico/modules/*/controllers/*.py` | request parsing, access checks, orchestration | schema definition for unrelated features |
| Domain/persistence | `indico/modules/*/models/*.py`, `util.py`, `operations.py` | invariants, query helpers, side-effect orchestration | HTML rendering |
| Async work | `indico/modules/*/tasks.py` | retention jobs, cleanup, delayed side effects | request-only assumptions |
| Browser UI | `indico/web/client/js/`, `indico/modules/*/client/js/` | rendering, state, submit shaping | trust boundaries |
| Tests | `*_test.py`, `indico/testing/pytest_plugin.py:1-47` | regression safety, fixture patterns | production code |

## Public interfaces

- Browser routes via `IndicoBlueprint.add_url_rule(...)`, e.g. registration in `indico/modules/events/registration/blueprint.py:19-308`
- OAuth endpoints in `indico/modules/oauth/blueprint.py:20-47`
- Check-in API endpoints in `indico/modules/events/registration/blueprint.py:270-290`
- CLI entry point `indico` via `pyproject.toml:13-17`
- Plugin extension points through signals and plugin engine initialization in `indico/web/flask/app.py:497-504`

## Private internals

- RH transaction semantics in `indico/web/rh.py:291-339`
- Dynamic registration schema building in `indico/modules/events/registration/util.py:352-397`
- Session storage details in `indico/web/flask/session.py:160-273`
- Retention purge logic in `indico/modules/events/registration/tasks.py:44-120`

## Strong patterns worth teaching

- Central request pipeline with commit/rollback enforcement
- Dynamic blueprint discovery instead of a giant route registry
- Feature-local Python + JS + templates grouped by domain
- Two-pass validation for conditional fields
- Authz by combining transport-level token scope with domain permission checks
- Cleanup/retention work moved to background tasks

## Verification Notes

- Files inspected: `pyproject.toml`, `package.json`, `indico/web/flask/app.py`, `indico/web/flask/util.py`, `indico/web/rh.py`, module directories under `indico/modules/`
- Commands run: `rg --files`, `Get-ChildItem indico/modules -Directory`, targeted `Get-Content` reads
- Uncertainty: this map is code-anchored, but it does not claim coverage of every legacy or plugin-provided path
