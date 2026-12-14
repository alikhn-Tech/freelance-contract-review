---
name: contract-legal-review-gate
description: "Mandatory gate for every freelance contract: runs a legal risk scan, writes a report for a lawyer, and blocks sending until a lawyer signs off on the exact version and the freelancer gives a written GO."
---

# Contract Legal Review Gate
**This gate is mandatory. No contract is sent without passing it.**
This skill does not give legal advice. It makes sure a qualified lawyer has seen the exact document before it goes out.

## Gate process
1. Receive the contract (for example from proposal-and-contract-writer, after its bug detector is CLEAN).
2. Run the legal risk scan below.
3. Output a risk report for the lawyer.
4. Wait for the lawyer's written sign-off on the exact document version.
5. Only after sign-off: mark CONTRACT GATE: PASSED.

## Legal risk scan checklist
- [ ] Rate and payment terms unambiguous?
- [ ] IP ownership clause present (who owns the work)?
- [ ] Confidentiality / NDA clause if needed?
- [ ] Liability cap present?
- [ ] Termination and notice period clear?
- [ ] Jurisdiction and governing law stated?
- [ ] No automatic renewal without consent?
- [ ] Dispute resolution method stated?
- [ ] Signatures required from both parties?

## Hard rules
- No contract is sent, emailed or shared with the client before lawyer sign-off.
- The lawyer signs off on the EXACT version. Any edit after sign-off needs a new review.
- The freelancer's written GO is required after lawyer sign-off, before the final send.
- No bank details, ID numbers or API keys in the contract document.

## Output
```
CONTRACT GATE STATUS: [PENDING LAWYER REVIEW / PASSED / BLOCKED]
RISKS FLAGGED: [list]
LAWYER SIGN-OFF: [pending / confirmed: name + date]
FREELANCER APPROVAL: [pending / GO received: date]
```
