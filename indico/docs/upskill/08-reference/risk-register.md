# Risk Register

| Risk | Evidence | File anchors | Impact | Likelihood | Suggested test | Suggested fix | Confidence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Hidden-field validation regressions | Configurable forms rely on two-pass parse | `registration/util.py:1175-1199` | High | Medium | conditional-field submit tests | preserve server-side visibility recompute | High |
| Parent-scope lookup removed in nested APIs | Check-in endpoints rely on scoped loads | `checkin.py:101-111` | High | Medium | cross-regform lookup test | keep `.with_parent(...)` pattern | High |
| Retention jobs under-tested | direct task tests not confirmed | `registration/tasks.py:44-120` | High | Medium | task tests for purge branches | add focused task coverage | Medium |
| File cleanup operational blind spot | failure marks metadata and skips retries | `files/tasks.py:27-45` | Medium | Medium | task tests + log assertions | add observability/retry review | Medium |
| Ambient request/session coupling | utilities read `session.user` | `registration/util.py:423`, `:477`; `notifications.py:26`, `:68` | Medium | High | no-request-context helper tests | pass actor explicitly | High |
| CSP legacy concession | `unsafe-eval` retained for legacy JS | `web/flask/app.py:439-452` | Medium | Medium | CSP smoke tests | gradual frontend modernization | Medium |
| OAuth trusted app misuse | trusted apps auto-authorize | `oauth/controllers.py:87-99` | High | Low | trusted-app auth tests | stricter admin controls / audits | Medium |
