# PLAN.md: Consent Management & Privacy Enforcement Platform

Living plan. Changes after the M0 backlog review are recorded in OpenProject with a reason.
Last updated: 2026-12-17.

---

## 1. Problem and goal

Individuals lack one place to understand, review and withdraw the permissions they give to apps. Organizations struggle to keep consistent consent records and enforce them. We build a platform where:

- individuals manage **purpose-specific** consent across participating apps;
- organizations register apps and purposes, publish versioned privacy notices, and **verify consent before processing** through a documented protocol and SDK/middleware;
- withdrawal is **reliable and fast**, and history is **auditable and tamper-evident**.

Limits (stated openly): not a legally certified Consent Manager; cannot control non-participating apps; does not establish legal compliance.

## 2. Personas (draft)

| Persona | Needs |
|---|---|
| **Individual (data principal)** | Understand what each app wants, grant or decline per purpose, withdraw easily, see and export history, use the platform in their language and with a keyboard or screen reader |
| **App Developer** | Register an app, get credentials, integrate with a few lines of SDK/middleware, read clear protocol docs, handle denial reasons |
| **Org Privacy Admin** | Define purposes and scopes, publish versioned notices in 2 languages, see consent records and audit events, manage roles |

## 3. Epics (draft)

1. Organization and application registration, credentials
2. Purposes and data scopes
3. Privacy notices: versions, translations, material-change handling
4. Individual consent: grant, decline, review, withdraw
5. Consent protocol (documented messages, states, errors)
6. Verification API and SDK/middleware (signed, scoped, time-limited)
7. Revocation (≤ 60 s including cached decisions)
8. Tamper-evident ledger and integrity verification
9. Access control, organization isolation, audit log, export
10. Accessibility, bilingual UI, plain language
11. Demo application and end-to-end lifecycle

Rule: every requirement maps to at least one epic. No story belongs to two epics.

## 4. Scope freeze

**Included:** organization/app registration with client credentials; purposes and scopes; versioned notices in 2 languages; grant/decline/review/withdraw; documented protocol; `/verify` with signed, scoped, time-limited token; SDK/middleware; revocation ≤ 60 s including cached decisions; hash-chained ledger; one demo app; keyboard and screen-reader accessible flows; audit log; RBAC; organization isolation; history export.

**Excluded / deferred:** SSO and federation; nested purposes; more than 2 languages; consent transfer; full protocol conformance suite; OAuth delegated auth; multi-language SDKs; push revocation to arbitrary clients; blockchain; multiple demo apps; full WCAG audit; legal compliance claims; DPO workflows.

## 5. Design claims

| # | Claim | How we prove it |
|---|---|---|
| 1 | Decision and enforcement are separate: `/verify` returns a signed, scoped, time-limited token; middleware caches only until `exp` | Decision matrix tests: consent for analytics cannot authorize marketing |
| 2 | Revocation is provable by construction: `REVOCATION_MAX_INTERVAL = 60s`, token TTL ≤ 30s, re-verify after TTL or on revocation event | Timing test asserts denial within 60 s after withdrawal, with a caching client |
| 3 | History is tamper-evident: `entry_hash = SHA256(prev_hash ‖ canonical_json(entry))`, append-only | Tamper test: alter a row, `/ledger/verify` fails at the broken sequence |

Integrity model to document: what the chain detects (modification, deletion, reordering) and what it does not (a full rewrite by someone with database and key access). Keep this honest in the requirements document.

## 6. Data model (draft, finalize as ERD)

`orgs`, `apps`, `purposes`, `data_scopes`, `notices`, `notice_translations`, `notice_purposes`, `notice_scopes`, `users`, `consent_records`, `consent_record_purposes`, `consent_record_scopes`, `verification_decisions`, `revocation_events`, `ledger_entries`, `audit_events`

Privacy by design: store pseudonymous user identifiers and the minimum needed. Do not add personal fields without a recorded reason.

## 7. API surface (draft)

| Method and path | Purpose |
|---|---|
| `POST /orgs` | Register organization |
| `POST /apps` | Register app, issue credentials |
| `POST /apps/{id}/purposes`, `/scopes`, `/notices` | Configure purposes, scopes, notice versions |
| `GET /consents/me` | Individual reviews their consents |
| `POST /consents/grant`, `POST /consents/decline` | Record a decision against a notice version |
| `POST /consents/{id}/withdraw` | Withdraw (idempotent) |
| `POST /verify` | Returns `{decision, reason, token, expires_at, decision_id}` |
| `GET /ledger/verify` | Recompute and check the hash chain |
| `POST /apps/{id}/webhooks` | Revocation notification to registered apps |
| `GET /health` | Liveness for CI/CD and monitoring |

Reason codes: `NO_CONSENT`, `WITHDRAWN`, `PURPOSE_MISMATCH`, `SCOPE_MISMATCH`, `EXPIRED`, `SUPERSEDED`.

## 8. Test matrix (draft)

1. Allow when consent is granted
2. Deny with no consent
3. Deny after withdrawal
4. Deny after expiry
5. Purpose mismatch
6. Scope mismatch
7. Material notice change requires re-consent
8. Tamper evidence on the ledger
9. Cross-organization isolation (403)
10. Auth failures (401)
11. Idempotent withdraw
12. Bilingual rendering
13. Accessibility (manual and documented: screen reader, browser, device, how steps are counted for grant vs withdraw)

Later phase adds: coverage report, regression suite, performance test on `/verify`, security check.

## 9. Roles (adjust after kickoff to real strengths)

| Role | Lead | Owns |
|---|---|---|
| Backend | Aiswarya CA | Consent registry, state machine, `/verify`, ledger, database, API |
| Frontend | Naveen Velan S N | Individual and org dashboards, hosted consent page, i18n, accessibility |
| DevOps | Sanapureddy Dharshini | CI/CD, cloud deployment, secrets, observability, webhook delivery, burndown tooling |
| Fullstack + Scrum Master | Sivasubramani K J | Protocol doc, SDK/middleware, demo app, OpenProject hygiene, AI log |
| Test | Siddareddy Rahul Kumar Reddy | Decision matrix, tamper and timing tests, isolation and contract tests |

Every member should be able to explain the whole backlog and walk through their own code.

## 10. Timeline

| Checkpoint | Date | Target state |
|---|---|---|
| Inception complete | Thu 24 Dec 2026 | Backlog, wireframes, repo, roles, AI plan complete |
| M0: Backlog review | Wed 6 Jan 2027 | Backlog presented from OpenProject; everyone can discuss any part |
| Stretch 1 end | Sat 9 Jan | Deployed skeleton, CI green, org/app/purpose CRUD |
| Stretch 2 end | Sat 30 Jan | Grant → allow → withdraw → deny working live (40% checkpoint) |
| M1: working build | 22–26 Feb | About 40% deployed build, requirements, UML, ERD, API spec, tests and CI, burndown, AI log |
| Phase 2 midpoint | about 13 Mar | Feature-complete, regression and performance evidence |
| M2: release | 23–30 Mar | Complete, tested, documented, deployed with monitoring |

Phase 1 active days: 1–6 (4–9 Jan), 7–10 (27–30 Jan), 11–23 (8–20 Feb). Burndown axis is 0–23 active days only; annotate the planned pauses.

M0 falls on active day 3, so effective coding starts about Thu 7 Jan, leaving about 20 coding days. Keep days 19–23 partly free for stakeholder change requests.

## 11. Inception schedule (17–24 Dec)

| Day | Output |
|---|---|
| Thu 17 Dec | Kickoff, roles, OpenProject hosting decision, repo, branch protection, README, AI files, PLAN |
| Fri 18 Dec | Problem statement, 3 personas, product goal, epics |
| Sat 19 Dec | About 40 user stories (role, goal, reason), assigned |
| Mon 21 Dec | Acceptance criteria per story, Definition of Done (includes unit testing) |
| Tue 22 Dec | Story map, Fibonacci estimates, priorities with reasons |
| Wed 23 Dec | Phase 1 and Phase 2 slices, dependencies, risks, 4 wireframes |
| Thu 24 Dec | Backlog freeze, presentation v1, each member's part |
| Sat 2 Jan | 30-min sync, readiness check |
| Mon 4 – Tue 5 Jan | Rehearsal and Q&A drill |

Also during inception (so 7 Jan is not spent on setup): decide the stack as decision records, create the cloud account, draft the database schema, add a CI skeleton.

## 12. Phase 1 slice (about 40%, first deployable whole)

Org/app/purpose CRUD → versioned notice (EN + second language) → hosted consent page (grant) → `/verify` with signed token → withdraw → denial within 60 s → ledger append and `/ledger/verify` → demo app → CI running tests → deployed on cloud.

Everything else (full dashboards, export polish, webhooks, SDK hardening, performance work) goes to Phase 2.

## 13. Risks and mitigations

| Risk | Mitigation |
|---|---|
| M0 overlaps Phase 1 active day 3 | No coding plans before M0; prepare infrastructure during inception |
| 17-day pause loses context | `RESTART.md` with branch, next 3 tasks, open issues; 30-min sync on 27 Jan |
| 8-day pause | Same discipline; no new scope before the pause |
| Only about 20 effective coding days | Freeze scope; defer optional items |
| Stakeholder change request after M0 | Keep slack in stretch 3; log the change in OpenProject with reason |
| AI-generated code not understood | Human-written PR explanations; walkthrough practice at stretch-end syncs |
| Burndown wrong across pauses | Plot active days only; annotate pauses |
| Key and secret handling errors | Use established libraries; secrets in env or secret store; no custom crypto |
| Accessibility left to the end | Include accessibility acceptance criteria in stories; test manually each phase |
| Project tracker or host goes down | Weekly export and backup of OpenProject data |

## 14. Demo script (2 minutes)

1. Org dashboard: create app, purposes, scope, notice v1 (EN + second language).
2. Hosted consent page: user grants "analytics / contact_info".
3. Demo app: "Generate wellness report" → `/verify` → allowed (show signed token and `exp`).
4. Individual dashboard: withdraw.
5. Demo app: same request → denied with `WITHDRAWN` within 60 s.
6. Admin: `/ledger/verify` valid; tamper a row; verify fails at the broken sequence.
7. Show CI green and the AI usage log.

## 15. Open decisions (record as decision records)

- [ ] Project name (working title for now)
- [ ] Tech stack (backend, database, frontend, CI tool, cloud host)
- [ ] Token format and signing approach (use an established library)
- [ ] Second notice language
- [ ] Demo app domain (the plan uses a "wellness report" example)
- [ ] OpenProject hosting
- [ ] Repo license