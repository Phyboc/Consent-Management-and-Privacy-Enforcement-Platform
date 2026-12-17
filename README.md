# Consent Management and Privacy Enforcement Platform

> **Status:** Inception phase. The repository currently contains planning and process documentation only; no application code has been committed.
> **New contributors:** read Sections 1–3 for context, then Section 6 for the development workflow.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Conceptual Foundations](#2-conceptual-foundations)
3. [System Architecture](#3-system-architecture)
4. [Scope](#4-scope)
5. [Repository Structure and Documentation](#5-repository-structure-and-documentation)
6. [Development Workflow](#6-development-workflow)
7. [Quality Assurance and Engineering Standards](#7-quality-assurance-and-engineering-standards)
8. [Use of AI Coding Agents](#8-use-of-ai-coding-agents)
9. [Technology Stack](#9-technology-stack)
10. [Installation and Execution](#10-installation-and-execution)
11. [Team and Responsibilities](#11-team-and-responsibilities)
12. [Timeline](#12-timeline)
13. [Glossary](#13-glossary)
14. [Frequently Asked Questions](#14-frequently-asked-questions)
15. [License](#15-license)

---

## 1. Project Overview

### 1.1 Motivation

Digital applications routinely collect and process personal data for purposes such as personalization, analytics, marketing and service delivery. Consent mechanisms are typically implemented independently by each application, which produces three recurring deficiencies:

- individuals lack a consolidated means of reviewing, modifying and withdrawing the permissions they have granted;
- organizations find it difficult to maintain consistent, auditable consent records;
- applications cannot readily demonstrate that processing was conducted in accordance with recorded consent.

### 1.2 Objective

This project develops a consent management and privacy enforcement platform that provides:

- an **individual privacy dashboard** for reviewing, granting, declining and withdrawing consent, and for exporting consent history;
- an **organization dashboard** for registering applications, defining processing purposes, publishing versioned privacy notices in two languages, and inspecting consent records;
- a **documented consent integration protocol**, a verification API and an SDK or middleware, through which a participating application verifies consent *prior to* any consent-dependent operation and receives a signed, scoped and time-limited decision;
- a **tamper-evident ledger** that allows unauthorized modification of consent history to be detected under a documented integrity model.

### 1.3 Positioning and Limitations

The work is informed by the role of Consent Managers recognized in India's Digital Personal Data Protection Act, 2023. It is an engineering artefact and not a legally certified Consent Manager. The platform cannot govern applications that do not integrate with it, and its use does not constitute or establish legal compliance. Project documentation, code comments and presentations shall not claim otherwise.

### 1.4 Design Claims

The design is organized around three claims, each paired with an explicit verification method, so that each may be evaluated against evidence.

| # | Claim | Statement | Verification |
|---|---|---|---|
| 1 | **Separation of decision and enforcement** | `POST /verify` returns a signed, scoped, time-limited token. Participating applications cache a decision only until its expiry. A decision issued for one purpose cannot authorize a different purpose. | Decision-matrix test suite |
| 2 | **Bounded revocation latency** | Withdrawn consent becomes unusable within a defined maximum interval (`REVOCATION_MAX_INTERVAL = 60 s`, token time-to-live ≤ 30 s), including when applications cache decisions. | Timing test with a caching client |
| 3 | **Tamper-evident history** | Each ledger entry commits to its predecessor: `entry_hash = SHA-256(prev_hash ‖ canonical_json(entry))`. Modification, deletion or reordering of entries invalidates the chain. | Tamper test: alter a stored entry and observe `/ledger/verify` failure |

## 2. Conceptual Foundations

The following terms are used consistently throughout the project documentation.

- **Purpose.** The reason for which personal data is processed (for example, analytics, marketing communication, service delivery). Consent is recorded per purpose and is never aggregated into a single blanket authorization.
- **Data scope.** The category of personal data involved (for example, contact information, usage data). Each purpose is associated with one or more data scopes.
- **Privacy notice.** The text describing the intended use of personal data. Notices are versioned and available in at least two languages. A *material change*, meaning a revision that expands the authorized processing scope, requires renewed consent.
- **Consent record.** A persisted decision (granted, declined or withdrawn) linked to a data principal, an application, specific purposes and scopes, and the exact notice version presented.
- **Verification decision and token.** The platform's response to the question of whether an application may perform a given operation at a given time. The token is digitally signed (to prevent forgery), scoped (to the requested purpose and data scope) and time-limited (which is what enables bounded revocation latency).
- **Ledger.** An append-only record of consent decisions and lifecycle events in which each entry includes a cryptographic hash of its predecessor.

### 2.1 Consent Lifecycle

1. An organization registers an application and defines its purposes, data scopes and a privacy notice (version 1, in two languages).
2. A data principal grants consent for a purpose (for example, *analytics* over *contact information*) via the hosted consent interface. The platform persists the consent record and appends a ledger entry.
3. The application calls `POST /verify`. The platform returns an *allow* decision with a signed token whose lifetime does not exceed 30 seconds.
4. The data principal withdraws consent through the privacy dashboard. The platform persists the withdrawal and appends a ledger entry.
5. The application issues a further verification request. The platform returns a *deny* decision with the reason `WITHDRAWN`, no later than 60 seconds after the withdrawal.
6. An administrator invokes `GET /ledger/verify`. The platform recomputes the hash chain and reports validity or, if the ledger has been altered, the first sequence number at which the chain breaks.

## 3. System Architecture

The following describes the intended architecture. Specific technologies are selected during inception (see [Section 9](#9-technology-stack)).

```
 ┌────────────────┐     ┌────────────────────┐     ┌────────────────────┐
 │  Individual    │     │  Organization      │     │  Participating     │
 │  privacy UI    │     │  dashboard         │     │  demo app (+ SDK)  │
 └───────┬────────┘     └─────────┬──────────┘     └─────────┬──────────┘
         │ grant / withdraw       │ apps, purposes, notices  │ POST /verify
         ▼                        ▼                          ▼
 ┌─────────────────────────────────────────────────────────────────────┐
 │                       Consent platform API                          │
 │  authentication + RBAC │ consent state machine │ verification +     │
 │  token signing │ notices + translations │ revocation │ webhooks │   │
 │  audit log                                                          │
 └───────────────────────────────┬─────────────────────────────────────┘
                                 ▼
                   ┌──────────────────────────┐
                   │ Database                 │
                   │ incl. append-only ledger │
                   └──────────────────────────┘
```

| Component | Responsibility |
|---|---|
| Consent service (backend) | Registry of organizations, applications, purposes, notices and consent records; consent state machine; verification endpoint; ledger; audit log |
| Hosted consent interface | Page to which an application directs a data principal to grant or decline consent |
| Individual dashboard | Review, grant, withdraw and export consent history |
| Organization dashboard | Manage applications, purposes and notices; inspect consent records |
| SDK / middleware | Library used by applications to request verification, cache decisions until expiry and respond to revocation |
| Demonstration application | Reference application that exercises the complete consent lifecycle through the SDK |

## 4. Scope

**Included.** Organization and application registration with credentials; purposes and data scopes; versioned notices in two languages; grant, decline, review and withdrawal of consent; a documented consent protocol; the verification API; an SDK or middleware; revocation within the defined interval; a hash-chained ledger; one demonstration application; keyboard-operable and screen-reader-compatible consent flows; an audit log; role-based access control with organization isolation; export of consent history.

**Explicitly excluded (design decisions).** Single sign-on and identity federation; nested purposes; more than two languages; transfer of consent between parties; OAuth delegated authorization; SDKs in multiple languages; push-based revocation to arbitrary clients; blockchain infrastructure; multiple demonstration applications; a comprehensive accessibility audit; legal certification; data protection officer workflows.

Any proposal to include an excluded item shall be raised with the team, assessed against schedule and risk, and recorded in OpenProject before implementation begins.

## 5. Repository Structure and Documentation

Documents currently in the repository:

| File | Content | Consult |
|---|---|---|
| [`README.md`](./README.md) | Project overview and contributor guide | On joining the project |
| [`PLAN.md`](./PLAN.md) | Scope, design claims, data model, API draft, test matrix, roles, timeline, risks | Before accepting any work item |
| [`AI_INSTRUCTIONS.md`](./AI_INSTRUCTIONS.md) | Rules governing AI coding agents and their users | Before using any AI tool |
| [`AI_USAGE.md`](./AI_USAGE.md) | Log of AI-assisted work with verification evidence | After each AI-assisted task |

Planned structure (created incrementally):

```
.
├── README.md
├── PLAN.md
├── AI_INSTRUCTIONS.md
├── AI_USAGE.md
├── RESTART.md              # handover notes prior to any planned pause
├── docs/
│   ├── requirements/       # software requirements specification
│   ├── design/             # UML diagrams, ERD, architecture, API specification
│   ├── protocol/           # consent integration protocol
│   ├── decisions/          # architecture decision records (one file per decision)
│   └── evidence/           # test outputs, screenshots, manual test records
├── src/                    # application code (layout determined by the chosen stack)
├── sdk/                    # SDK / middleware
├── demo-app/               # demonstration application
├── tests/
├── .github/workflows/      # continuous integration pipeline
└── .env.example            # variable names only; never real values
```

## 6. Development Workflow

Collaborative development depends on small, reviewable changes, explicit communication and independent review. The procedures below define how contributions are made.

### 6.1 Overview

1. Work originates as a **work package** (task or user story) in OpenProject.
2. The contributor creates a **branch** from `main` for that work package.
3. Changes are recorded as small, well-described **commits**.
4. The contributor opens a **pull request (PR)** proposing to merge the branch into `main`.
5. A different team member **reviews** the PR while **continuous integration (CI)** executes the automated tests.
6. Once review and CI succeed, the PR is **merged** and the work package is closed.

Direct pushes to `main` are disabled by branch protection so that `main` remains in a working state.

### 6.2 Initial Setup

```bash
# 1. Configure Git with the identity associated with your GitHub account
git config --global user.name  "Your Name"
git config --global user.email "you@example.com"

# 2. Clone the repository
git clone <repository-url>
cd <repository-directory>
```

Subsequently: accept the OpenProject invitation, join the team's communication channel and read `PLAN.md`.

### 6.3 Standard Procedure

```bash
# Begin from an up-to-date main branch
git checkout main
git pull

# Create a branch for the work package (naming rules in Section 6.4)
git checkout -b feature/OP-123-withdraw-consent

# ...implement the change and run the tests...

# Record the work in small, meaningful commits
git add <files>
git commit -m "feat(consent): add withdrawal endpoint (#OP-123)"

# Publish the branch and open a pull request on GitHub
git push -u origin feature/OP-123-withdraw-consent
```

If `main` has advanced during development, incorporate its changes:

```bash
git checkout main && git pull
git checkout feature/OP-123-withdraw-consent
git merge main        # resolve any reported conflicts, then commit
```

Merge conflicts that cannot be resolved with confidence should be raised with the team. Force-pushing and the deletion of others' work are prohibited.

### 6.4 Branch Naming

Format: `<type>/OP-<id>-<short-description>`, in lower case, with hyphens as separators.

| Type | Purpose | Example |
|---|---|---|
| `feature` | New functionality | `feature/OP-123-withdraw-consent` |
| `fix` | Defect correction | `fix/OP-140-token-expiry` |
| `test` | Test additions only | `test/OP-151-revocation-timing` |
| `docs` | Documentation | `docs/OP-160-protocol-spec` |
| `ci` | Pipeline and tooling | `ci/OP-170-add-lint-step` |

### 6.5 Commit Messages

Format: `type(scope): summary (#OP-123)`

- **type:** one of `feat`, `fix`, `test`, `docs`, `refactor`, `ci`, `chore`;
- **scope:** the affected area, for example `consent`, `verify`, `ledger`, `ui`, `sdk`;
- **summary:** a concise statement in the present tense, ideally under 70 characters.

Acceptable: `fix(verify): reject tokens past expiry (#OP-140)`.
Unacceptable: `changes`, `final`, `update`.

Each commit should represent a single logical change, which keeps the history interpretable and allows individual changes to be reverted.

### 6.6 Pull Requests

Every pull request shall include:

- a title following the commit message convention;
- a description **authored by the contributor**, stating what changed, the rationale, the verification performed, and any areas requiring particular scrutiny;
- a reference to the corresponding OpenProject work package;
- supporting evidence where relevant (test output, screenshots);
- a passing CI run;
- approval from at least one team member other than the author.

Checklist for inclusion in the description:

```
- [ ] Linked to an OpenProject work package
- [ ] Tests added or updated and passing locally
- [ ] No secrets, keys or real personal data committed
- [ ] User-facing text uses i18n resources (no hard-coded strings)
- [ ] Documentation updated where behaviour or API changed
- [ ] If AI-assisted: logged in AI_USAGE.md and fully understood by the author
```

Pull requests should be limited in size, preferably under approximately 300 changed lines and a single work package, to facilitate thorough review.

### 6.7 Conducting Reviews

- Read the description before the code, and confirm that the change satisfies the work package and its acceptance criteria.
- Execute the change or its tests where practicable.
- Direct comments at the code, not the author; prefer questions that expose assumptions (for example, "what is the behaviour when the token has already expired?").
- Approve only after the change is understood.
- Respond to review requests within approximately one working day.

### 6.8 Use of OpenProject

- Confirm that a work package exists and is assigned before beginning work; set its status to *In progress*.
- Update status as work advances (*In review*, *Done*) so that the burndown chart reflects actual progress.
- Record changes of scope, with rationale, in the relevant work package.
- Burndown and velocity are plotted against *active days* only; planned pauses are annotated rather than counted.
- A work package is closed only when the Definition of Done (Section 7.1) is satisfied.

### 6.9 Communication

- Use the team channel for brief queries and the work package for decisions affecting that item.
- Record significant decisions as short architecture decision records in `docs/decisions/`.
- Report impediments lasting more than half a working day promptly.
- Hold brief synchronization meetings at the end of each stretch and before planned pauses.

### 6.10 Handover Prior to Planned Pauses

Before each planned pause, every member updates `RESTART.md` with the current branch, the next three intended tasks, open issues and unresolved questions. This preserves context across extended breaks.

## 7. Quality Assurance and Engineering Standards

### 7.1 Definition of Done

A work package is complete only when all of the following hold:

- the acceptance criteria are met and demonstrated;
- unit tests cover the new behaviour, with integration tests where the change spans components;
- CI passes on the pull request and on `main`;
- the change has been reviewed and approved by a different team member;
- no secrets or real personal data are present in code or history;
- accessibility and internationalization requirements are met for any interface change;
- documentation and the API specification are updated where affected;
- the change is merged to `main` and, where applicable, deployed.

### 7.2 Security and Privacy Practices

- **Secrets management.** Keys, tokens, passwords and `.env` files must never be committed. If a secret is committed inadvertently, the team must be notified immediately and the secret rotated, as removal from the working tree does not remove it from version-control history.
- **Cryptography.** Established, maintained libraries shall be used for hashing, signing and token handling. Custom cryptographic primitives are not permitted.
- **Test data.** Test data shall be synthetic (for example, `user_001@example.test`).
- **Authorization.** Every endpoint enforces authorization. Cross-organization access returns HTTP 403; unauthenticated requests return HTTP 401.
- **Data minimization.** Only the personal data necessary for the platform's function is stored. New stored fields require a recorded justification.

### 7.3 Verification Reason Codes

Verification responses use the following reason codes: `NO_CONSENT`, `WITHDRAWN`, `PURPOSE_MISMATCH`, `SCOPE_MISMATCH`, `EXPIRED`, `SUPERSEDED`. Additional codes require a corresponding update to the protocol document.

### 7.4 Accessibility and Internationalization

- All interfaces shall be operable by keyboard and expose appropriate labels and roles to assistive technology.
- Withdrawing consent shall require no more steps than granting it; the method of counting steps is documented.
- All user-facing text is held in i18n resource files. Notices are provided in two languages and written in plain language appropriate to a general audience.
- Screen reader, browser and device used in manual accessibility testing are documented.

## 8. Use of AI Coding Agents

AI coding agents are permitted subject to the following principles:

- AI **assists with implementation**; design, protocol and security decisions are made and verified by humans.
- Secrets and real personal data shall never be included in prompts.
- Contributors must be able to explain every line they submit; code that is not understood is not merged.
- AI-assisted work is recorded in [`AI_USAGE.md`](./AI_USAGE.md), and verification evidence is attached to the relevant pull request.

The complete rules are set out in [`AI_INSTRUCTIONS.md`](./AI_INSTRUCTIONS.md).

## 9. Technology Stack

Technologies will be selected during inception and recorded as decision records in `docs/decisions/`. Selection criteria: deployability to a cloud environment, compatibility with CI, a moderate backend with a substantive frontend, and learnability within the project timeline.

| Layer | Selection | Decision record |
|---|---|---|
| Backend | To be determined | |
| Database | To be determined | |
| Frontend | To be determined | |
| Cryptography / token signing | To be determined (established library) | |
| CI/CD | To be determined | |
| Hosting | To be determined | |
| Project tracking | OpenProject | |
| Design and modelling | Figma or Frame0 (wireframes); StarUML (UML) | |

## 10. Installation and Execution

This section will be completed when the first deployable skeleton exists (target: Saturday 9 January 2027). It will specify:

1. prerequisites and supported versions;
2. configuration, including the creation of `.env` from `.env.example` and the meaning of each variable;
3. procedures for starting the database and the service;
4. procedures for running the test suite;
5. procedures for running the demonstration application;
6. the location of the deployed environment.

## 11. Team and Responsibilities

| Member | Role | GitHub |
|---|---|---|
| Aiswarya CA | Backend Engineer | |
| Naveen Velan S N | Front End Engineer | |
| Sanapureddy Dharshini | DevOps Engineer | |
| Sivasubramani K J | Fullstack Engineer + Scrum Master | |
| Siddareddy Rahul Kumar Reddy | Test Engineer | |

Areas of responsibility:

- **Backend:** consent registry, state machine, verification endpoint, ledger, database and API.
- **Front End:** dashboards, hosted consent interface, translations and accessibility.
- **DevOps:** CI/CD, cloud deployment, secrets management, monitoring and webhook delivery.
- **Fullstack + Scrum Master:** protocol document, SDK, demonstration application, OpenProject administration and AI usage log.
- **Test:** decision matrix, tamper and timing tests, isolation and contract tests.

Roles designate who leads an area, not who may modify it. Every member is expected to understand the system as a whole and to explain their own contributions. Cross-role pairing is encouraged to distribute knowledge.

## 12. Timeline

| Milestone | Date |
|---|---|
| Inception complete (backlog frozen) | Thursday 24 December 2026 |
| M0: backlog review | Wednesday 6 January 2027 |
| Phase 1: core build | 4 January – 20 February 2027 (23 active days; planned pauses 10–26 January and 31 January – 7 February) |
| M1: working build (approximately 40%), deployed | 22–26 February 2027 |
| Phase 2: completion and validation | 1 – 20 March 2027 |
| M2: complete release | 23–30 March 2027 |

The detailed schedule, risk register and inception plan are given in [`PLAN.md`](./PLAN.md).

## 13. Glossary

| Term | Definition |
|---|---|
| **API** | Application programming interface; a defined set of endpoints through which programs communicate |
| **Backlog** | The ordered list of work remaining |
| **Branch** | An independent line of development in version control |
| **CI/CD** | Continuous integration and continuous delivery; automated building, testing and deployment |
| **Commit** | A recorded set of changes in version control |
| **Consent** | A data principal's permission for a specified processing of their personal data |
| **Data principal** | The individual to whom personal data relates |
| **Definition of Done** | The criteria a work item must satisfy to be regarded as complete |
| **Epic** | A large body of functionality decomposed into user stories |
| **ERD** | Entity-relationship diagram describing the database structure |
| **Hash** | A fixed-length digest of data; any change to the data changes the digest |
| **i18n** | Internationalization; supporting multiple languages without code changes |
| **Ledger** | The append-only, hash-chained record of consent events |
| **Material change** | A notice revision that expands the authorized processing and therefore requires renewed consent |
| **Middleware** | Code that intercepts an operation to perform a check, here a consent check |
| **Pull request** | A proposal to merge a branch, subject to review |
| **RBAC** | Role-based access control |
| **SDK** | Software development kit; a library that simplifies integration |
| **Story point** | A relative unit of effort estimation |
| **Token (signed)** | A short-lived credential carrying a digital signature that prevents forgery |
| **User story** | A requirement expressed as "As a [role], I want [goal], so that [reason]" |
| **Work package** | The OpenProject term for a task or user story |

## 14. Frequently Asked Questions

**What should a contributor unfamiliar with Git do first?**
Follow Sections 6.2 and 6.3 for the first task and arrange pairing with an experienced team member for the first pull request.

**What if a branch becomes unusable?**
Branches are intended for experimentation. Seek assistance before running destructive commands such as `git reset --hard` or `git push --force`.

**Are direct changes to `main` ever permitted?**
No. Every change, including trivial corrections, is made through a branch and reviewed pull request.

**What should be done if a pull request awaits review?**
Notify a specific reviewer through the team channel and, in the interim, review another contributor's pull request.

**May an AI agent produce a complete feature?**
It may draft the implementation. The contributor remains responsible for understanding, testing, explaining and logging the result.

**What if a contributor believes the plan is flawed?**
Raise the concern with the team, record the proposed change and its rationale in OpenProject, and decide collectively.

**What if a secret is committed accidentally?**
Report it immediately. The secret must be rotated, since it persists in version-control history.

## 15. License

To be determined.