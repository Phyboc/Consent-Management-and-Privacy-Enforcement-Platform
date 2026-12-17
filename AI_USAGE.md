# AI_USAGE.md

Log of AI-assisted work on this project, kept alongside verification evidence.
Rules are in [`AI_INSTRUCTIONS.md`](./AI_INSTRUCTIONS.md).

> AI assisted implementation. Design decisions, protocol semantics and acceptance criteria are human-authored and human-verified.

## 1. AI usage plan

| Item | Decision |
|---|---|
| Tool(s) | User prefered |
| Allowed uses | Boilerplate, test drafting, refactors, explaining code, CI config drafts, docs proofreading. |
| Human-only work | Architecture, protocol design, data model, security decisions, acceptance criteria, PR explanations, UML and design justification. |
| Data policy | No secrets, no real personal data in prompts. Synthetic data only. |
| Verification policy | Every accepted AI output is tested, peer-reviewed and logged. Evidence is attached to the PR and re-run in CI. |
| Known tool limits | No scripted or CI mode. Prompt data may be retained or used by the provider, so share minimal context. |

## 2. How to log an entry

Add one row per meaningful AI interaction. A task that took several prompts is one row.

| Field | What to write |
|---|---|
| ID | `AI-001`, `AI-002`, ... |
| Date | `YYYY-MM-DD` |
| Member | Who used the agent |
| Work package | OpenProject ID, e.g. `OP-123` |
| Task | What you asked for, in one line |
| Tool / model | e.g. Agent plus the model shown at the time |
| Generated | What the agent produced (files, functions, tests) |
| Human changes | What you corrected, rejected or rewrote, and why |
| Verified by | Person who checked it (a different person for risky areas) |
| Evidence | Test run, command output, screenshot or PR link |
| Outcome | Accepted / Partly accepted / Rejected |

## 3. Usage log

| ID | Date | Member | WP | Task | Tool / model | Generated | Human changes | Verified by | Evidence | Outcome |
|---|---|---|---|---|---|---|---|---|---|---|
| AI-001 | 2026-12-17 | (name) | - | Example row: drafted repo README skeleton | (tool) | README.md draft | Rewrote scope section, filled team table | (name) | PR link | Accepted |

## 4. Verification evidence index

Link evidence files under `docs/evidence/`.

| Claim | Evidence | Where it runs |
|---|---|---|
| Decision matrix behaves as specified (allow, deny, withdrawn, expired, mismatch) | Test report | CI |
| Revoked consent is denied within 60 s | Revocation timing test output | CI |
| Ledger detects tampering | `/ledger/verify` output before and after tampering a row | CI and demo |
| Organization isolation holds | Cross-org 403 tests | CI |
| Auth failures return 401 | Auth tests | CI |
| Bilingual notices render | i18n test and screenshots | CI and manual |
| Accessibility (keyboard and screen reader) | Manual test record: screen reader, browser, device, steps | Manual, documented |

## 5. Rejected or problematic AI output

Record cases where the agent was wrong. It shows real verification and feeds improvements to `AI_INSTRUCTIONS.md`.

| Date | Member | What went wrong | How it was caught | Change made to process |
|---|---|---|---|---|
| | | | | |

## 6. Per-member summary (update at each milestone)

| Member | Main AI-assisted areas | Areas written without AI | Can explain independently? |
|---|---|---|---|
| | | | |

## 7. Phase reflections

- **Inception:** (what AI helped with, what it got wrong)
- **Phase 1:** (fill at M1)
- **Phase 2:** (fill at M2)