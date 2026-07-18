# Maintainer Communication

## Asking for help without outsourcing thinking

Good question shape:

1. what you tried
2. what you expected
3. what actually happened
4. your current hypothesis
5. the smallest anchor files already inspected

## Templates

### Ask a question

```md
I traced the flow through `path:line-line` and `path:line-line`.
I expected ...
Instead I saw ...
My current guess is ...
Am I missing an existing pattern in this area?
```

### Propose a feature

```md
Problem:
Current behavior:
Proposed change:
Why it fits existing patterns:
Risks:
Testing plan:
```

### Report a bug

```md
Reproduction:
Expected:
Actual:
Environment:
Files already inspected:
```

### Respond to requested changes

```md
I updated the patch to preserve the invariant you pointed out in `path:line-line`.
I also added coverage in `path:line-line`.
One open question remains: ...
```
