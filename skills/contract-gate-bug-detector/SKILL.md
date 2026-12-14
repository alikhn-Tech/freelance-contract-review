---
name: contract-gate-bug-detector
description: "Final bug check before any freelance contract is sent: lawyer sign-off, version match, the freelancer's GO and no bank or ID details in the document."
---

# Contract Gate Bug Detector

**Owner:** contract-legal-review-gate
**Supervisor:** contract-legal-review-gate-supervisor

## Bug tests

| # | Test | Pass | Bug if |
|---|---|---|---|
| 1 | Gate completed | All checklist items checked | Any item unchecked |
| 2 | Lawyer sign-off | Name and date present | Missing or undated |
| 3 | Version match | Signed-off version = send version | Any edit after sign-off |
| 4 | Freelancer GO | Written approval recorded | No GO on record |
| 5 | No bank details | None in document | Any account or sort code present |
| 6 | No ID numbers | None in document | Passport or national ID number present |
| 7 | Status | PASSED | PASSED without all of the above clear |

**If any bug is found:** `GATE BLOCKED: do not send`
**All clear:** `BUG DETECTOR: CLEAN ✓ — contract cleared for send`
