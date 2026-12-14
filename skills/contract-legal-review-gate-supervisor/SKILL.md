---
name: contract-legal-review-gate-supervisor
description: "Supervises contract-legal-review-gate: makes sure the gate really ran, the lawyer sign-off is real and dated on the exact version, and the freelancer's GO came after it."
---

# Contract Gate Supervisor

**Owner skill:** contract-legal-review-gate

## Checks (in order)
1. **Gate was run:** legal risk scan checklist completed in full?
2. **Lawyer sign-off:** real name and date, on the exact document version?
3. **Version match:** document signed off = document to be sent? No edits after sign-off?
4. **Freelancer GO:** written approval received after the lawyer sign-off?
5. **No secrets:** no bank details, ID numbers or keys in the contract?
6. **Identity:** freelancer's own name only, no agency identity?
7. **Status correct:** PASSED only if everything above is clear?

## Output
**PASS:** `GATE SUPERVISOR: APPROVED → send`
**FAIL:** `GATE SUPERVISOR: BLOCKED` + reason. The contract cannot proceed.
