# Annotation Drills

Use this template for every drill:

- Inputs
- Outputs
- Dependencies
- Invariants
- Side effects
- Failure modes
- One missing test you would add

## Drill 1: RH commit/rollback wrapper

- Excerpt: `indico/web/rh.py:306-327`
- Task: annotate exactly when emails flush and exactly when rollback happens.

## Drill 2: Dynamic registration schema

- Excerpt: `indico/modules/events/registration/util.py:352-397`
- Task: annotate which runtime flags change schema shape.

## Drill 3: Conditional-field parsing

- Excerpt: `indico/modules/events/registration/util.py:1175-1199`
- Task: annotate the two parsing passes and the invariant each preserves.

## Drill 4: Registration creation

- Excerpt: `indico/modules/events/registration/util.py:422-470`
- Task: annotate where hidden fields, manager-only fields, invitations, state sync, and notifications are handled.

## Drill 5: Registration submit controller

- Excerpt: `indico/modules/events/registration/controllers/display.py:403-443`
- Task: annotate GET vs POST responsibilities and why they are separated.

## Drill 6: Check-in PATCH endpoint

- Excerpt: `indico/modules/events/registration/controllers/api/checkin.py:116-123`
- Task: annotate the two independent mutations and their side effects.

## Drill 7: File upload mixin

- Excerpt: `indico/modules/files/controllers.py:33-49`
- Task: annotate what is generic and what each caller must provide.

## Drill 8: Unclaimed file cleanup

- Excerpt: `indico/modules/files/tasks.py:22-48`
- Task: annotate the retry/failure strategy and why commit is inside the loop.

## Drill 9: Session CSRF behavior

- Excerpt: `indico/web/flask/session.py:108-120`
- Task: explain why auth endpoints are CSRF-protected even before login.

## Drill 10: Category event-list loading

- Excerpt: `indico/modules/categories/controllers/display.py:282-314`
- Task: annotate pagination shape, query filters, and rendering output.

## Self-grading rubric

- Weak: names the file and paraphrases comments.
- Solid: identifies owner, input/output, and one invariant.
- Strong: identifies hidden coupling, trust boundary, side effects, and one concrete regression test.
