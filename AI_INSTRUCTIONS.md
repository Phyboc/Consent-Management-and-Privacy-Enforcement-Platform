# AI_INSTRUCTIONS.md

Rules for every AI coding tool or agent used on this repository (whichever product a member chooses), and for every team member who uses one.
Agents should read this file and `PLAN.md` before doing any work.

> **Principle:** AI assists implementation. Design decisions, protocol semantics and acceptance criteria are human-authored and human-verified.

---

## 1. Project context for the agent

- Project: Consent Management & Privacy Enforcement Platform.
- Purpose: purpose-specific consent, signed time-limited `/verify` decisions, revocation within 60 s, hash-chained tamper-evident ledger, bilingual accessible consent UI.
- It is **not** a legally certified Consent Manager. Never write code or docs claiming legal compliance.
- Source of truth for scope: `PLAN.md`. Source of truth for work items: the OpenProject backlog. If a request conflicts with either, stop and ask the human.

## 2. What the agent MAY do

- Draft code for a task that has an OpenProject work package and acceptance criteria.
- Write tests first, then implementation, when asked.
- Draft docstrings, boilerplate, config files, CI workflow files and refactors the human requested.
- Explain existing code and suggest edge cases to test.

## 3. What the agent MUST NOT do

- Make architecture, protocol, data-model or security-model decisions. It may propose options. A human decides and records the decision.
- Implement its own cryptographic primitives. Use established libraries only (hashing, signing, tokens).
- Add dependencies without the human naming them in the PR description.
- Push to `main`, force-push, rewrite history, or merge PRs.
- Touch files outside the task's scope, or silently change unrelated behaviour.
- Delete or weaken tests to make them pass.
- Invent APIs, library functions or CLI flags. If unsure, say so.
- Add telemetry, analytics or network calls that are not part of the task.
- Be used before the member has listed it in the tool register in `AI_USAGE.md`.

## 4. Data and secrets rules

- Never put secrets in prompts or files: API keys, signing keys, database passwords, tokens, `.env` contents.
- Never paste real personal data into prompts. Use synthetic users (`user_001@example.test`).
- Assume prompts may be retained or used by the tool provider. Share only the minimum code needed.
- The platform minimizes personal data by design. Do not add stored fields (names, phone numbers, etc.) that the data model in `PLAN.md` does not include.
- Signing keys and client secrets live in environment variables or the cloud secret store, never in the repo.

## 5. Working method for each task

1. Read the work package and its acceptance criteria. Restate them in one or two lines.
2. Propose a short plan (files to touch, tests to add) before editing.
3. Write or update tests first for behaviour changes.
4. Make the smallest change that satisfies the criteria.
5. Run the tests and linter. Report real output, not guesses.
6. List what changed and anything uncertain, so a human can verify.

## 6. Code standards

- Follow the conventions chosen in the decision records (language, formatter, linter) once they exist.
- Every public function, endpoint and module has a short docstring or comment explaining *why*, not only *what*.
- Error responses use the reason codes in `PLAN.md`: `NO_CONSENT`, `WITHDRAWN`, `PURPOSE_MISMATCH`, `SCOPE_MISMATCH`, `EXPIRED`, `SUPERSEDED`.
- Authorization is checked on every endpoint. Organization isolation is enforced server-side (403 for cross-org access, 401 when unauthenticated).
- All user-facing text goes through i18n resources (at least 2 languages). No hard-coded UI strings.
- UI work must be keyboard operable with proper labels and roles. Withdrawing consent takes no more steps than granting it.
- Ledger entries are append-only. No update or delete paths for ledger rows.

## 7. Human responsibilities

- The PR author writes the PR explanation **in their own words** and must be able to explain every line.
- Every PR gets a peer review from a different team member before merge.
- Every AI-assisted change is logged in `AI_USAGE.md`: what was generated, what the human changed, who verified it.
- Verification evidence (test output, ledger-verify output, revocation-timing output, screenshots) is attached to the PR and re-run in CI.
- If AI output is not understood, it is not merged.

## 8. Commit and PR conventions

- Commit format: `type(scope): summary (#OP-123)`.
- Optional trailer: `AI-assisted: yes` plus a pointer to the `AI_USAGE.md` entry.
- Small PRs, one work package each, linked to OpenProject.

## 9. Maintenance

Reviewed at the start of each phase and updated when the team learns something (for example, a repeated agent mistake).

### Changelog

- 2026-12-17: Initial version.
