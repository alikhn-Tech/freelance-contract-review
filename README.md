# Freelance Contract Review Checklist & Legal Gate

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Claude Code](https://img.shields.io/badge/Claude%20Code-skill-D97757) ![claude.ai](https://img.shields.io/badge/claude.ai-skill-D97757) ![Skills](https://img.shields.io/badge/skills-3-blue) ![Version](https://img.shields.io/badge/version-1.0.0-green)

**Freelance contract review for Claude: a legal risk checklist that blocks any contract from being sent until a lawyer signs off on the exact version.**

> Part of **[ai-agent-skills](https://github.com/alikhn-Tech/ai-agent-skills)**: 31 free skills for freelancers and small businesses, one install.

## Quick start

```bash
git clone https://github.com/alikhn-Tech/freelance-contract-review.git && mkdir -p ~/.claude/skills && cp -r freelance-contract-review/skills/* ~/.claude/skills/
```

Then open Claude Code and ask: "Run the contract gate on this draft: [paste contract]"

**Who it's for:** Freelancers who use AI to draft contracts and want a hard stop before anything reaches a client.

## What it does

- Runs a legal risk checklist: payment terms, IP, confidentiality, liability cap, termination, jurisdiction, renewals, disputes.
- Writes a risk report for your lawyer.
- Only passes a contract after the lawyer signs off on the exact version and you give a written GO.
- A supervisor and a bug detector make sure the gate really ran and nothing was edited after sign-off.
- It does not give legal advice; it makes sure a qualified person has looked.

## Skills in this repo

| Skill | What it does |
|---|---|
| `contract-gate-bug-detector` | Final bug check before any freelance contract is sent: lawyer sign-off, version match, the freelancer's GO and no bank or ID details in the document. |
| `contract-legal-review-gate` | Mandatory gate for every freelance contract: runs a legal risk scan, writes a report for a lawyer, and blocks sending until a lawyer signs off on the exact version and the freelancer gives a written GO. |
| `contract-legal-review-gate-supervisor` | Supervises contract-legal-review-gate: makes sure the gate really ran, the lawyer sign-off is real and dated on the exact version, and the freelancer's GO came after it. |

## Install

### Claude Code

```bash
git clone https://github.com/alikhn-Tech/freelance-contract-review.git
mkdir -p ~/.claude/skills
cp -r freelance-contract-review/skills/* ~/.claude/skills/
```

On Windows, copy each folder inside `skills/` into `%USERPROFILE%\.claude\skills\`. To use the skills in one project only, copy them into that project's `.claude/skills/` folder instead. Start a new Claude Code session and the skills load on their own.

### claude.ai

1. Download this repo (Code → Download ZIP) and unzip it.
2. Zip each folder inside `skills/` on its own (the folder that holds `SKILL.md`).
3. In claude.ai, open Settings, find the Skills section, and upload each zip.

### Set up

- Pairs well with upwork-proposal-writer.

## Example prompts

- "Run the contract gate on this draft: [paste contract]"
- "Has this contract passed the gate? The lawyer signed off on v3 yesterday."

## Safety by design

These skills draft and check. They never send, post, pay, apply or sign on their own: every output waits for your written approval.

## Contributing

Found a bug or have an idea? Open an issue, or read [CONTRIBUTING.md](CONTRIBUTING.md) and send a pull request. Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## Licence

MIT. See [LICENSE](LICENSE).

---

If this skill saves you time, a ⭐ star helps other freelancers find it.

Built by **Ali Khan** · [alikhn.com](https://alikhn.com) · AI automation, web development and growth marketing for small businesses.
