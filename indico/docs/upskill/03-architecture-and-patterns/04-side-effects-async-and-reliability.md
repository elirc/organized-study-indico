# Side Effects, Async, And Reliability

## Side-effect map

| Effect | Where triggered | Notes |
| --- | --- | --- |
| Registration emails | `registration/notifications.py:35-108` | queued during request, flushed on commit |
| Invitation emails | `registration/notifications.py:21-33` | explicit send path |
| File storage writes | `files/controllers.py:41-49` | storage context driven |
| Deferred file delete | `registration/util.py:518-523` | delayed cleanup after hidden-file removal |
| Unclaimed file cleanup | `files/tasks.py:22-48` | periodic worker task |
| Retention purge | `registration/tasks.py:44-120` | periodic worker task |

## Reliability concepts in context

- Idempotency: cleanup tasks should tolerate reruns; `delete_previous_registration_file` aborts if the file reference is still current (`registration/tasks.py:110-120`).
- Failure visibility: cleanup tasks log both success and failure (`files/tasks.py:33-47`, `registration/tasks.py:60-62`, `:92-105`).
- Blast radius: `delete_unclaimed_files` commits inside the loop (`files/tasks.py:31-48`), limiting fallout.

## Risky places

- Side effects triggered before request commit can confuse readers, even though actual flush happens later (`util.py:464-469`, `web/rh.py:315-317`).
- Delayed file deletion after registration modification creates a consistency window by design (`util.py:518-523`).

## Use these concepts when reading

- Ask whether a side effect is reversible.
- Ask whether the task can run twice.
- Ask whether failure leaves garbage, stale references, or user-visible wrong state.
