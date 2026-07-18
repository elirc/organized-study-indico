# Refactor And Design Katas

## Kata 1: Identify one ambient-context boundary leak in registration utilities
Self-grade:
- Weak: names `session.user`
- Solid: explains why it hurts testability
- Strong: proposes an incremental extraction path

## Kata 2: Design an outbox-style alternative for registration notifications
Anchors:
- `registration/util.py:464-469`
- `web/rh.py:315-317`
Self-grade:
- Strong answer includes migration risk and rollback strategy

## Kata 3: Split category display query helpers from rendering
Anchors:
- `categories/controllers/display.py:240-314`

## Kata 4: Improve type/contract safety around file download capabilities
Anchors:
- `files/controllers.py:100-109`

## Kata 5: Design a migration for session serializer hardening
Anchors:
- `web/flask/session.py:160-163`
Note: hypothesis exercise, not a claim that current behavior is wrong.

## Kata 6: Reduce N+1 risk in a new serialization endpoint
Use `checkin.py:82-89` as the “good pattern” reference.

## Kata 7: Write an RFC for reducing CSP legacy concessions
Anchors:
- `web/flask/app.py:439-452`

## Kata 8: Review a flawed PR that weakens parent-scoped lookups
Use `checkin.py:104-111` as the comparison anchor.
