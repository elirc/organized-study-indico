# Domain Glossary

| Noun | Meaning in this repo | Where to inspect |
| --- | --- | --- |
| Category | Hierarchical container for events and subcategories | `indico/modules/categories/models/categories.py`, `indico/modules/categories/controllers/display.py:258-314` |
| Event | Core schedulable object that owns many features | `indico/modules/events/models/events.py`, `indico/modules/events/controllers/base.py` |
| Registration form / regform | Configurable form attached to an event | `indico/modules/events/registration/models/forms.py:42-308` |
| Registration | One person’s submission to a regform | `indico/modules/events/registration/models/registrations.py:99-265` |
| Registration data | Per-field stored answer rows | `indico/modules/events/registration/models/registrations.py:293-301` and related `RegistrationData` model further down that file |
| Invitation | Tokenized invitation to register, with skip-access and lock-email options | `indico/modules/events/registration/models/invitations.py`, usage in `controllers/display.py:314-385` |
| Participant list | Public or participant-visible list derived from registrations and consent rules | `controllers/display.py:161-301`, `models/registrations.py:345-382` |
| Check-in | Manager-facing API/workflow for attendance and payment updates | `controllers/api/checkin.py:32-198` |
| Personal token | User-managed API token | `indico/modules/oauth/controllers.py:244-345` |
| OAuth application | First-class client application in Indico’s OAuth server | `indico/modules/oauth/controllers.py:127-205` |
| RH | Request Handler abstraction wrapping controller lifecycle | `indico/web/rh.py:41-339` |
| Blueprint | Route grouping unit discovered dynamically | `indico/web/flask/util.py:30-67` |
| Claimed file | Uploaded file that has been attached to a persistent owner; opposite is eligible for cleanup | `indico/modules/files/controllers.py:82-90`, `indico/modules/files/tasks.py:24-48` |
| Purged | Data or registrations removed after retention windows | `registration/tasks.py:44-107`, `forms.py:291-307` |

## Confusing near-synonyms

- `require_login` vs `require_user`
  - `require_login` means the submitter must be logged in to submit now (`forms.py:118-129`, `display.py:377-379`).
  - `require_user` means the registration must be associated with a real Indico account, even if entered by email (`util.py:324-340`).
- `private` regform vs protected event
  - Regform privacy is token-gated via `form_token` (`display.py:88-99`).
  - Event protection is inherited from event access checks in `RHDisplayEventBase`; registration adds special restricted access handling (`display.py:71-80`).
- `checked_in` vs `is_paid`
  - Both show up in check-in APIs, but attendance and payment are separate state dimensions (`checkin.py:116-123`).

## Verification Notes

- Glossary terms were chosen from repeated code-level nouns in controllers, models, and routes.
- Some model definitions live deeper in files not fully reproduced in this pass; those are marked by primary usage sites when needed.
