# Product Backlog and Release Plan (M0 baseline)

Baseline for the backlog review (M0). Mirrors the OpenProject board. Changes after M0 are recorded in OpenProject with a reason.
Last updated: 2026-12-21.

## 1. Problem statement and product goal

**Problem.** Individuals cannot easily see, manage and withdraw the permissions they have given to applications, and organizations struggle to keep consistent, auditable consent records and to enforce them.

**Product goal.** A platform on which individuals manage purpose-specific consent across participating applications, and organizations register purposes, publish versioned bilingual notices and verify consent through a documented protocol and SDK before processing, with withdrawal enforced within 60 seconds and a tamper-evident history.

**Limits.** Not a legally certified Consent Manager; cannot control non-participating applications; does not establish legal compliance.

## 2. Personas

| Persona | Profile | Goals | Frustrations |
|---|---|---|---|
| **Individual (data principal)**, e.g. Meera, 27, uses several apps on her phone, not technical | Wants control without reading legal text | Understand what each app does with her data, grant only what she wants, withdraw in a few steps, use her own language, use assistive technology if needed | Long notices, pre-ticked boxes, withdrawal harder than agreeing, no record of what she agreed to |
| **App Developer**, e.g. Arjun, backend developer at a small company that builds apps | Needs to respect consent without building a consent system | Integrate in a few lines, receive clear allow/deny reasons, stop processing quickly on withdrawal, trust the decision is genuine | Vague protocols, caching surprises, unclear errors |
| **Org Privacy Admin**, e.g. Kavya, privacy lead at the same company | Accountable for how the organization handles consent | Define purposes and scopes, publish notices in two languages, see who consented to what, prove history was not altered, separate access by role | Scattered records, notice changes that are not tracked, no evidence for auditors |

The panel acts as **Product Owner (reviewer)** for demonstration stories.

## 3. Epics

| Epic | Name | Why it is placed here | Presenter |
|---|---|---|---|
| E1 | Organization and application registration | Foundation: nothing else can be configured or tested without it | Aiswarya CA |
| E2 | Purposes and data scopes | Defines what consent means; required before notices | Aiswarya CA |
| E3 | Privacy notices and versioning | Core requirement (versioned, bilingual, re-consent on material change) | Naveen Velan S N |
| E4 | Individual consent management | Primary user value: grant, review, withdraw | Naveen Velan S N |
| E5 | Consent integration protocol | Contracts must be fixed early so backend, frontend and SDK can proceed in parallel | Sivasubramani K J |
| E6 | Verification API and SDK | Highest technical risk and central claim: signed, scoped, time-limited decisions | Aiswarya CA |
| E7 | Revocation | Second central claim: bounded revocation latency | Aiswarya CA |
| E8 | Tamper-evident ledger | Third central claim: integrity of history | Aiswarya CA |
| E9 | Access control, audit and records | Protects organizations from each other; enables administration | Sanapureddy Dharshini |
| E10 | Accessibility and internationalization | Explicit requirement; cheaper to build in than retrofit | Naveen Velan S N |
| E11 | Demonstration and delivery | Proves the full lifecycle end to end | Sivasubramani K J |

Every bullet of the problem statement maps to an epic: registration (E1), purposes (E2), notices (E3), consent (E4), protocol (E5), verification and SDK (E6), revocation (E7), ledger (E8), privacy and access control (E9), accessible bilingual consent (E10), demonstration applications (E11).

## 4. Definition of Done

- Acceptance criteria are met and demonstrated.
- Unit tests cover the new behaviour; integration tests where the change spans components.
- The CI pipeline passes on the pull request and on main.
- The pull request is reviewed and approved by a different team member.
- No secrets or real personal data in code or history.
- Interface changes meet accessibility and internationalization requirements (keyboard operable, text from i18n resources).
- Documentation and the API specification are updated where affected.
- Merged to main and, where applicable, deployed to the cloud environment.
- AI-assisted work is logged and its verification evidence is attached to the pull request.

## 5. Estimation and prioritization method

- **Estimates** are relative story points on a Fibonacci scale (1, 2, 3, 5, 8). The reference story is **US-06 (define purposes linked to scopes) = 3 points**: one entity with validation, API, interface and tests. A story is 5 when it crosses several layers or carries security risk. Any story that would exceed 5 is split; none in this backlog does.
- **Priority** combines MoSCoW with value and risk: (1) stories on the critical path of the first deployable lifecycle go first; (2) stories that carry a central design claim or technical risk (verification, revocation, ledger) are built early so risk surfaces early; (3) stories needed for requirements that are hard to retrofit (accessibility, i18n, isolation) are included from the start; (4) analytics, exports and convenience features come last.
- **Rank** is the position in the ordered backlog. Ties within a slice follow dependencies.

## 6. Backlog summary

| Slice | User stories | Story points (stories) | Enabler points | Total points | Share of total |
|---|---|---|---|---|---|
| Phase 1 (about 40% build) | 22 | 81 | 13 | 94 | 45% |
| Phase 2 (completion) | 30 | 97 | 18 | 115 | 55% |
| **Total** | 52 | 178 | 31 | 209 | 100% |

Phase 1 contains 22 of 52 stories (42% by count) and 45% of points, which is about 40% of the planned functionality. Its points are weighted toward foundations (registration, verification, ledger) that Phase 2 builds on. Phase 2 also carries the capacity for stakeholder change requests.

## 7. Story map (user journey)

The backbone follows the journey from configuring an application to auditing it. Stories under each step are listed in priority order. **P1** = Phase 1, **P2** = Phase 2.

| Journey step | Phase 1 stories | Phase 2 stories |
|---|---|---|
| 1. Register and configure | US-01 register my organization (3)<br>US-02 register an application and receive client credentials (5)<br>US-05 define data scopes (for example contact_info) for my applica… (2)<br>US-06 define purposes and link each to one or more scopes (3) | US-08 set a validity period for each purpose (5)<br>US-07 edit or retire a purpose (2)<br>US-03 rotate or revoke an application's credentials (3)<br>US-04 deactivate an application (3) |
| 2. Publish notice | US-09 create version 1 of a privacy notice for chosen purposes and… (5)<br>US-10 add a translation of a notice in a second language (3) | US-12 publish a new version of a notice (3)<br>US-13 have the platform detect material changes in a new notice ve… (5)<br>US-14 be prompted to review a changed notice (3)<br>US-11 preview a notice in both languages before publishing (3) |
| 3. Consent | US-15 sign in with a pseudonymous account (3)<br>US-16 grant consent for specific purposes on a hosted consent page (5)<br>US-17 review my current consents in one place (3)<br>US-18 withdraw consent for a purpose (3) | US-19 decline consent explicitly (2)<br>US-20 view the history of my consent decisions (3)<br>US-21 export my consent history (3)<br>US-22 receive a confirmation reference after each decision (3)<br>US-23 filter my consents by app, purpose and status (2) |
| 4. Integrate and verify | US-24 read a draft of the consent protocol (3)<br>US-25 have a defined consent state machine (3)<br>US-28 verify consent through an authenticated API (5)<br>US-29 receive decisions as signed, scoped, time-limited tokens (5) | US-31 guard an operation using an SDK or middleware (5)<br>US-32 have the SDK cache decisions only until they expire (3)<br>US-27 read the final protocol document with worked examples (3)<br>US-30 verify a token offline using a published public key (3)<br>US-26 receive consistent error responses (2)<br>US-33 have the SDK fail closed on errors and timeouts (3)<br>US-34 view my application's recent verification decisions (3) |
| 5. Withdraw and revoke | US-35 have withdrawn consent stop working quickly (5) | US-36 be notified by webhook when consent is revoked (5) |
| 6. Audit and administer | US-41 have my organization's data isolated from other organization… (5)<br>US-37 have every consent event appended to a hash-chained ledger (5)<br>US-38 verify ledger integrity on demand (3) | US-42 assign roles to organization members (5)<br>US-40 read a documented integrity model (2)<br>US-39 be told which ledger entry broke the chain (2)<br>US-44 view consent records for my applications (3)<br>US-43 see an audit log of administrative actions (3)<br>US-45 export consent records and the audit log as CSV (3)<br>US-46 see consent counts per purpose (5) |
| 7. Accessible and bilingual use | US-47 switch the interface language (3)<br>US-48 complete consent flows using only the keyboard (3) | US-49 use consent flows with a screen reader (5)<br>US-50 be able to withdraw in no more steps than granting (2) |
| 8. Demonstrate | US-51 see a demonstration app perform a consent-dependent operatio… (3)<br>US-52 watch a scripted end-to-end lifecycle demonstration (3) | — |

## 8. Release slices

### Phase 1: first deployable whole (about 40%)

**Goal:** a deployed build in which an organization configures an application, an individual grants consent, an application verifies it, the individual withdraws, and the application is denied within 60 seconds, with every event in a verifiable ledger.

**Included stories:** US-01, US-02, US-41, US-05, US-06, US-24, US-25, US-09, US-10, US-15, US-16, US-37, US-28, US-29, US-17, US-18, US-35, US-38, US-47, US-48, US-51, US-52.

**Enablers:** EN-01 (CI), EN-02 (cloud deployment), EN-03 (schema and migrations).

**Checkpoints:** end of stretch 1 (9 Jan) deployed skeleton with CI green and registration/configuration stories working; end of stretch 2 (30 Jan) grant, verify allow, withdraw, verify deny working live.

### Phase 2: completion

**Goal:** complete the product, harden it and validate it.

**Included stories:** US-12, US-13, US-19, US-31, US-32, US-42, US-27, US-49, US-50, US-40, US-36, US-30, US-26, US-39, US-20, US-21, US-44, US-43, US-14, US-08, US-07, US-03, US-33, US-11, US-22, US-34, US-23, US-45, US-04, US-46.

**Enablers:** EN-04 (logging and monitoring), EN-05 (coverage, regression, performance), EN-06 (documentation), EN-07 (security hardening).

**Fixed at M1:** the Phase 2 backlog is frozen at the M1 review, apart from recorded change requests.

## 9. Dependencies

- Registration (US-01, US-02) precedes everything else; organization isolation (US-41) is built immediately after so later stories inherit it.
- Purposes and scopes (US-05, US-06) precede notices (US-09, US-10), which precede the grant page (US-16).
- The protocol draft and state machine (US-24, US-25) must be agreed before verification (US-28), ledger (US-37) and the grant page are built in parallel.
- Verification (US-28) and tokens (US-29) precede revocation (US-35), the SDK (US-31) and the demo app (US-51).
- The ledger (US-37) precedes withdrawal (US-18) and ledger verification (US-38).
- The CI pipeline (EN-01) and deployment (EN-02) must exist before the end of stretch 1.
- Material-change handling (US-13) needs published versions (US-12) and verification (US-28).

## 10. Risks

| # | Risk | Likelihood / impact | Mitigation |
|---|---|---|---|
| R1 | Only about 20 effective coding days in Phase 1 because the review overlaps active day 3 and there are two long pauses | High / High | Prepare repository, CI skeleton and schema before 6 Jan; freeze scope; keep stories at 5 points or fewer |
| R2 | Token signing and key handling done incorrectly | Medium / High | Use an established library; no custom cryptography; keys outside the repository; test tampering and expiry |
| R3 | Revocation timing proves unreliable with caching clients | Medium / High | Token lifetime of 30 seconds or less; timing test in CI from the first working version |
| R4 | Team members new to collaborative development produce conflicting changes | Medium / Medium | Branch protection, small pull requests, peer review, clear workflow in README |
| R5 | AI-generated code that the author cannot explain | Medium / High | Human-written pull request explanations; logging in AI_USAGE.md; walkthrough practice at stretch ends |
| R6 | Loss of context across the 17-day and 8-day pauses | High / Medium | RESTART.md before each pause; 30-minute sync on 27 Jan |
| R7 | A stakeholder change request arrives after M0 | High / Medium | Reserve capacity in Phase 1 stretch 3 and Phase 2; log changes with reason in OpenProject |
| R8 | Accessibility left until late | Medium / Medium | US-48 in Phase 1; accessibility criteria on every interface story |
| R9 | Hosting for the tracker or application becomes unavailable | Medium / Medium | Backups of tracker data; documented redeploy steps |

## 11. Technical enablers

Enablers are necessary technical work with no direct user value, so they are not written as user stories. They are tracked and estimated on the same scale.

| ID | Enabler | Acceptance criteria | Points | Slice | Priority |
|---|---|---|---|---|---|
| EN-01 | Continuous integration pipeline running unit and integration tests on every pull request | • Opening a PR triggers the pipeline<br>• A failing test blocks merging | 5 | Phase 1 | Must |
| EN-02 | Cloud deployment of the working skeleton from the main branch | • Merging to main deploys automatically<br>• A health endpoint returns 200 on the deployed URL | 5 | Phase 1 | Must |
| EN-03 | Database schema and migrations for the core tables | • Migrations run from an empty database<br>• The schema matches the ERD | 3 | Phase 1 | Must |
| EN-04 | Logging and monitoring of the deployed service | • Errors and verification decisions are logged<br>• An alert or dashboard shows service health | 5 | Phase 2 | Should |
| EN-05 | Coverage, regression and performance testing of verification | • Coverage is reported in CI<br>• A performance test on /verify records latency under load | 5 | Phase 2 | Should |
| EN-06 | Installation guide, release notes and user manual | • A new member installs the system using only the guide<br>• Release notes list features and known limits | 5 | Phase 2 | Must |
| EN-07 | Security hardening and rate limiting | • Rate limiting is applied to verification and sign-in<br>• A dependency and secret scan runs in CI | 3 | Phase 2 | Should |

## 12. User stories (ordered by rank)

| ID | Rank | Story | Acceptance criteria | Pts | Priority | Depends on |
|---|---|---|---|---|---|---|
| | | **PHASE 1** | | | | |
| US-01 | 1 | As an **Org Privacy Admin**, I want to register my organization, so that my applications can use the platform. | • Given a valid organization name and admin email, when I submit, then the organization is created with a unique ID and I become its admin<br>• Given an existing organization name or admin email, when I submit, then the request is rejected with a clear duplicate error (HTTP 409) | 3 | Must | — |
| US-02 | 2 | As an **Org Privacy Admin**, I want to register an application and receive client credentials, so that the application can call the platform securely. | • Given I am an org admin, when I register an app, then a client ID and secret are generated and the secret is shown only once<br>• The secret is stored only as a hash<br>• Given an API call without valid credentials, then the response is 401 | 5 | Must | US-01 |
| US-41 | 3 | As an **Org Privacy Admin**, I want to have my organization's data isolated from other organizations, so that no other organization can read or change it. | • Cross-organization access to any resource returns 403<br>• Unauthenticated access returns 401<br>• Automated tests cover each resource type | 5 | Must | US-01 |
| US-05 | 4 | As an **Org Privacy Admin**, I want to define data scopes (for example contact_info) for my application, so that consent can be limited to categories of data. | • Given an app, when I create a scope with a name and description, then it is listed under that app<br>• Scope names are unique within an app | 2 | Must | US-02 |
| US-06 | 5 | As an **Org Privacy Admin**, I want to define purposes and link each to one or more scopes, so that consent is always purpose-specific. | • Given scopes exist, when I create a purpose, then it must link to at least one scope<br>• A purpose cannot link to a scope that belongs to another app or organization | 3 | Must | US-05 |
| US-24 | 6 | As an **App Developer**, I want to read a draft of the consent protocol, so that I understand the messages and states involved. | • The draft defines request and response formats for grant, verify and withdraw<br>• It lists consent states and permitted transitions<br>• Backend and frontend leads have reviewed it | 3 | Must | — |
| US-25 | 7 | As an **App Developer**, I want to have a defined consent state machine, so that consent behaves predictably. | • States and legal transitions are documented (none, granted, declined, withdrawn, expired, superseded)<br>• An illegal transition is rejected and changes nothing<br>• Unit tests cover every permitted and rejected transition | 3 | Must | US-24 |
| US-09 | 8 | As an **Org Privacy Admin**, I want to create version 1 of a privacy notice for chosen purposes and scopes, so that individuals can see exactly what they consent to. | • Given purposes and scopes, when I create a notice, then it has a version number, text, and linked purposes and scopes<br>• A notice cannot be published without at least one linked purpose<br>• A published notice version cannot be edited | 5 | Must | US-06 |
| US-10 | 9 | As an **Org Privacy Admin**, I want to add a translation of a notice in a second language, so that individuals can read it in their own language. | • Given a notice, when I add a translation, then it is retrievable by language code<br>• A notice cannot be published unless both languages are present | 3 | Must | US-09 |
| US-15 | 10 | As an **Individual**, I want to sign in with a pseudonymous account, so that the platform does not hold more identity data than necessary. | • Given I register, then only a minimal login identifier is collected (no name, phone or address)<br>• Sessions expire after a documented idle period | 3 | Must | US-01 |
| US-16 | 11 | As an **Individual**, I want to grant consent for specific purposes on a hosted consent page, so that only the processing I choose is authorized. | • The page shows the notice in my chosen language with each purpose as a separate option that is not pre-selected<br>• Granting analytics creates a record for analytics only<br>• The consent record stores the notice version I saw<br>• The number of steps to grant is counted and documented (see US-50) | 5 | Must | US-09, US-10, US-15 |
| US-37 | 12 | As an **Org Privacy Admin**, I want to have every consent event appended to a hash-chained ledger, so that history is tamper-evident. | • entry_hash equals SHA-256 of the previous hash concatenated with the canonical JSON of the entry<br>• Sequence numbers are contiguous and the ledger has no update or delete path<br>• A unit test checks a known hash vector | 5 | Must | US-25 |
| US-28 | 13 | As an **App Developer**, I want to verify consent through an authenticated API, so that my application processes data only when allowed. | • Given valid credentials, individual, purpose and scope, POST /verify returns allow or deny with a reason code from the fixed list<br>• Invalid or missing credentials return 401<br>• A mismatched purpose or scope returns deny with PURPOSE_MISMATCH or SCOPE_MISMATCH | 5 | Must | US-02, US-16, US-25 |
| US-29 | 14 | As an **App Developer**, I want to receive decisions as signed, scoped, time-limited tokens, so that a decision cannot be forged or reused for another purpose. | • The token contains decision ID, purpose, scope and an expiry of at most 30 seconds<br>• A modified token fails signature verification<br>• A token issued for purpose A is rejected for purpose B<br>• The signing key is never stored in the repository | 5 | Must | US-28 |
| US-17 | 15 | As an **Individual**, I want to review my current consents in one place, so that I know what I have agreed to. | • The list shows app, purposes, status, date and notice version<br>• After any grant or withdrawal, reloading the list shows the latest status | 3 | Must | US-16 |
| US-18 | 16 | As an **Individual**, I want to withdraw consent for a purpose, so that processing based on it stops. | • Given a granted purpose, when I withdraw, then its status becomes WITHDRAWN and a ledger entry is appended<br>• Withdrawal takes no more steps than granting<br>• Withdrawing an already withdrawn purpose leaves the state unchanged and returns success (idempotent) | 3 | Must | US-16, US-37 |
| US-35 | 17 | As an **Individual**, I want to have withdrawn consent stop working quickly, so that my choice is respected promptly. | • After withdrawal, POST /verify returns deny WITHDRAWN<br>• With an SDK client that caches decisions, processing stops within REVOCATION_MAX_INTERVAL of 60 seconds<br>• An automated timing test asserts this and runs in CI | 5 | Must | US-18, US-29 |
| US-38 | 18 | As an **Org Privacy Admin**, I want to verify ledger integrity on demand, so that I can detect unauthorized modification. | • GET /ledger/verify returns valid for an untouched ledger<br>• After a stored entry is modified, the result is invalid (automated tamper test) | 3 | Must | US-37 |
| US-47 | 19 | As an **Individual**, I want to switch the interface language, so that I can use the platform in my own language. | • A language switch is available on every page<br>• All interface text comes from i18n resource files, with no hard-coded strings<br>• The selection persists for the session | 3 | Must | US-16 |
| US-48 | 20 | As an **Individual**, I want to complete consent flows using only the keyboard, so that assistive-technology users are not excluded. | • Grant, review and withdraw can all be completed by keyboard alone<br>• Focus is always visible and there are no keyboard traps<br>• A manual test record is saved in the evidence folder | 3 | Must | US-16, US-17, US-18 |
| US-51 | 21 | As an **App Developer**, I want to see a demonstration app perform a consent-dependent operation, so that the full effect of consent is visible in a real flow. | • The operation (for example generating a wellness report) runs only after an allow decision<br>• After withdrawal, the same request is denied and the reason is shown | 3 | Must | US-28 |
| US-52 | 22 | As a **Product Owner (reviewer)**, I want to watch a scripted end-to-end lifecycle demonstration, so that I can judge the product against the problem statement. | • The script runs in about 2 minutes: configure, grant, verify allow, withdraw, verify deny, ledger verify<br>• It has been rehearsed at least twice on the deployed environment | 3 | Must | US-51, US-38, US-35 |
| | | **PHASE 2** | | | | |
| US-12 | 23 | As an **Org Privacy Admin**, I want to publish a new version of a notice, so that changes in processing are communicated. | • Given a published notice, when I publish a revision, then it receives the next version number<br>• Earlier versions remain accessible and existing consent records still reference the version the individual saw | 3 | Must | US-10 |
| US-13 | 24 | As an **Org Privacy Admin**, I want to have the platform detect material changes in a new notice version, so that individuals are asked to consent again when processing expands. | • Given a new version adds a purpose or scope, then affected consents are marked SUPERSEDED for the added processing and verification returns deny SUPERSEDED until consent is renewed<br>• Given a wording-only change, then existing consent remains valid | 5 | Must | US-12, US-28 |
| US-19 | 25 | As an **Individual**, I want to decline consent explicitly, so that my refusal is recorded and respected. | • Given I decline a purpose, then a DECLINED record with the notice version is stored<br>• Verification for that purpose returns deny NO_CONSENT | 2 | Must | US-16 |
| US-31 | 26 | As an **App Developer**, I want to guard an operation using an SDK or middleware, so that integration takes only a few lines. | • Guarding an operation needs at most 10 lines, documented in an example<br>• When denied, the operation does not execute and the reason is returned<br>• The SDK has unit tests | 5 | Must | US-29 |
| US-32 | 27 | As an **App Developer**, I want to have the SDK cache decisions only until they expire, so that performance improves without weakening revocation. | • A second request within the token lifetime makes no API call<br>• After expiry the SDK calls the API again<br>• A test with a controlled clock shows the cache never outlives the token | 3 | Must | US-31 |
| US-42 | 28 | As an **Org Privacy Admin**, I want to assign roles to organization members, so that each member has only the access they need. | • Roles Admin, Editor and Viewer exist; Viewer cannot modify anything<br>• A role change takes effect on the member's next request<br>• Role rules are tested | 5 | Must | US-41 |
| US-27 | 29 | As an **App Developer**, I want to read the final protocol document with worked examples, so that I can integrate without asking the team. | • The document includes sequence diagrams, sample requests and responses, error handling and versioning<br>• A team member outside the backend integrates the demo app using only this document | 3 | Must | US-24 |
| US-49 | 30 | As an **Individual**, I want to use consent flows with a screen reader, so that I can review, grant and withdraw consent independently. | • Controls expose labels and roles that the screen reader announces correctly<br>• Testing is documented with the screen reader, browser and device used | 5 | Must | US-48 |
| US-50 | 31 | As an **Individual**, I want to be able to withdraw in no more steps than granting, so that withdrawing is never harder than agreeing. | • The method for counting steps is documented<br>• Measured steps for withdraw are at most those for grant, and results are recorded | 2 | Must | US-18 |
| US-40 | 32 | As an **Org Privacy Admin**, I want to read a documented integrity model, so that I understand what the ledger does and does not guarantee. | • The document states what is detected (modification, deletion, reordering) and what is not (a full rewrite by someone with database and key access)<br>• It has been reviewed by the backend lead and test lead | 2 | Must | US-38 |
| US-36 | 33 | As an **App Developer**, I want to be notified by webhook when consent is revoked, so that my application can stop processing immediately. | • A registered endpoint receives a signed event within 5 seconds of a withdrawal<br>• Failed deliveries are retried with backoff and shown in a delivery log | 5 | Should | US-35 |
| US-30 | 34 | As an **App Developer**, I want to verify a token offline using a published public key, so that I can validate decisions without an extra round trip. | • A public-key endpoint is available<br>• A sample verifies a valid token and rejects an expired or modified one | 3 | Should | US-29 |
| US-26 | 35 | As an **App Developer**, I want to receive consistent error responses, so that my application can handle failures reliably. | • Every error response has a code, message and request ID<br>• HTTP 401, 403, 404, 409 and 422 are used consistently and tested | 2 | Should | US-28 |
| US-39 | 36 | As an **Org Privacy Admin**, I want to be told which ledger entry broke the chain, so that I can investigate where tampering occurred. | • The result includes the first invalid sequence number with the expected and actual hash | 2 | Should | US-38 |
| US-20 | 37 | As an **Individual**, I want to view the history of my consent decisions, so that I can see how my choices changed. | • History lists grant, decline and withdraw events in time order with notice version<br>• History entries cannot be edited or deleted by any user | 3 | Should | US-18 |
| US-21 | 38 | As an **Individual**, I want to export my consent history, so that I keep my own copy. | • Given I request an export, then a JSON or CSV file with all my records is downloaded<br>• The export contains no other individual's data | 3 | Should | US-20 |
| US-44 | 39 | As an **Org Privacy Admin**, I want to view consent records for my applications, so that I can answer queries about individual consents. | • Records are listed by app, purpose and status with pagination<br>• Only pseudonymous identifiers are shown | 3 | Should | US-41, US-16 |
| US-43 | 40 | As an **Org Privacy Admin**, I want to see an audit log of administrative actions, so that actions are accountable. | • Create, update, delete and role-change actions record actor, action, target and time<br>• The log is read-only and filterable by date | 3 | Should | US-42 |
| US-14 | 41 | As an **Individual**, I want to be prompted to review a changed notice, so that I can decide again with current information. | • Given a material change, then my dashboard shows a prompt for the affected app<br>• I can grant or decline under the new version and my earlier decision stays in my history | 3 | Should | US-13 |
| US-08 | 42 | As an **Org Privacy Admin**, I want to set a validity period for each purpose, so that consent expires automatically when it should. | • Given consent older than the purpose's validity period, when verified, then the decision is deny with reason EXPIRED<br>• The validity period is configurable in days and its default is documented | 5 | Should | US-06, US-28 |
| US-07 | 43 | As an **Org Privacy Admin**, I want to edit or retire a purpose, so that I can adjust processing as the application evolves. | • Given a retired purpose, then new consent for it is refused and existing records remain visible<br>• Editing a purpose's scopes is flagged as a potential material change (see US-13) | 2 | Should | US-06 |
| US-03 | 44 | As an **Org Privacy Admin**, I want to rotate or revoke an application's credentials, so that a compromised secret stops working. | • Given I rotate credentials, then the old secret returns 401 on the next request and a new secret is shown once<br>• The rotation is recorded with actor and time | 3 | Should | US-02 |
| US-33 | 45 | As an **App Developer**, I want to have the SDK fail closed on errors and timeouts, so that a platform outage never causes unauthorized processing. | • When the platform is unreachable, the SDK denies after a configurable timeout<br>• Retries are bounded and tested | 3 | Should | US-31 |
| US-11 | 46 | As an **Org Privacy Admin**, I want to preview a notice in both languages before publishing, so that errors are caught before individuals see them. | • The preview shows exactly what an individual will see, in each language<br>• Previewing does not create any consent record | 3 | Should | US-10 |
| US-22 | 47 | As an **Individual**, I want to receive a confirmation reference after each decision, so that I can show what I decided and when. | • After grant, decline or withdraw, a reference ID is displayed<br>• The reference matches the corresponding ledger sequence number | 3 | Could | US-37 |
| US-34 | 48 | As an **App Developer**, I want to view my application's recent verification decisions, so that I can debug integration problems. | • The latest 100 decisions with reason codes are listed<br>• Only my own application's decisions are visible | 3 | Could | US-28 |
| US-23 | 49 | As an **Individual**, I want to filter my consents by app, purpose and status, so that I can find a specific consent quickly. | • Filters can be combined<br>• When nothing matches, a clear empty-state message is shown | 2 | Could | US-17 |
| US-45 | 50 | As an **Org Privacy Admin**, I want to export consent records and the audit log as CSV, so that I can share them with auditors. | • The export respects organization isolation<br>• It includes timestamp, event type and notice version | 3 | Could | US-43, US-44 |
| US-04 | 51 | As an **Org Privacy Admin**, I want to deactivate an application, so that it can no longer verify consent. | • Given an app is deactivated, then its verification calls return 403<br>• Existing consent records are retained and an admin can reactivate the app | 3 | Could | US-02 |
| US-46 | 52 | As an **Org Privacy Admin**, I want to see consent counts per purpose, so that I understand uptake and withdrawal trends. | • Counts of granted, declined and withdrawn per purpose are shown<br>• Counts match the underlying records (tested) | 5 | Could | US-44 |

## 13. Notes for presentation and defense

- Explain why Phase 1 is a whole: a person can configure, consent, be verified, withdraw and be denied on the deployed system.
- Explain every estimate relative to US-06 (3 points).
- Expect questions on: why US-28/29/35/37 carry 5 points; why SDK work is in Phase 2 (the demo app calls the verification API directly in Phase 1); why consent validity periods (US-08) are Should rather than Must; how material change is detected (US-13).
- Be ready to open OpenProject live: epics, stories, acceptance criteria, estimates, priority and slice must match this document.
