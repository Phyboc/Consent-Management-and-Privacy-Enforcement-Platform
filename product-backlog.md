# Product Backlog and Release Plan

Baseline board for the backlog review. It mirrors the OpenProject board. Any later change is recorded in OpenProject with a reason. Task lists for every item are in `epics-stories-validations.csv`.

## 1. Problem statement and product goal

**Problem.** Digital applications collect and use personal data for purposes such as personalization, analytics, marketing and service delivery. Individuals have no single place to understand, review and withdraw the permissions they have given. Organizations struggle to keep consistent, auditable consent records and to enforce what people agreed to across their applications.

**Product goal.** A consent management and privacy enforcement platform that lets individuals understand, grant, decline, review, withdraw and export purpose-specific consent through accessible, bilingual interfaces, and lets multiple organizations register applications and purposes, publish versioned privacy notices, collect consent, and verify and enforce it through a documented protocol and SDK. Withdrawal takes effect within a defined interval even when applications cache decisions, history is auditable and tamper-evident, and records are protected through access control and data minimization.

**Positioning.** The project connects to **SDG 16, Peace, Justice and Strong Institutions (Target 16.10)** by helping people understand and control consent for the use of their personal data. The contribution is indirect and does not establish legal compliance. The platform is a compliance-aware engineering solution, not a legally certified Consent Manager, and it applies only to applications that integrate with it.

## 2. Personas

Three personas represent the people the platform serves. The panel acts as the Product Owner for demonstration stories.

### Meera: Individual (data principal)

- **Who she is.** A 27-year-old who uses several apps on her phone (delivery, fitness, banking). She is not technical, prefers to read in her own language, and does not want to read legal text. Some people like her use a keyboard or screen reader instead of a mouse and a screen.
- **What she wants.**
  1. To understand, in plain words, what each app does with her data (A-US04, B-US02).
  2. To agree only to the purposes she chooses, one by one (B-US02, B-US03).
  3. To see everything she has agreed to in one place (B-US04).
  4. To withdraw in no more steps than it took to agree, and to have it work quickly (B-US05, D-US01).
  5. To keep proof of what she decided and when (B-US06, B-US07).
  6. To use the platform in her language and with assistive technology (B-US09, B-US10, B-US11).
- **What frustrates her today.**
  1. Long notices full of legal language.
  2. Pre-ticked boxes and one big "accept all".
  3. Withdrawing is harder than agreeing, or impossible to find.
  4. No record of what she agreed to, and no way to tell whether an app stopped after she said no.
- **How the platform helps.** Short versioned notices, separate choices per purpose, one dashboard, one-step withdrawal enforced within 60 seconds, and a history she can export.

### Arjun: App Developer

- **Who he is.** A backend developer at a small company that builds consumer apps (for example a wellness app). He knows web APIs, JSON and authentication, but he is not a privacy specialist. His company wants consent handled correctly, and he does not want to build and maintain a consent system himself.
- **What he wants.**
  1. To register his app and get credentials quickly (A-US02).
  2. To understand the integration from one clear guide with worked examples (C-US01, C-US09).
  3. To ask "may I process this person's data for this purpose?" and get allow or deny with a reason (C-US03).
  4. To trust that the answer is genuine and cannot be reused for another purpose (C-US04, C-US05).
  5. To add the check with a few lines of code from a ready-made library (C-US06) that is safe by default: it reuses an answer only until it expires (C-US07) and refuses processing if the platform cannot be reached (C-US08).
  6. To send people to a ready-made consent page and get the result back (C-US11).
  7. To be told immediately when someone withdraws (D-US02), and to see why a request was denied (E-US06).
- **What frustrates him today.**
  1. Vague protocol documents and unclear error messages.
  2. Not knowing how long a consent decision may be reused, which makes caching risky.
  3. Extra delay added to every request.
  4. No clear rule for what to do when the consent service is down.
  5. Integrations that keep needing help from the platform team.
- **How the platform helps.** A documented protocol with fixed reason codes, short-lived signed decisions with explicit caching rules, an SDK that fails closed, webhooks for withdrawals, and a sample app he can copy from.

### Kavya: Org Privacy Admin

- **Who she is.** The privacy lead at the same company. She is accountable for how the organization handles consent and has to answer to auditors and to individuals who ask questions.
- **What she wants.**
  1. To register the organization and its applications (A-US01, A-US02).
  2. To define purposes and the data each covers (A-US03).
  3. To publish notices in two languages and update them without losing earlier versions (A-US04, A-US05, A-US06).
  4. To be warned when a change in a notice needs people to consent again (A-US07).
  5. To keep her organization's data separate from others, and give team members only the access they need (E-US01, E-US02).
  6. To look up consent records and see who changed what (E-US04, E-US03).
  7. To show that history has not been altered (D-US03, D-US04) and to know the limits of that proof (D-US06).
- **What frustrates her today.**
  1. Consent records scattered across applications and spreadsheets.
  2. Notice changes that are not tracked or linked to what people agreed to.
  3. No evidence that records were not edited.
  4. No way to tell whether applications actually respect consent.
- **How the platform helps.** One registry for purposes, versioned notices and consent records, material-change detection, a tamper-evident log she can check on demand, and role-based access.

## 3. Epics and presenters

The problem statement is divided into five epics. Each presenter introduces one epic and one board-level topic, and every member must be able to answer questions on any part of the board.

| Epic | What it covers | Why it matters | Presenter | Also presents |
|---|---|---|---|---|
| EP-A Organization, Application and Notice Management | Organizations, applications, credentials, purposes, scopes, notice versions, translations, material change | Foundation: organizations, applications, purposes and notices must exist before anyone can consent | Aiswarya CA | Problem statement, product goal and SDG link |
| EP-B Individual Consent Experience | Sign-in, grant, decline, review, withdraw, history, export, language, keyboard and screen reader use | Main user value: granting, reviewing, withdrawing and exporting consent, in an accessible, bilingual interface | Naveen Velan S N | Personas |
| EP-C Consent Protocol, Verification and SDK | Protocol, consent states, verification, signed decisions, SDK, caching, hosted consent request, validity period | Highest technical risk: the agreed protocol and signed, scoped, time-limited decisions that applications rely on | Sivasubramani K J | Estimation and prioritization method |
| EP-D Revocation and Tamper-Evident Ledger | Fast revocation, webhooks, hash-chained ledger, integrity check and its documented limits | Proves two central claims: withdrawal takes effect quickly, and history cannot be quietly changed | Siddareddy Rahul Kumar Reddy | Definition of Done and acceptance-criteria approach |
| EP-E Privacy, Access Control, Audit and Demonstration | Organization isolation, roles, audit, records, demonstration app, deployment, positioning and protection of records | Protects organizations from each other, supports administration and shows the whole lifecycle working | Sanapureddy Dharshini | Story map, release slices, dependencies and risks |

## 4. Coverage of the problem statement

Every requirement in the problem statement maps to items on the board. Letters and numbers refer to item IDs in section 12: US is a user story, V a validation and C a constraint.

| Requirement in the problem statement | Covered by |
|---|---|
| Organization and application registration, purposes, integration credentials | A-US01, A-US02, A-US03, A-US08, A-V01, A-V02, A-C03 |
| Purpose-specific consent: grant, decline, review, withdraw; one purpose never authorizes another | B-US02, B-US03, B-US04, B-US05, C-V02, B-C01 |
| Privacy notice management: versions, translations, consent tied to the version shown, renewed consent on material change | A-US04, A-US05, A-US06, A-US07, A-V03, A-C02, B-US08 |
| Consent integration protocol: requests, responses, verification, withdrawal, formats, state transitions, error handling | C-US01, C-US02, C-US03, C-US09, C-US11 |
| Verification and enforcement: authenticated API, SDK or middleware, signed, scoped, time-limited decisions | C-US03, C-US04, C-US05, C-US06, C-US07, C-US08, C-V01, C-V02, C-V03, C-C01, C-C02 |
| Revocation within a defined interval, including cached decisions; expired or invalid permissions never authorize | D-US01, D-US02, D-V01, D-V02, D-C01, D-C03, C-US10 |
| Tamper-evident ledger and documented integrity model | D-US03, D-US04, D-US05, D-US06, D-V03, D-V04, D-C02, D-C04 |
| Privacy and access control: protect records, credentials and identities; boundaries between organizations; minimize personal data | E-US01, E-US02, E-US03, E-V01, E-V02, E-C04, B-US01, B-C02, A-C03 |
| Understandable and accessible consent: two languages, plain language, withdrawal steps, keyboard and screen reader, documented testing | A-C01, B-US09, B-US10, B-US11, B-V01, B-C01 |
| Minimum product: organization dashboard for applications, purposes, notices and consent records | A-US02, A-US03, A-US04, E-US04, E-US05 |
| Minimum product: individual dashboard to review, grant, withdraw and export history | B-US04, B-US05, B-US06, B-US07 |
| Minimum product: reusable consent collection interface that applications request | C-US11, B-US02 |
| Minimum product: one or two independently developed demonstration applications showing the full lifecycle | E-US07, E-US08, E-C03, E-V03 |
| Positioning: SDG 16 alignment, not a certified Consent Manager, participating applications only | E-C02 |
| Project delivery: cloud deployment and CI/CD with tests | E-C01 |

Deliberately excluded from the project: single sign-on and identity federation, nested purposes, more than two languages, transfer of consent between parties, OAuth delegated authorization, SDKs in several languages, push revocation to arbitrary clients, blockchain, multiple demonstration applications, a full accessibility audit, legal certification and data protection officer workflows.

## 5. Definition of Done

- Acceptance criteria are met and demonstrated.
- Unit tests cover the new behaviour, with integration tests where the change spans components.
- The CI pipeline passes on the pull request and on main.
- A different team member has reviewed and approved the pull request.
- No secrets or real personal data are in the code or its history.
- Interface changes are keyboard friendly and take their text from language files, with no hard-coded strings.
- Documentation and the API specification are updated where they are affected.
- The change is merged to main and, where applicable, deployed to the cloud environment.
- AI-assisted work is logged and its verification evidence is attached to the pull request.

## 6. How we estimate and how we order the backlog

### Estimating: how big is this story compared with the others?

- We do **not** estimate hours. We estimate how big a story is **compared with other stories**, using story points.
- **Yardstick:** A-US01 (register an organization) is **3 points**: one form, one database table, one endpoint, validation and tests.
- **Scale:** 1 or 2 means smaller than the yardstick. 3 means about the same. 5 means clearly bigger, because it touches several layers (database, API and screen) or has security risk. 8 would mean the story is too large, so we split it. No story on this board is above 5.
- **Agreeing the numbers:** the team estimates together with planning poker. Everyone picks a number privately and reveals at the same time. If the numbers differ, the highest and lowest explain their reasoning and the team votes again.
- **Using the numbers:** after the first stretch of Sprint 1 we count how many points the team actually finished per day and adjust the plan.

### Ordering: what do we build first?

We rank every story from 1 (build first) to 44 by asking four questions in this order:

1. **Is it blocking?** Does other work need it before it can start? Those stories go first.
2. **Is it risky or central?** Does it prove one of our three main claims (signed decisions, fast revocation, tamper-evident history)? Risky work goes early so problems show up early.
3. **Is it hard to add later?** Things like organization isolation, language files and accessibility are expensive to retrofit, so they start early.
4. **Is it a convenient extra?** Exports, statistics and debugging views come last.

The **Why this rank** column gives the answer for each story. Priority labels mean:

- **Must:** the product does not work, or does not meet the problem statement, without it.
- **Should:** important, but the product still works without it for now.
- **Could:** nice to have, and the first to drop if time runs short.

## 7. Backlog summary and capacity check

| Sprint | User stories | Story points | Enabler points | Total points | Share |
|---|---|---|---|---|---|
| Sprint 1 (first deployable slice) | 19 | 75 | 13 | 88 | 45% |
| Sprint 2 (completion) | 25 | 88 | 18 | 106 | 55% |
| **Total** | 44 | 163 | 31 | 194 | 100% |

Enablers are technical work with no direct user value: the CI pipeline (5), cloud deployment (5) and database schema (3) in Sprint 1, and logging and monitoring (5), coverage and performance testing (5), installation and user documentation (5) and security hardening (3) in Sprint 2.

Sprint 1 holds 19 of 44 stories (43%) and 45% of the points, which is about 40% of the planned functionality. To keep Sprint 1 realistic, the second-language translation (A-US05), the language switch (B-US09) and the keyboard verification (B-US10) are in Sprint 2. Sprint 1 screens are still built keyboard friendly and with text in language files, so nothing has to be rewritten.

**Capacity check.** Sprint 1 has about 20 coding days, of which about 17 are planned and about 3 are kept as slack for stakeholder changes. With five members that is about 85 person-days. If one point is about half a person-day, Sprint 1 needs roughly 45 person-days, which is about half of each member's time. This is an assumption, not a measurement: the team will measure its real pace after the first stretch and re-plan.

## 8. Story map

The map follows the user journey from configuring an application to demonstrating the whole lifecycle. Items under each step are in rank order.

| Journey step | Sprint 1 | Sprint 2 |
|---|---|---|
| 1. Register and configure | A-US01 Register organization (3)<br>A-US02 Register application and receive credentials (5)<br>A-US03 Define data scopes and purposes (5) | A-US08 Manage application credentials (5) |
| 2. Publish the notice | A-US04 Publish privacy notice version 1 (5) | A-US05 Add a second-language translation (3)<br>A-US06 Publish an updated notice version (3)<br>A-US07 Detect material changes and require renewed consent (5) |
| 3. Request and give consent | B-US01 Sign in with a pseudonymous account (3)<br>B-US02 Choose purposes on the consent page (5)<br>C-US11 Send people to the consent page and receive the result (3)<br>B-US04 Review current consents (3) | B-US03 Decline consent (2)<br>B-US06 View history and confirmation references (5)<br>B-US07 Export consent history (3)<br>B-US08 Be told when a notice change needs my decision (3) |
| 4. Integrate and verify | C-US01 Read the protocol draft (3)<br>C-US02 Clear consent states (3)<br>C-US03 Ask whether processing is allowed (5)<br>C-US04 Receive signed, short-lived decisions (5) | C-US06 Protect an operation with the SDK (5)<br>C-US07 Reuse answers only until they expire (3)<br>C-US09 Read the finished protocol guide (3)<br>C-US05 Check a decision offline (3)<br>C-US10 Set how long consent stays valid (5)<br>C-US08 Refuse processing when the platform is unreachable (3)<br>E-US06 See my app's recent decisions (3) |
| 5. Withdraw and revoke | B-US05 Withdraw consent (3)<br>D-US01 Withdrawal takes effect quickly (5) | D-US02 Be told immediately about a withdrawal (5) |
| 6. Audit and administer | E-US01 Keep each organization's data separate (5)<br>D-US03 Record every decision in a log that cannot be quietly changed (5)<br>D-US04 Check that the history has not been altered (3) | E-US02 Give team members only the access they need (5)<br>D-US06 Read what the log does and does not protect against (2)<br>D-US05 See where tampering was detected (2)<br>E-US04 Look up consent records for my applications (3)<br>E-US03 See who changed what (3)<br>E-US05 Export records and the audit trail (3) |
| 7. Accessible, bilingual use | — | B-US09 Switch the interface language (3)<br>B-US10 Use consent flows with the keyboard only (3)<br>B-US11 Use consent flows with a screen reader (5) |
| 8. Demonstrate | E-US07 See a sample app that respects consent (3)<br>E-US08 Watch a scripted walkthrough of the whole lifecycle (3) | — |

## 9. Release slices

### Sprint 1: the first deployable whole

**Goal.** On the deployed system, an organization configures an application, an individual grants consent, the application verifies it, the individual withdraws, the application is denied within 60 seconds, and an administrator confirms the ledger is intact.

**Stories in rank order:** A-US01, A-US02, E-US01, A-US03, C-US01, C-US02, A-US04, D-US03, B-US01, B-US02, C-US11, C-US03, C-US04, B-US04, B-US05, D-US01, D-US04, E-US07, E-US08.

**Enablers:** CI pipeline, cloud deployment, database schema and migrations.

**Checkpoints.** End of the first stretch: a deployed skeleton with CI passing and registration working. End of the second stretch: configuration of purposes and notices working. Within the third stretch: the full lifecycle live, with the final days left for the demonstration script, hardening and slack.

### Sprint 2: completion and validation

**Goal.** Complete the product, harden it and validate it with coverage, regression and performance evidence.

**Stories in rank order:** A-US05, B-US09, A-US06, A-US07, B-US03, C-US06, C-US07, B-US10, E-US02, C-US09, B-US11, D-US06, D-US02, C-US05, D-US05, B-US06, B-US07, E-US04, E-US03, B-US08, C-US10, A-US08, C-US08, E-US06, E-US05.

**Enablers:** logging and monitoring, coverage and performance testing, installation and user documentation, security hardening.

The Sprint 2 backlog is fixed after the Sprint 1 review, apart from recorded change requests.

## 10. Dependencies

- Registration (A-US01, A-US02) comes before everything else, and organization isolation (E-US01) follows immediately so later work inherits it.
- Purposes (A-US03) come before notices (A-US04), which come before the consent page (B-US02).
- The protocol draft and consent states (C-US01, C-US02) must be agreed before the ledger (D-US03), the consent page (B-US02) and verification (C-US03) are built in parallel.
- The ledger (D-US03) must exist before grant (B-US02) and withdrawal (B-US05) can record events.
- Verification (C-US03) and signed decisions (C-US04) come before fast revocation (D-US01), the SDK (C-US06) and the demonstration app (E-US07).
- Versioning (A-US06) and verification (C-US03) come before material-change handling (A-US07).
- The CI pipeline and cloud deployment must exist before the end of the first stretch.
- Roles (E-US02) come before the audit log (E-US03) and exports (E-US05).

## 11. Risks

| # | Risk | Likelihood / impact | Mitigation |
|---|---|---|---|
| R1 | Only about 20 effective coding days in Sprint 1, split across three stretches | High / High | Prepare the repository, CI skeleton and schema beforehand; freeze scope; keep every story at 5 points or fewer |
| R2 | Token signing and key handling done incorrectly | Medium / High | Use an established library; keep keys outside the repository; test tampering and expiry |
| R3 | Revocation timing unreliable with caching clients | Medium / High | Token lifetime of 30 seconds or less; timing test in CI from the first version |
| R4 | Team members new to collaborative development create conflicting changes | Medium / Medium | Branch protection, small pull requests, peer review, workflow guide in the README |
| R5 | AI-generated code that its author cannot explain | Medium / High | Human-written pull request explanations; AI usage log; walkthrough practice |
| R6 | Loss of context across long pauses | High / Medium | RESTART.md before each pause and a short sync when work resumes |
| R7 | A stakeholder change request arrives between sprints | High / Medium | Keep slack in the last stretch and in Sprint 2; log each change in OpenProject with the reason |
| R8 | Accessibility left until late | Medium / Medium | Keyboard-friendly screens and language files from the first screen; dedicated stories and a documented test |
| R9 | Hosting for the tracker or application becomes unavailable | Medium / Medium | Backups of tracker data and documented redeploy steps |
| R10 | Sprint 1 estimates prove optimistic | Medium / High | Measure real pace after the first stretch; cut in this order: second-language work, protocol draft depth, demonstration script detail |

## 12. Backlog by epic

Columns: **Pts** is story points, **Dep** is the items it depends on. Validations and constraints have no points; they are checks that stories must satisfy.

### EP-A Organization, Application and Notice Management

| ID | Rank | Story | Acceptance criteria | Pts | Priority | Sprint | Dep | Why this rank |
|---|---|---|---|---|---|---|---|---|
| A-US01 | 1 | As an **Org Privacy Admin**, I want to register my organization on the platform, so that my applications can start using consent management. | • A valid organization name and admin email create the organization with a unique ID and an admin account<br>• A duplicate name or email is rejected with HTTP 409 | 3 | Must | Sprint 1 | — | Critical path: nothing else can be configured or tested without an organization |
| A-US02 | 2 | As an **Org Privacy Admin**, I want to register an application and receive its credentials, so that my application can securely ask the platform about consent. | • Client ID and secret are generated and the secret is shown only once<br>• The secret is stored only as a hash<br>• An API call without valid credentials returns 401 | 5 | Must | Sprint 1 | A-US01 | Critical path: every verification call needs application credentials |
| A-US03 | 4 | As an **Org Privacy Admin**, I want to define the kinds of data my application uses and the purposes, and link each purpose to the data it covers, so that individuals can agree to one purpose without agreeing to everything. | • A scope has a name and description and is unique within the application<br>• A purpose links to at least one scope<br>• A purpose cannot link to a scope of another application or organization | 5 | Must | Sprint 1 | A-US02 | Critical path: notices and consent are built on purposes |
| A-US04 | 7 | As an **Org Privacy Admin**, I want to publish a privacy notice that lists the purposes and data it covers, so that individuals can see exactly what they are agreeing to. | • A notice has a version number, text, linked purposes and linked scopes<br>• A published version cannot be edited | 5 | Must | Sprint 1 | A-US03 | Critical path: a consent record must point to the notice the person saw |
| A-US05 | 20 | As an **Org Privacy Admin**, I want to provide the notice in a second language, so that individuals can read it in the language they understand best. | • A translation is retrievable by language code<br>• A notice cannot be published unless both languages exist | 3 | Must | Sprint 2 | A-US04 | Required by the problem statement; interface text is kept in language files from the start so adding the language later needs no rework |
| A-US06 | 22 | As an **Org Privacy Admin**, I want to publish an updated version of a notice while keeping earlier versions, so that people can see what changed and what they originally agreed to. | • The revision receives the next version number<br>• Earlier versions remain accessible<br>• Existing consent records keep the version they were given under | 3 | Must | Sprint 2 | A-US04 | Versioning is a core requirement and must exist before material-change handling |
| A-US07 | 23 | As an **Org Privacy Admin**, I want to have the platform tell me when a notice change expands what data is used, so that people are asked again before the new use starts. | • A version that adds a purpose or scope marks affected consents SUPERSEDED for the added processing<br>• Verification returns deny SUPERSEDED until consent is renewed<br>• A wording-only change leaves consent valid | 5 | Must | Sprint 2 | A-US06, C-US03 | Required by the problem statement and risky if wrong, so built right after versioning |
| A-US08 | 41 | As an **Org Privacy Admin**, I want to rotate or revoke an application's credentials and deactivate the application, so that a leaked or retired application can no longer use the platform. | • After rotation the old secret returns 401 and the new secret is shown once<br>• A deactivated application receives 403 on verification<br>• Records of a deactivated application are kept | 5 | Should | Sprint 2 | A-US02 | Security hygiene; nothing else depends on it |

| ID | Type | Item | How it is verified | Sprint |
|---|---|---|---|---|
| A-V01 | Validation | Validate that duplicate organization names, admin emails and application names within an organization are rejected. | API returns 409 with a clear message; No partial record is created | Sprint 1 |
| A-V02 | Validation | Validate that a purpose with no scope, or with a scope from another application, cannot be saved. | API returns 422 when no scope is linked; API returns 403 or 422 for a scope from another application | Sprint 1 |
| A-V03 | Validation | Validate that a notice without both languages or without a linked purpose cannot be published, and that a published version cannot be modified. | Publishing is rejected with a clear error in each case; Editing a published version returns an error and changes nothing | Sprint 2 |
| A-C01 | Constraint | Constraint from the problem statement: every notice version is available in at least two languages and written in plain language. | Every published version has two translations; A team member who did not write the notice checks it against a plain-language checklist | Sprint 2 |
| A-C02 | Constraint | Constraint: each consent record is associated with the notice version presented, and expanded processing requires renewed consent. | A consent record stores the notice version ID; A material change triggers renewed consent (A-US07) | Sprint 1 |
| A-C03 | Constraint | Constraint: application integration credentials are protected and never shown again after creation. | The secret is shown once and stored only as a hash; No secret appears in logs or the repository | Sprint 1 |

### EP-B Individual Consent Experience

| ID | Rank | Story | Acceptance criteria | Pts | Priority | Sprint | Dep | Why this rank |
|---|---|---|---|---|---|---|---|---|
| B-US01 | 9 | As an **Individual**, I want to sign in with a pseudonymous account, so that I can manage my consent without handing over more personal details than necessary. | • Only a minimal login identifier is collected (no name, phone or address)<br>• Sessions expire after a documented idle period | 3 | Must | Sprint 1 | A-US01 | Critical path: consent must belong to someone, and privacy by design limits what we hold |
| B-US02 | 10 | As an **Individual**, I want to choose which purposes I agree to on a consent page, one by one, so that I only authorize the uses I am comfortable with. | • The notice is shown in my chosen language<br>• Each purpose is a separate option and none is pre-selected<br>• Granting analytics creates a record for analytics only<br>• The record stores the notice version I saw | 5 | Must | Sprint 1 | A-US04, B-US01, D-US03 | Core user value: first half of the main lifecycle |
| B-US04 | 14 | As an **Individual**, I want to see all my consents in one place and filter them, so that I always know what I have agreed to and with whom. | • The list shows app, purposes, status, date and notice version<br>• Filters by app, purpose and status can be combined<br>• The list shows the latest status after any change | 3 | Must | Sprint 1 | B-US02 | Needed in order to withdraw, and shows the platform's value |
| B-US05 | 15 | As an **Individual**, I want to withdraw consent as easily as I gave it, so that I can stop an app using my data whenever I change my mind. | • Status becomes WITHDRAWN and a ledger entry is appended<br>• Withdrawal takes no more steps than granting<br>• Withdrawing twice leaves the state unchanged and succeeds | 3 | Must | Sprint 1 | B-US02, D-US03 | Core user value: second half of the main lifecycle |
| B-US09 | 21 | As an **Individual**, I want to switch the interface to my language, so that I can read and use the platform in the language I understand. | • A language switch is on every page<br>• All text comes from language files, with no hard-coded strings<br>• The selection persists for the session | 3 | Must | Sprint 2 | B-US02 | Required by the problem statement; hard to retrofit, so text is kept in language files from the first screen |
| B-US03 | 24 | As an **Individual**, I want to decline a purpose and have my refusal recorded, so that an app cannot treat my silence or refusal as a yes. | • A DECLINED record with the notice version is stored<br>• Verification returns deny NO_CONSENT for that purpose | 2 | Must | Sprint 2 | B-US02 | Completes the grant and decline pair at low effort |
| B-US10 | 27 | As an **Individual**, I want to complete every consent action using only the keyboard, so that I can manage my consent even if I cannot use a mouse. | • Grant, review and withdraw can all be completed by keyboard<br>• Focus is visible and there are no keyboard traps<br>• A manual test record is saved | 3 | Must | Sprint 2 | B-US02, B-US04, B-US05 | Required by the problem statement; screens are built keyboard-friendly in Sprint 1 and verified here |
| B-US11 | 30 | As an **Individual**, I want to use the consent pages with a screen reader, so that I can review, grant and withdraw consent independently if I cannot see the screen. | • Controls expose labels and roles that are announced correctly<br>• Testing is documented with the screen reader, browser and device used | 5 | Must | Sprint 2 | B-US10 | Required by the problem statement; the testing record is a required deliverable |
| B-US06 | 35 | As an **Individual**, I want to see the history of my decisions and get a reference for each one, so that I can prove what I decided and when. | • History lists grant, decline and withdraw events in time order with notice version<br>• Each decision shows a reference matching its ledger sequence number<br>• History cannot be edited | 5 | Should | Sprint 2 | B-US05 | Supports the auditable-history requirement; depends on withdrawal |
| B-US07 | 36 | As an **Individual**, I want to download a copy of my consent history, so that I keep my own record even if I stop using the platform. | • A JSON or CSV file with all my records is downloaded<br>• The file contains no other individual's data | 3 | Should | Sprint 2 | B-US06 | MVP requirement; nothing depends on it |
| B-US08 | 39 | As an **Individual**, I want to be told when a notice I agreed to has changed in a way that needs my decision, so that I can decide again before the new use begins. | • The dashboard shows a prompt for each affected app<br>• I can grant or decline under the new version<br>• My earlier decision stays in my history | 3 | Should | Sprint 2 | A-US07 | Completes the material-change flow |

| ID | Type | Item | How it is verified | Sprint |
|---|---|---|---|---|
| B-V01 | Validation | Validate that withdrawing consent takes no more steps than granting it, using a documented way of counting steps. | The counting method is documented; Measured steps for withdraw are at most those for grant; The result is recorded | Sprint 2 |
| B-V02 | Validation | Validate that an export never contains another individual's records. | An automated test with two users shows the exports are disjoint | Sprint 2 |
| B-C01 | Constraint | Constraint: consent is requested separately for each purpose, with no bundled or pre-selected options. | No purpose is selected by default; Each purpose has its own description | Sprint 1 |
| B-C02 | Constraint | Constraint: the platform minimizes the personal information it stores. | Only a login identifier and a pseudonymous ID are stored for individuals; Each new stored field has a recorded justification | Sprint 1 |

### EP-C Consent Protocol, Verification and SDK

| ID | Rank | Story | Acceptance criteria | Pts | Priority | Sprint | Dep | Why this rank |
|---|---|---|---|---|---|---|---|---|
| C-US01 | 5 | As an **App Developer**, I want to read a clear description of the messages my app exchanges with the platform, so that I can build the integration correctly the first time. | • Request and response formats for grant, verify and withdraw are defined<br>• States and permitted transitions are listed<br>• The backend and frontend leads have reviewed it | 3 | Must | Sprint 1 | — | Fixes the contract early so backend, frontend and SDK work can proceed in parallel |
| C-US02 | 6 | As an **Individual**, I want to have each of my consents in exactly one clear state, such as granted or withdrawn, so that there is never doubt about whether an app may use my data. | • States are none, granted, declined, withdrawn, expired and superseded<br>• An illegal transition is rejected and changes nothing<br>• Unit tests cover every permitted and rejected transition | 3 | Must | Sprint 1 | C-US01 | Critical path: verification, the ledger and withdrawal all depend on the states |
| C-US11 | 11 | As an **App Developer**, I want to send a person to the platform's consent page for specific purposes and get the result back, so that my app can collect consent without building its own screens. | • The app redirects to the consent page with its application ID and the requested purposes<br>• After the decision the person returns to the app's registered address with the result<br>• Unregistered return addresses are rejected | 3 | Must | Sprint 1 | A-US02, B-US02 | Required by the problem statement (a reusable consent collection interface) and needed for the demonstration flow |
| C-US03 | 12 | As an **App Developer**, I want to ask the platform whether I may process a person's data for a purpose and get a clear answer with a reason, so that my app processes data only when allowed and can explain a refusal. | • POST /verify returns allow or deny with a reason code from the fixed list<br>• Invalid or missing credentials return 401<br>• A purpose or scope mismatch returns deny with the matching code<br>• All errors share one format with code, message and request ID | 5 | Must | Sprint 1 | A-US02, B-US02, C-US02 | Central claim 1 and the largest technical risk, so it is built early |
| C-US04 | 13 | As an **App Developer**, I want to receive each answer as a signed, short-lived proof limited to one purpose, so that nobody can forge it or reuse it for something the person did not agree to. | • The token contains decision ID, purpose, scope and an expiry of at most 30 seconds<br>• A modified token fails signature verification<br>• A token for purpose A is rejected for purpose B<br>• The signing key is never stored in the repository | 5 | Must | Sprint 1 | C-US03 | Central claim 1: security risk should surface early |
| C-US06 | 25 | As an **App Developer**, I want to protect an operation with a few lines from a ready-made library, so that I do not have to build consent checking myself. | • Guarding an operation needs at most 10 lines in the documented example<br>• A denied operation does not run and the reason is returned<br>• The SDK has unit tests | 5 | Must | Sprint 2 | C-US04 | Core value for developers; needs verification and tokens first |
| C-US07 | 26 | As an **App Developer**, I want to have the library reuse an answer only until it expires, so that my app stays fast without ignoring a withdrawal. | • A request within the token lifetime makes no API call<br>• After expiry the SDK calls the API again<br>• A test with a controlled clock shows the cache never outlives the token | 3 | Must | Sprint 2 | C-US06 | Central claim 2: caching must never defeat revocation |
| C-US09 | 29 | As an **App Developer**, I want to read the finished protocol guide with worked examples, so that I can integrate without asking the platform team. | • Includes sequence diagrams, sample requests and responses, error handling and versioning<br>• A member outside the backend integrates the demo app using only the guide | 3 | Must | Sprint 2 | C-US01 | Required deliverable, written once the design has settled |
| C-US05 | 33 | As an **App Developer**, I want to check a proof myself using a published key, so that I can trust a decision without an extra call to the platform. | • A public-key endpoint exists<br>• A sample verifies a valid token and rejects an expired or modified one | 3 | Should | Sprint 2 | C-US04 | Useful, but not on the critical path |
| C-US10 | 40 | As an **Org Privacy Admin**, I want to set how long each consent stays valid, so that old consent expires on its own and is not relied on forever. | • Consent older than the validity period returns deny EXPIRED<br>• The period is set in days and its default is documented | 5 | Should | Sprint 2 | A-US03, C-US03 | Useful policy control that extends verification |
| C-US08 | 42 | As an **App Developer**, I want to have the library refuse processing when the platform cannot be reached, so that an outage never causes data use without consent. | • When the platform is unreachable, the SDK denies after a configurable timeout<br>• Retries are bounded | 3 | Should | Sprint 2 | C-US06 | Safety behaviour with lower risk than the core flow |

| ID | Type | Item | How it is verified | Sprint |
|---|---|---|---|---|
| C-V01 | Validation | Validate that any change to a token makes signature verification fail. | Changing any part of the payload or signature leads to rejection | Sprint 1 |
| C-V02 | Validation | Validate that a token issued for one purpose cannot authorize a different purpose. | Presenting a purpose-A token for purpose B results in deny | Sprint 1 |
| C-V03 | Validation | Validate that responses use only NO_CONSENT, WITHDRAWN, PURPOSE_MISMATCH, SCOPE_MISMATCH, EXPIRED and SUPERSEDED. | A schema test fails if any other code appears | Sprint 1 |
| C-C01 | Constraint | Constraint from the problem statement: verification decisions must be signed, scoped and time-limited. | Verified by C-V01, C-V02 and the token expiry tests | Sprint 1 |
| C-C02 | Constraint | Constraint: use established authentication protocols and cryptographic libraries; custom cryptographic primitives and blockchain are not part of the project. | No hand-written cryptographic primitives exist in the repository; Library choices are recorded in decision records | Sprint 1 |

### EP-D Revocation and Tamper-Evident Ledger

| ID | Rank | Story | Acceptance criteria | Pts | Priority | Sprint | Dep | Why this rank |
|---|---|---|---|---|---|---|---|---|
| D-US03 | 8 | As an **Org Privacy Admin**, I want to have every consent decision recorded in a log that cannot be quietly changed, so that I can trust and prove what each person agreed to. | • Each entry hash is SHA-256 of the previous hash and the canonical JSON of the entry<br>• Sequence numbers are contiguous<br>• There is no update or delete path for ledger rows | 5 | Must | Sprint 1 | C-US02 | Central claim 3; grant and withdraw both write to it, so it is built first |
| D-US01 | 16 | As an **Individual**, I want to have a withdrawal take effect quickly everywhere, so that an app cannot keep using my data after I say stop. | • After withdrawal, verification returns deny WITHDRAWN<br>• With a caching SDK client, processing stops within 60 seconds<br>• An automated timing test asserts this in CI | 5 | Must | Sprint 1 | B-US05, C-US04 | Central claim 2: the delay is bounded and needs a timing test from the first version |
| D-US04 | 17 | As an **Org Privacy Admin**, I want to check on demand that the consent history has not been altered, so that I can show auditors our records are trustworthy. | • GET /ledger/verify returns valid for an untouched ledger<br>• After a stored entry is modified, the result is invalid | 3 | Must | Sprint 1 | D-US03 | Central claim 3: the check proves the design works |
| D-US06 | 31 | As an **Org Privacy Admin**, I want to read what the log does and does not protect against, so that I do not overstate what the platform guarantees. | • States what is detected (modification, deletion, reordering) and what is not (a full rewrite by someone with database and key access)<br>• Reviewed by the backend and test leads | 2 | Must | Sprint 2 | D-US04 | Required honesty about limits; documents the finished design |
| D-US02 | 32 | As an **App Developer**, I want to be told right away when someone withdraws consent, so that my app can stop processing immediately. | • A registered endpoint receives a signed event within 5 seconds of withdrawal<br>• Failed deliveries are retried with backoff and shown in a delivery log | 5 | Should | Sprint 2 | D-US01 | Improves on waiting for expiry; not needed for the first slice |
| D-US05 | 34 | As an **Org Privacy Admin**, I want to see exactly where an altered record was detected, so that I can investigate a tampering incident. | • The result includes the first invalid sequence number with the expected and actual hash | 2 | Should | Sprint 2 | D-US04 | Improves a working check at low effort |

| ID | Type | Item | How it is verified | Sprint |
|---|---|---|---|---|
| D-V01 | Validation | Validate that denial occurs within 60 seconds after withdrawal for a client that caches decisions. | The timing test passes in CI on every build | Sprint 1 |
| D-V02 | Validation | Validate that no token has an expiry later than 30 seconds after it was issued. | A test inspects issued tokens and fails if expiry exceeds 30 seconds | Sprint 1 |
| D-V03 | Validation | Validate that modifying, deleting or reordering ledger rows makes verification fail. | Each of the three changes is detected in an automated test | Sprint 1 |
| D-V04 | Validation | Validate the entry hash against a known test vector and validate contiguous sequence numbers. | The unit test passes against the vector; A sequence gap fails verification | Sprint 1 |
| D-C01 | Constraint | Constraint from the problem statement: withdrawn consent becomes unusable within a defined maximum interval, including when applications cache decisions. The interval is REVOCATION_MAX_INTERVAL = 60 seconds. | The interval is a named constant used by tests and documentation | Sprint 1 |
| D-C02 | Constraint | Constraint: the ledger is append-only and cryptographically linked. | No code path or database permission allows update or delete | Sprint 1 |
| D-C03 | Constraint | Constraint: expired, withdrawn or superseded consent must not authorize further processing. | The decision matrix covers expired, withdrawn and superseded cases | Sprint 1 |
| D-C04 | Constraint | Constraint: mechanisms to detect unauthorized modification work under a documented integrity model. | The document exists and is linked from the README | Sprint 2 |

### EP-E Privacy, Access Control, Audit and Demonstration

| ID | Rank | Story | Acceptance criteria | Pts | Priority | Sprint | Dep | Why this rank |
|---|---|---|---|---|---|---|---|---|
| E-US01 | 3 | As an **Org Privacy Admin**, I want to have my organization's data kept separate from every other organization, so that no one else can read or change my consent records. | • Cross-organization access to any resource returns 403<br>• Unauthenticated access returns 401<br>• Automated tests cover each resource type | 5 | Must | Sprint 1 | A-US01 | Hard to retrofit and every later feature inherits it, so it comes right after registration |
| E-US07 | 18 | As an **App Developer**, I want to see a sample app that only performs an action when consent is given, so that I can see the whole idea working in a real flow. | • The operation (for example generating a wellness report) runs only after an allow decision<br>• After withdrawal the same request is denied and the reason is shown | 3 | Must | Sprint 1 | C-US03, C-US11 | Proves the main lifecycle end to end |
| E-US08 | 19 | As a **Product Owner (reviewer)**, I want to watch a short scripted walkthrough of the whole lifecycle, so that I can judge the product against the problem statement. | • The script runs in about 2 minutes: configure, grant, verify allow, withdraw, verify deny, check the ledger<br>• It has been rehearsed at least twice on the deployed environment | 3 | Must | Sprint 1 | E-US07, D-US04, D-US01 | Delivers the demonstration; depends on everything else |
| E-US02 | 28 | As an **Org Privacy Admin**, I want to give team members only the access they need, so that a mistake or misuse by one person cannot affect everything. | • Roles Admin, Editor and Viewer exist and Viewer cannot modify anything<br>• A role change takes effect on the next request | 5 | Must | Sprint 2 | E-US01 | Required by the access-control requirement; builds on isolation |
| E-US04 | 37 | As an **Org Privacy Admin**, I want to look up consent records for my applications, so that I can answer a person's or an auditor's question. | • Records are listed by app, purpose and status with pagination<br>• Only pseudonymous identifiers are shown | 3 | Should | Sprint 2 | E-US01, B-US02 | MVP requirement for the organization dashboard |
| E-US03 | 38 | As an **Org Privacy Admin**, I want to see who changed what in the administration area, so that actions are accountable. | • Create, update, delete and role changes record actor, action, target and time<br>• The log is read-only and filterable by date | 3 | Should | Sprint 2 | E-US02 | Supports accountability and needs roles first |
| E-US06 | 43 | As an **App Developer**, I want to see my app's recent decisions and the reasons for them, so that I can find out why a request was denied. | • The latest 100 decisions with reason codes are listed<br>• Only my own application's decisions are visible | 3 | Could | Sprint 2 | C-US03 | Convenience for debugging an integration |
| E-US05 | 44 | As an **Org Privacy Admin**, I want to export consent records and the audit trail, so that I can share evidence with auditors. | • The export respects organization isolation<br>• It includes timestamp, event type and notice version | 3 | Could | Sprint 2 | E-US03, E-US04 | Convenience feature that depends on records and the audit log |

| ID | Type | Item | How it is verified | Sprint |
|---|---|---|---|---|
| E-V01 | Validation | Validate that every resource type rejects access from another organization. | Each resource type returns 403 when requested by another organization | Sprint 1 |
| E-V02 | Validation | Validate that unauthenticated and invalid-credential requests return 401. | Each protected endpoint returns 401 without valid credentials | Sprint 1 |
| E-V03 | Validation | Validate the complete lifecycle automatically: grant, allow, withdraw, deny within the interval, ledger verification. | The test passes on the deployed environment and in CI | Sprint 1 |
| E-C01 | Constraint | Constraint: the product is deployed to the cloud and uses a CI/CD pipeline that runs unit and integration tests on every pull request. | Merging to main deploys automatically; A failing test blocks merging; A health endpoint returns 200 | Sprint 1 |
| E-C02 | Constraint | Constraint: the project connects to SDG 16 (Peace, Justice and Strong Institutions), Target 16.10, through helping people understand and control consent for use of their personal data. The contribution is indirect. The platform is a compliance-aware engineering solution, not a legally certified Consent Manager, and it applies only to participating applications. | The statement appears in the README, the board and the presentation; No text claims certification or legal compliance | Sprint 1 |
| E-C03 | Constraint | Constraint from the problem statement: one or two demonstration applications, developed independently of the platform, show the platform in use. | The demo app lives in its own folder with its own dependencies; It uses only the public API and SDK and never touches the platform database; It can be started and deployed without the platform source | Sprint 1 |
| E-C04 | Constraint | Constraint: consent records, application credentials and individual identities are protected. | All traffic uses HTTPS; Passwords are stored only as hashes made with an established algorithm; No personal data appears in logs | Sprint 1 |

## 13. Notes for presentation and defense

- Explain why Sprint 1 is a whole: on the deployed system a person can be registered, consent, be verified, withdraw and be denied, and the ledger can be checked.
- Explain every estimate relative to the yardstick (A-US01 = 3 points) and every rank using the four questions in section 6.
- Be ready for these questions: why the translation and language switch are in Sprint 2 while keyboard-friendly design and language files start in Sprint 1; why the SDK is in Sprint 2 while the demonstration app calls the verification API directly in Sprint 1; why validity periods (C-US10) are Should and not Must; how a material change is detected (A-US07).
- Open OpenProject during the presentation. Epics, stories, acceptance criteria, estimates, priorities and sprint labels must match this document.