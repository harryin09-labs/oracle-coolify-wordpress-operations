# Acceptance and reporting rubric

## Primary milestones

Record separately: Oracle A1 host; Coolify; independent HTTPS landing/test service; clean WordPress+MariaDB; containment of compromised stack; restricted administrator; HTTPS public cutover; age-encrypted scheduled backup and restore drill; Windows separate encrypted offsite collector; OAuth project and Gmail provider; real password-reset email arrival. Mark a milestone `COMPLETE` only when the evidence supports its scope.

## Known ongoing items after a completed example

- A static Nginx `Hello from ...` page was online, not a full marketing site.
- Latest post-OAuth Windows backup transfer was not independently rechecked.
- Gmail OAuth access token worked; refresh-token renewal after expiry was not observed.
- Separate FluentSMTP test-email receipt was not independently confirmed although an actual password-reset message arrived.
- Seven historical plaintext archives remained preserved, pending approved cleanup.
- An old compromised stack and forensic evidence remained intentionally isolated; investigate vector and harden separately.
- OAuth approval/verification requirements are distinct from Gmail send success.

Never present housekeeping items as blocking completed deployment if user asks for primary project status, but also never label them fully verified or delete them silently.

## Final report template

| Area | State | Evidence | Next action |
|---|---|---|---|
| Service identity and mounts | PASS/FAIL/UNVERIFIED | UUID, inspect, volumes | ... |
| Public web and TLS | ... | URL, HTTP, TLS SAN/expiry | ... |
| Admin/access | ... | expected role/count, browser result | ... |
| Mail delivery | ... | API result AND inbox confirmation | ... |
| Backup and restore | ... | archive hash, marker, restore | ... |
| Offsite collection | ... | most recent verified file | ... |
| Compromise isolation | ... | container state, restart policy | ... |
| Unrelated services | ... | independent status checks | ... |

Conclude with one of `SUCCESS`, `PARTIALLY COMPLETE`, `BLOCKED`, `ROLLED BACK` and specify what was verified personally vs supplied by an agent. Never claim remote work was done when only a runbook was produced.