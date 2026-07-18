# Code Review Mindset

## Review layers

1. Does it work?
2. Is it correct under real constraints?
3. Will it stay correct?
4. Does it fit Indico’s patterns?
5. Is it kind to future maintainers?

## Repo-specific review checklist

- Does the change preserve RH transaction semantics?
- Does nested resource loading stay parent-scoped?
- Are configurable-form invariants still enforced server-side?
- Did the author update or add tests in the right layer?
- Does the change respect existing CI and generated-file rules?

## Good review comment examples

> The simplified lookup is nice, but it drops the parent scope that currently prevents cross-regform access. Can we keep the containment filter?

> I think this works for the happy path, but I’m worried about hidden conditional fields. Do we still preserve the invariant from `util.py:1175-1199`?

> Could we add a narrow regression test here? The behavior is subtle and already has good precedent in `checkin_test.py`.
