# Indico Upskill Curriculum

This curriculum turns the Indico repository into a training lab for engineers who want to grow from "I can run this" to "I can critique and lead changes in this system." It is for juniors onboarding to a real open source codebase, mid-level engineers who need a fast repo map, and seniors who want a grounded architecture review starting point.

Indico is a mature event-management platform built around a Flask server, SQLAlchemy models, module-scoped blueprints, Marshmallow/webargs validation, Redis-backed session/cache infrastructure, Celery tasks, and a mixed frontend made of React, Redux, Final Form, and legacy JS. The app bootstraps from `indico/web/flask/app.py:465-506`, discovers blueprints dynamically via `indico/web/flask/util.py:30-67`, runs all request handlers through a common RH pipeline in `indico/web/rh.py:41-339`, and organizes product code under feature modules in `indico/modules/`. The registration subsystem is especially rich for learning because it crosses UI, validation, authorization, persistence, notifications, exports, check-in APIs, and retention tasks; see `indico/modules/events/registration/blueprint.py:19-308`. The category display flow is a good read for public-page rendering and query shaping (`indico/modules/categories/controllers/display.py:240-314`). OAuth and personal tokens show how Indico handles API authorization boundaries (`indico/modules/oauth/controllers.py:38-345`). Generic file upload and deferred cleanup show a reusable side-effect pattern (`indico/modules/files/controllers.py:26-109`, `indico/modules/files/tasks.py:22-48`).

## How to use this

### One weekend
1. Read [00-fast-track.md](./00-fast-track.md).
2. Trace one public registration flow and one check-in API flow.
3. Run one narrow test or at least understand which test would protect your change.
4. Complete one annotation drill and one review kata.

### Two weeks
1. Finish `01-codebase-cartography/`.
2. Read the stack/runtime module and the architecture module in parallel.
3. Do three drills from `04-code-reading-gym/`.
4. Pick one good-first ticket and write a design note before touching code.

### Eight weeks
1. Work front-to-back through every module.
2. Complete at least:
   - 5 annotation drills
   - 3 debugging scenarios
   - 2 review katas
   - 1 good-first ticket
   - 1 mid-level ticket design
3. Keep a running log of invariants, boundary leaks, and missing tests you discover.

### Ongoing contribution practice
1. Re-read the flow docs before working in a subsystem.
2. Use the risk register and review checklist before opening PRs.
3. Promote yourself from "change implementer" to "risk reducer" by writing design notes, rollback plans, and sharper tests.

## Learning tracks

- `01-codebase-cartography/`: repo shape, files, domain nouns, runtimes, and key flows.
- `02-stack-and-language-mastery/`: Python, Flask, SQLAlchemy, Marshmallow, React, Redux, and build tooling as used here.
- `03-architecture-and-patterns/`: boundaries, validation, auth, async reliability, patterns, and critique.
- `04-code-reading-gym/`: active reading drills, traces, fake-code contrasts, and review practice.
- `05-quality-engineering/`: tests, debugging, performance, security, and observability.
- `06-contribution-practice/`: realistic tickets and build projects.
- `07-career-and-collaboration/`: code review, PRs, RFCs, and maintainer communication.
- `08-reference/`: commands, risks, rubrics, and verification notes.

## Recommended paths

### Brand-new junior
Start with [00-fast-track.md](./00-fast-track.md), then `01-codebase-cartography/`, then `05-quality-engineering/01-testing-strategy.md`, then the first four good-first tickets.

### Junior with basic Python/React familiarity
Read cartography, then `02-stack-and-language-mastery/`, then registration-focused sections of `03-architecture-and-patterns/`, then pick a ticket from `06-contribution-practice/01-good-first-tickets.md`.

### Mid-level engineer new to this repo
Read `01-codebase-cartography/05-key-flows.md`, `03-architecture-and-patterns/05-pattern-catalog.md`, `05-quality-engineering/03-systematic-debugging.md`, and `08-reference/risk-register.md` first.

### Senior engineer doing architecture review
Start with `03-architecture-and-patterns/06-architecture-critique.md`, then `01-codebase-cartography/01-system-map.md`, then `05-quality-engineering/05-security-checklist.md`, then `08-reference/risk-register.md`.

## Conventions

- File anchors: important claims cite exact files and line ranges, usually as `path:line-line`.
- Fake code: illustrative snippets are always labeled as not from this repo.
- Drills: every module asks you to inspect, predict, trace, or review rather than just read.
- Self-grading: strong answers are defined so you can tell whether you truly understand the code.
- Verification notes: key docs call out commands run, files inspected, and anything not fully verified.

## Senior mindset

Junior asks, "How do I make it work?" Mid-level asks, "Is this the right pattern for this codebase, and how do I test it?" Senior asks, "What does this commit us to, who pays the cost, what invariant becomes harder to keep, what is the rollback path, and how do we reduce blast radius before the change ships?"
