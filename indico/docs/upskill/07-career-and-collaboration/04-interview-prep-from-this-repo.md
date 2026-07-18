# Interview Prep From This Repo

## Language/runtime questions

- Why does Indico use a central request wrapper instead of per-controller commits?
- What is the difference between `flush()` and `commit()` in the registration flow?

## Framework questions

- How does Flask routing combine with Indico’s RH abstraction?
- Why would a dynamic-form system build schemas at runtime?

## Debugging questions

- A conditional field is hidden in the UI but still causes a validation error. How would you debug it?
- A manager gets 403 from the check-in API. What layers do you inspect?

## System design questions

- How would you safely add a new registration privacy rule?
- How would you evolve file cleanup to support retries or dead-lettering?

## Code review questions

- What is risky about replacing a parent-scoped lookup with a global ID lookup?
- What is risky about moving email sending earlier in the registration flow?

## Junior / mid / senior answer ladder

- Junior: names files and basic flow.
- Mid-level: adds invariants, tests, and failure modes.
- Senior: adds migration cost, blast radius, rollback, and operational concerns.
