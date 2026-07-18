# Security Checklist

## Repo-specific risk map

| Risk | Where to inspect | Notes |
| --- | --- | --- |
| Authorization gaps | `management/controllers/base.py:30-38`, `display.py:367-379` | always verify parent scope + permission |
| IDOR / cross-resource lookup | `checkin.py:104-111`, `display.py:113-118` | prefer parent-scoped queries |
| CSRF | `web/rh.py:220-233`, `web/flask/session.py:118-120` | default on for non-GET except token-based auth cases |
| XSS / HTML policy | `web/flask/app.py:424-461` | CSP exists, but legacy `unsafe-eval` remains |
| Oversized uploads | `web/flask/app.py:75-76`, `files/controllers.py:35-36` | app-wide and per-upload validation |
| Signed capability misuse | `files/controllers.py:103-106` | token max-age and UUID binding matter |
| Session/cookie settings | `web/flask/app.py:80-82`, `session.py:231-273` | SameSite, secure, httponly, expiry |
| Secret management | `web/flask/app.py:67-74` | `SECRET_KEY` required |
| OAuth consent/trust | `oauth/controllers.py:79-102` | trusted apps are a sharp edge |
| Retention/privacy deletion | `registration/tasks.py:44-107` | privacy work must be correct and observable |

## What a junior might miss

- A hidden UI field is still a security input.
- Nested routes must still load children through parents.
- Capability tokens are authorization mechanisms.

## Pre-merge security checklist

- [ ] Did I preserve or improve parent-scoped lookups?
- [ ] Did I keep server-side validation for any conditional UI behavior?
- [ ] Did I check whether this endpoint needs CSRF, OAuth scope, event permission, or all three?
- [ ] Did I avoid exposing new long-lived signed URLs?
- [ ] If files are involved, did I review size, type, claim, and cleanup behavior?
