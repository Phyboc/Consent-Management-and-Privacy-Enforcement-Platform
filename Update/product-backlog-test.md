# Product Backlog: Test Version (10 stories per epic)

For team discussion only. The baseline backlog stays as it is.

## Board-wide constraints

- **Security and privacy (E-C04):** Consent records, application credentials and individual identities are protected. Check: All traffic uses HTTPS; Passwords are stored only as hashes made with an established algorithm; No personal data appears in logs.
- **Technology (C-C02):** Use established authentication protocols and cryptographic libraries; custom cryptographic primitives and blockchain are not part of the project. Check: No hand-written cryptographic primitives exist in the repository; Library choices are recorded in decision records.
- **Delivery and deployment (E-C01):** The product is deployed to the cloud and uses a CI/CD pipeline that runs unit and integration tests on every pull request. Check: Merging to main deploys automatically; A failing test blocks merging; A health endpoint returns 200.
- **Scope and compliance (E-C02):** The project connects to SDG 16 (Peace, Justice and Strong Institutions), Target 16.10, through helping people understand and control consent for use of their personal data. The contribution is indirect. The platform is a compliance-aware engineering solution, not a legally certified Consent Manager, and it applies only to participating applications. Check: The statement appears in the README, the board and the presentation; No text claims certification or legal compliance.

## EP-A Organization, Application and Notice Management

### A-US01 Register organization

Rank 1 · 3 points · Must · Sprint 1

**1. User story**

As an Org Privacy Admin, I want to register my organization on the platform, so that my applications can start using consent management.

**2. Acceptance criteria**

- A valid organization name and admin email create the organization with a unique ID and an admin account
- A duplicate name or email is rejected with HTTP 409

**3. Tasks**

- [BE] Organization and admin tables and migration
- [BE] POST /orgs endpoint with validation
- [FE] Organization registration form
- [QA] Tests for success and duplicate cases
- [QA] Negative tests for each duplicate case
- [BE] Unique constraints in the schema

**4. Validations and constraints**

- A-V01 Validation: Validate that duplicate organization names, admin emails and application names within an organization are rejected. Check: API returns 409 with a clear message; No partial record is created.

### A-US02 Register application and receive credentials

Rank 2 · 5 points · Must · Sprint 1 · Depends on A-US01

**1. User story**

As an Org Privacy Admin, I want to register an application and receive its credentials, so that my application can securely ask the platform about consent.

**2. Acceptance criteria**

- Client ID and secret are generated and the secret is shown only once
- The secret is stored only as a hash
- An API call without valid credentials returns 401

**3. Tasks**

- [BE] Application table and credential generation with hashing
- [BE] Client authentication on API calls
- [FE] Application registration screen with one-time secret display
- [DO] Secret handling in environment configuration
- [QA] Tests for credential issue and 401 cases
- [DO] Secret scanning in CI
- [BE] Redact credentials in logs

**4. Validations and constraints**

- A-C03 Constraint: Application integration credentials are protected and never shown again after creation. Check: The secret is shown once and stored only as a hash; No secret appears in logs or the repository.

### A-US03 Define data scopes and purposes

Rank 5 · 5 points · Must · Sprint 1 · Depends on A-US02

**1. User story**

As an Org Privacy Admin, I want to define the kinds of data my application uses and the purposes, and link each purpose to the data it covers, so that individuals can agree to one purpose without agreeing to everything.

**2. Acceptance criteria**

- A scope has a name and description and is unique within the application
- A purpose links to at least one scope
- A purpose cannot link to a scope of another application or organization

**3. Tasks**

- [BE] Scope and purpose tables and endpoints
- [BE] Linking and ownership validation
- [FE] Purpose and scope management screens
- [QA] Tests for linking rules
- [QA] Negative tests for both cases
- [BE] Validation in the service layer

**4. Validations and constraints**

- A-V02 Validation: Validate that a purpose with no scope, or with a scope from another application, cannot be saved. Check: API returns 422 when no scope is linked; API returns 403 or 422 for a scope from another application.

### A-US04 Publish privacy notice version 1

Rank 8 · 5 points · Must · Sprint 1 · Depends on A-US03

**1. User story**

As an Org Privacy Admin, I want to publish a privacy notice that lists the purposes and data it covers, so that individuals can see exactly what they are agreeing to.

**2. Acceptance criteria**

- A notice has a version number, text, linked purposes and linked scopes
- A published version cannot be edited

**3. Tasks**

- [BE] Notice, notice_purposes and notice_scopes tables
- [BE] Create and publish endpoints
- [FE] Notice editor
- [QA] Tests for immutability after publish
- [BE] Notice version reference on consent records
- [QA] Test that the record shows the version presented

**4. Validations and constraints**

- A-C02 Constraint: Each consent record is associated with the notice version presented, and expanded processing requires renewed consent. Check: A consent record stores the notice version ID; A material change triggers renewed consent (A-US07).

### A-US05 Add a second-language translation

Rank 23 · 3 points · Must · Sprint 2 · Depends on A-US04

**1. User story**

As an Org Privacy Admin, I want to provide the notice in a second language, so that individuals can read it in the language they understand best.

**2. Acceptance criteria**

- A translation is retrievable by language code
- A notice cannot be published unless both languages exist

**3. Tasks**

- [BE] notice_translations table and endpoint
- [FE] Translation editing screen
- [FE] Language choice in notice display
- [QA] Tests for the two-language rule
- [FE] Language field on every notice
- [FS] Plain-language checklist
- [QA] Tests for the three rules
- [BE] Immutability enforced in the data layer

**4. Validations and constraints**

- A-C01 Constraint: (from the problem statement) Every notice version is available in at least two languages and written in plain language. Check: Every published version has two translations; A team member who did not write the notice checks it against a plain-language checklist.
- A-V03 Validation: Validate that a notice without both languages or without a linked purpose cannot be published, and that a published version cannot be modified. Check: Publishing is rejected with a clear error in each case; Editing a published version returns an error and changes nothing.

### A-US06 Publish an updated notice version

Rank 25 · 3 points · Must · Sprint 2 · Depends on A-US04

**1. User story**

As an Org Privacy Admin, I want to publish an updated version of a notice while keeping earlier versions, so that people can see what changed and what they originally agreed to.

**2. Acceptance criteria**

- The revision receives the next version number
- Earlier versions remain accessible
- Existing consent records keep the version they were given under

**3. Tasks**

- [BE] Versioning logic and endpoint
- [FE] Version list and compare view
- [QA] Tests that old records keep their version

**4. Validations and constraints**

- None specific; the board-wide constraints apply.

### A-US07 Detect material changes

Rank 26 · 3 points · Must · Sprint 2 · Depends on A-US06, C-US03 · Split from A-US07

**1. User story**

As an Org Privacy Admin, I want the platform to tell me when a notice change expands what data is used, so that I know people must be asked again.

**2. Acceptance criteria**

- A version that adds a purpose or scope marks affected consents SUPERSEDED for the added processing
- A wording-only change leaves consent valid

**3. Tasks**

- [BE] Compare purposes and scopes between versions
- [FE] Warning that a change is material
- [QA] Tests for material and non-material changes

**4. Validations and constraints**

- None specific; the board-wide constraints apply.

### A-US09 Require renewed consent

Rank 27 · 2 points · Must · Sprint 2 · Depends on A-US07 · Split from A-US07

**1. User story**

As an Individual, I want the new use of my data blocked until I agree again, so that an expanded notice never applies to me silently.

**2. Acceptance criteria**

- Verification returns deny SUPERSEDED until consent is renewed

**3. Tasks**

- [BE] SUPERSEDED state and transition
- [QA] Tests for material and non-material changes

**4. Validations and constraints**

- None specific; the board-wide constraints apply.

### B-US08 Be told when a notice change needs my decision

Rank 45 · 3 points · Should · Sprint 2 · Depends on A-US09 · Moved from EP-B

**1. User story**

As an Individual, I want to be told when a notice I agreed to has changed in a way that needs my decision, so that I can decide again before the new use begins.

**2. Acceptance criteria**

- The dashboard shows a prompt for each affected app
- I can grant or decline under the new version
- My earlier decision stays in my history

**3. Tasks**

- [BE] Flag consents needing renewal
- [FE] Prompt banner and renewal flow
- [QA] End-to-end test of renewal

**4. Validations and constraints**

- None specific; the board-wide constraints apply.

### A-US08 Manage application credentials

Rank 47 · 5 points · Should · Sprint 2 · Depends on A-US02

**1. User story**

As an Org Privacy Admin, I want to rotate or revoke an application's credentials and deactivate the application, so that a leaked or retired application can no longer use the platform.

**2. Acceptance criteria**

- After rotation the old secret returns 401 and the new secret is shown once
- A deactivated application receives 403 on verification
- Records of a deactivated application are kept

**3. Tasks**

- [BE] Rotation and deactivation endpoints
- [FE] Credential management screen
- [QA] Tests for 401 and 403 behaviour

**4. Validations and constraints**

- None specific; the board-wide constraints apply.

## EP-B Individual Consent Experience

### B-US01 Sign in with a pseudonymous account

Rank 11 · 3 points · Must · Sprint 1 · Depends on A-US01

**1. User story**

As an Individual, I want to sign in with a pseudonymous account, so that I can manage my consent without handing over more personal details than necessary.

**2. Acceptance criteria**

- Only a minimal login identifier is collected (no name, phone or address)
- Sessions expire after a documented idle period

**3. Tasks**

- [BE] User table and authentication using an established library
- [FE] Sign-in and sign-up screens
- [QA] Tests for session expiry
- [BE] Review the schema against this rule
- [FS] Record the justification in a decision record

**4. Validations and constraints**

- B-C02 Constraint: The platform minimizes the personal information it stores. Check: Only a login identifier and a pseudonymous ID are stored for individuals; Each new stored field has a recorded justification.

### B-US02 Choose purposes on the consent page

Rank 12 · 5 points · Must · Sprint 1 · Depends on A-US04, B-US01, D-US03

**1. User story**

As an Individual, I want to choose which purposes I agree to on a consent page, one by one, so that I only authorize the uses I am comfortable with.

**2. Acceptance criteria**

- The notice is shown in my chosen language
- Each purpose is a separate option and none is pre-selected
- Granting analytics creates a record for analytics only
- The record stores the notice version I saw

**3. Tasks**

- [BE] Grant endpoint and consent state change
- [BE] Ledger entry on grant
- [FE] Hosted consent page
- [FE] Purpose options with plain descriptions
- [QA] Tests including the analytics-only case
- [FE] Review of the consent page by a second member

**4. Validations and constraints**

- B-C01 Constraint: Consent is requested separately for each purpose, with no bundled or pre-selected options. Check: No purpose is selected by default; Each purpose has its own description.

### B-US04 Review current consents

Rank 16 · 3 points · Must · Sprint 1 · Depends on B-US02

**1. User story**

As an Individual, I want to see all my consents in one place and filter them, so that I always know what I have agreed to and with whom.

**2. Acceptance criteria**

- The list shows app, purposes, status, date and notice version
- Filters by app, purpose and status can be combined
- The list shows the latest status after any change

**3. Tasks**

- [BE] Consents-for-me endpoint with filters
- [FE] Privacy dashboard list and filters
- [QA] Tests for filter combinations

**4. Validations and constraints**

- None specific; the board-wide constraints apply.

### B-US05 Withdraw consent

Rank 17 · 3 points · Must · Sprint 1 · Depends on B-US02, D-US03

**1. User story**

As an Individual, I want to withdraw consent as easily as I gave it, so that I can stop an app using my data whenever I change my mind.

**2. Acceptance criteria**

- Status becomes WITHDRAWN and a ledger entry is appended
- Withdrawal takes no more steps than granting
- Withdrawing twice leaves the state unchanged and succeeds

**3. Tasks**

- [BE] Withdraw endpoint (idempotent) and ledger entry
- [BE] Trigger revocation handling
- [FE] Withdraw control in the dashboard
- [QA] Tests including repeated withdrawal
- [QA] Define the counting method
- [QA] Measure both flows and record
- [FE] Shorten the flow if withdraw is longer

**4. Validations and constraints**

- B-V01 Validation: Validate that withdrawing consent takes no more steps than granting it, using a documented way of counting steps. Check: The counting method is documented; Measured steps for withdraw are at most those for grant; The result is recorded. (checked in Sprint 2)

### B-US09 Switch the interface language

Rank 24 · 3 points · Must · Sprint 2 · Depends on B-US02

**1. User story**

As an Individual, I want to switch the interface to my language, so that I can read and use the platform in the language I understand.

**2. Acceptance criteria**

- A language switch is on every page
- All text comes from language files, with no hard-coded strings
- The selection persists for the session

**3. Tasks**

- [FE] Language framework and files for two languages
- [FE] Language switch component
- [QA] Test that no hard-coded strings remain

**4. Validations and constraints**

- None specific; the board-wide constraints apply.

### B-US03 Decline consent

Rank 28 · 2 points · Must · Sprint 2 · Depends on B-US02

**1. User story**

As an Individual, I want to decline a purpose and have my refusal recorded, so that an app cannot treat my silence or refusal as a yes.

**2. Acceptance criteria**

- A DECLINED record with the notice version is stored
- Verification returns deny NO_CONSENT for that purpose

**3. Tasks**

- [BE] Decline endpoint and state
- [FE] Decline control on the consent page
- [QA] Tests for deny after decline

**4. Validations and constraints**

- None specific; the board-wide constraints apply.

### B-US10 Use consent flows with the keyboard only

Rank 31 · 3 points · Must · Sprint 2 · Depends on B-US02, B-US04, B-US05

**1. User story**

As an Individual, I want to complete every consent action using only the keyboard, so that I can manage my consent even if I cannot use a mouse.

**2. Acceptance criteria**

- Grant, review and withdraw can all be completed by keyboard
- Focus is visible and there are no keyboard traps
- A manual test record is saved

**3. Tasks**

- [FE] Tab order, focus styles and keyboard handling
- [QA] Manual keyboard test and saved record

**4. Validations and constraints**

- None specific; the board-wide constraints apply.

### B-US11 Use consent flows with a screen reader

Rank 35 · 5 points · Must · Sprint 2 · Depends on B-US10

**1. User story**

As an Individual, I want to use the consent pages with a screen reader, so that I can review, grant and withdraw consent independently if I cannot see the screen.

**2. Acceptance criteria**

- Controls expose labels and roles that are announced correctly
- Testing is documented with the screen reader, browser and device used

**3. Tasks**

- [FE] Labels, roles and live regions
- [QA] Screen reader test and written record
- [FS] Add the record to the evidence folder

**4. Validations and constraints**

- None specific; the board-wide constraints apply.

### B-US06 View history and confirmation references

Rank 41 · 5 points · Should · Sprint 2 · Depends on B-US05

**1. User story**

As an Individual, I want to see the history of my decisions and get a reference for each one, so that I can prove what I decided and when.

**2. Acceptance criteria**

- History lists grant, decline and withdraw events in time order with notice version
- Each decision shows a reference matching its ledger sequence number
- History cannot be edited

**3. Tasks**

- [BE] History endpoint
- [BE] Return ledger sequence as the reference
- [FE] History view and confirmation message
- [QA] Tests for reference matching

**4. Validations and constraints**

- None specific; the board-wide constraints apply.

### B-US07 Export consent history

Rank 42 · 3 points · Should · Sprint 2 · Depends on B-US06

**1. User story**

As an Individual, I want to download a copy of my consent history, so that I keep my own record even if I stop using the platform.

**2. Acceptance criteria**

- A JSON or CSV file with all my records is downloaded
- The file contains no other individual's data

**3. Tasks**

- [BE] Export endpoint
- [FE] Export button
- [QA] Test that other users' data is absent
- [QA] Two-user export test

**4. Validations and constraints**

- B-V02 Validation: Validate that an export never contains another individual's records. Check: An automated test with two users shows the exports are disjoint.

## EP-C Consent Protocol, Verification and SDK

### C-US01 Read the protocol draft

Rank 6 · 3 points · Must · Sprint 1

**1. User story**

As an App Developer, I want to read a clear description of the messages my app exchanges with the platform, so that I can build the integration correctly the first time.

**2. Acceptance criteria**

- Request and response formats for grant, verify and withdraw are defined
- States and permitted transitions are listed
- The backend and frontend leads have reviewed it

**3. Tasks**

- [FS] Write the protocol draft
- [BE] Review for feasibility
- [FE] Review for the consent page

**4. Validations and constraints**

- None specific; the board-wide constraints apply.

### C-US02 Clear consent states

Rank 7 · 3 points · Must · Sprint 1 · Depends on C-US01

**1. User story**

As an Individual, I want to have each of my consents in exactly one clear state, such as granted or withdrawn, so that there is never doubt about whether an app may use my data.

**2. Acceptance criteria**

- States are none, granted, declined, withdrawn, expired and superseded
- An illegal transition is rejected and changes nothing
- Unit tests cover every permitted and rejected transition

**3. Tasks**

- [BE] Implement the state machine
- [QA] Transition table tests

**4. Validations and constraints**

- None specific; the board-wide constraints apply.

### C-US11 Send people to the consent page and receive the result

Rank 13 · 3 points · Must · Sprint 1 · Depends on A-US02, B-US02

**1. User story**

As an App Developer, I want to send a person to the platform's consent page for specific purposes and get the result back, so that my app can collect consent without building its own screens.

**2. Acceptance criteria**

- The app redirects to the consent page with its application ID and the requested purposes
- After the decision the person returns to the app's registered address with the result
- Unregistered return addresses are rejected

**3. Tasks**

- [BE] Consent request handling and return address check
- [FE] Consent page entry with application context and return step
- [QA] Tests for valid and invalid requests

**4. Validations and constraints**

- None specific; the board-wide constraints apply.

### C-US03 Ask whether processing is allowed

Rank 14 · 5 points · Must · Sprint 1 · Depends on A-US02, B-US02, C-US02

**1. User story**

As an App Developer, I want to ask the platform whether I may process a person's data for a purpose and get a clear answer with a reason, so that my app processes data only when allowed and can explain a refusal.

**2. Acceptance criteria**

- POST /verify returns allow or deny with a reason code from the fixed list
- Invalid or missing credentials return 401
- A purpose or scope mismatch returns deny with the matching code
- All errors share one format with code, message and request ID

**3. Tasks**

- [BE] /verify endpoint and decision logic
- [BE] Reason codes and error format
- [DO] Deploy and expose the endpoint
- [QA] Decision matrix tests
- [QA] Response schema test
- [BE] Enumerated type for reason codes

**4. Validations and constraints**

- C-V03 Validation: Validate that responses use only NO_CONSENT, WITHDRAWN, PURPOSE_MISMATCH, SCOPE_MISMATCH, EXPIRED and SUPERSEDED. Check: A schema test fails if any other code appears.

### C-US04 Receive signed, short-lived decisions

Rank 15 · 5 points · Must · Sprint 1 · Depends on C-US03

**1. User story**

As an App Developer, I want to receive each answer as a signed, short-lived proof limited to one purpose, so that nobody can forge it or reuse it for something the person did not agree to.

**2. Acceptance criteria**

- The token contains decision ID, purpose, scope and an expiry of at most 30 seconds
- A modified token fails signature verification
- A token for purpose A is rejected for purpose B
- The signing key is never stored in the repository

**3. Tasks**

- [BE] Token creation using an established library
- [DO] Key storage in the secret store
- [QA] Tamper, expiry and cross-purpose tests
- [QA] Test that alters each token field
- [QA] Cross-purpose test

**4. Validations and constraints**

- C-C01 Constraint: (from the problem statement) Verification decisions must be signed, scoped and time-limited. Check: Verified by C-V01, C-V02 and the token expiry tests.
- C-V01 Validation: Validate that any change to a token makes signature verification fail. Check: Changing any part of the payload or signature leads to rejection.
- C-V02 Validation: Validate that a token issued for one purpose cannot authorize a different purpose. Check: Presenting a purpose-A token for purpose B results in deny.

### C-US06 Protect an operation with the SDK

Rank 29 · 5 points · Must · Sprint 2 · Depends on C-US04

**1. User story**

As an App Developer, I want to protect an operation with a few lines from a ready-made library, so that I do not have to build consent checking myself.

**2. Acceptance criteria**

- Guarding an operation needs at most 10 lines in the documented example
- A denied operation does not run and the reason is returned
- The SDK has unit tests

**3. Tasks**

- [FS] Implement the SDK or middleware
- [FS] Write an integration example
- [QA] SDK unit tests

**4. Validations and constraints**

- None specific; the board-wide constraints apply.

### C-US07 Reuse answers only until they expire

Rank 30 · 3 points · Must · Sprint 2 · Depends on C-US06

**1. User story**

As an App Developer, I want to have the library reuse an answer only until it expires, so that my app stays fast without ignoring a withdrawal.

**2. Acceptance criteria**

- A request within the token lifetime makes no API call
- After expiry the SDK calls the API again
- A test with a controlled clock shows the cache never outlives the token

**3. Tasks**

- [FS] Cache with expiry
- [QA] Tests with a controlled clock

**4. Validations and constraints**

- None specific; the board-wide constraints apply.

### C-US09 Read the finished protocol guide

Rank 34 · 3 points · Must · Sprint 2 · Depends on C-US01

**1. User story**

As an App Developer, I want to read the finished protocol guide with worked examples, so that I can integrate without asking the platform team.

**2. Acceptance criteria**

- Includes sequence diagrams, sample requests and responses, error handling and versioning
- A member outside the backend integrates the demo app using only the guide

**3. Tasks**

- [FS] Complete the guide and diagrams
- [QA] Run the integration trial

**4. Validations and constraints**

- None specific; the board-wide constraints apply.

### C-US05 Check a decision offline

Rank 39 · 3 points · Should · Sprint 2 · Depends on C-US04

**1. User story**

As an App Developer, I want to check a proof myself using a published key, so that I can trust a decision without an extra call to the platform.

**2. Acceptance criteria**

- A public-key endpoint exists
- A sample verifies a valid token and rejects an expired or modified one

**3. Tasks**

- [BE] Public-key endpoint
- [FS] Sample verification code
- [QA] Tests with valid and invalid tokens

**4. Validations and constraints**

- None specific; the board-wide constraints apply.

### C-US08 Refuse processing when the platform is unreachable

Rank 48 · 3 points · Should · Sprint 2 · Depends on C-US06

**1. User story**

As an App Developer, I want to have the library refuse processing when the platform cannot be reached, so that an outage never causes data use without consent.

**2. Acceptance criteria**

- When the platform is unreachable, the SDK denies after a configurable timeout
- Retries are bounded

**3. Tasks**

- [FS] Timeout and retry handling
- [QA] Outage simulation tests

**4. Validations and constraints**

- None specific; the board-wide constraints apply.

## EP-D Revocation and Tamper-Evident Ledger

### D-US03 Record decisions in a linked log

Rank 9 · 3 points · Must · Sprint 1 · Depends on C-US02 · Split from D-US03

**1. User story**

As an Org Privacy Admin, I want to have every consent decision recorded in a log that cannot be quietly changed, so that I can trust and prove what each person agreed to.

**2. Acceptance criteria**

- Each entry hash is SHA-256 of the previous hash and the canonical JSON of the entry
- Sequence numbers are contiguous

**3. Tasks**

- [BE] Ledger table and append service
- [BE] Canonical JSON serialization
- [QA] Known-vector hash test
- [QA] Vector test
- [BE] Sequence check

**4. Validations and constraints**

- D-V04 Validation: Validate the entry hash against a known test vector and validate contiguous sequence numbers. Check: The unit test passes against the vector; A sequence gap fails verification.

### D-US09 Block changes to the log

Rank 10 · 2 points · Must · Sprint 1 · Depends on D-US03 · Split from D-US03

**1. User story**

As an Org Privacy Admin, I want no way to edit or delete log entries, so that the history can be trusted.

**2. Acceptance criteria**

- There is no update or delete path for ledger rows

**3. Tasks**

- [DO] Database permissions preventing update and delete
- [DO] Restrict the database role
- [QA] Attempt update and delete in tests

**4. Validations and constraints**

- D-C02 Constraint: The ledger is append-only and cryptographically linked. Check: No code path or database permission allows update or delete.

### D-US01 Deny after withdrawal

Rank 18 · 2 points · Must · Sprint 1 · Depends on B-US05, C-US04 · Split from D-US01

**1. User story**

As an Individual, I want every new check to be denied after I withdraw, so that my decision is respected.

**2. Acceptance criteria**

- After withdrawal, verification returns deny WITHDRAWN

**3. Tasks**

- [BE] Revocation logic and short token lifetime
- [QA] Decision matrix tests

**4. Validations and constraints**

- D-C03 Constraint: Expired, withdrawn or superseded consent must not authorize further processing. Check: The decision matrix covers expired, withdrawn and superseded cases.

### D-US07 Stop cached use within 60 seconds

Rank 19 · 3 points · Must · Sprint 1 · Depends on D-US01 · Split from D-US01

**1. User story**

As an Individual, I want apps that reuse earlier answers to stop within a fixed time, so that they cannot keep using my data after I say stop.

**2. Acceptance criteria**

- With a caching SDK client, processing stops within 60 seconds
- An automated timing test asserts this in CI

**3. Tasks**

- [FS] Caching test client
- [QA] Timing test
- [DO] Run the timing test in CI
- [BE] Constant and configuration
- [FS] Document it in the protocol
- [QA] Write the timing test with a caching client
- [DO] Add it to the pipeline
- [QA] Token lifetime test

**4. Validations and constraints**

- D-C01 Constraint: (from the problem statement) Withdrawn consent becomes unusable within a defined maximum interval, including when applications cache decisions. The interval is REVOCATION_MAX_INTERVAL = 60 seconds. Check: The interval is a named constant used by tests and documentation.
- D-V01 Validation: Validate that denial occurs within 60 seconds after withdrawal for a client that caches decisions. Check: The timing test passes in CI on every build.
- D-V02 Validation: Validate that no token has an expiry later than 30 seconds after it was issued. Check: A test inspects issued tokens and fails if expiry exceeds 30 seconds.

### D-US04 Check that the history has not been altered

Rank 20 · 3 points · Must · Sprint 1 · Depends on D-US03

**1. User story**

As an Org Privacy Admin, I want to check on demand that the consent history has not been altered, so that I can show auditors our records are trustworthy.

**2. Acceptance criteria**

- GET /ledger/verify returns valid for an untouched ledger
- After a stored entry is modified, the result is invalid

**3. Tasks**

- [BE] Recompute the chain
- [FE] Verification result screen for admins
- [QA] Tamper test
- [QA] Tamper tests

**4. Validations and constraints**

- D-V03 Validation: Validate that modifying, deleting or reordering ledger rows makes verification fail. Check: Each of the three changes is detected in an automated test.

### D-US06 Read what the log does and does not protect against

Rank 36 · 2 points · Must · Sprint 2 · Depends on D-US04

**1. User story**

As an Org Privacy Admin, I want to read what the log does and does not protect against, so that I do not overstate what the platform guarantees.

**2. Acceptance criteria**

- States what is detected (modification, deletion, reordering) and what is not (a full rewrite by someone with database and key access)
- Reviewed by the backend and test leads

**3. Tasks**

- [BE] Draft the integrity model
- [QA] Review against the tamper tests
- [BE] Write the document
- [QA] Review it

**4. Validations and constraints**

- D-C04 Constraint: Mechanisms to detect unauthorized modification work under a documented integrity model. Check: The document exists and is linked from the README.

### D-US02 Notify applications of a withdrawal

Rank 37 · 3 points · Should · Sprint 2 · Depends on D-US07 · Split from D-US02

**1. User story**

As an App Developer, I want to be told right away when someone withdraws consent, so that my app can stop processing immediately.

**2. Acceptance criteria**

- A registered endpoint receives a signed event within 5 seconds of withdrawal

**3. Tasks**

- [BE] Webhook registration and delivery with retry
- [DO] Queue or worker setup
- [QA] Delivery and retry tests

**4. Validations and constraints**

- None specific; the board-wide constraints apply.

### D-US08 Retry and review failed notifications

Rank 38 · 2 points · Should · Sprint 2 · Depends on D-US02 · Split from D-US02

**1. User story**

As an App Developer, I want failed withdrawal notices retried and listed, so that I do not miss one.

**2. Acceptance criteria**

- Failed deliveries are retried with backoff and shown in a delivery log

**3. Tasks**

- [BE] Webhook registration and delivery with retry
- [FE] Delivery log view
- [DO] Queue or worker setup
- [QA] Delivery and retry tests

**4. Validations and constraints**

- None specific; the board-wide constraints apply.

### D-US05 See where tampering was detected

Rank 40 · 2 points · Should · Sprint 2 · Depends on D-US04

**1. User story**

As an Org Privacy Admin, I want to see exactly where an altered record was detected, so that I can investigate a tampering incident.

**2. Acceptance criteria**

- The result includes the first invalid sequence number with the expected and actual hash

**3. Tasks**

- [BE] Report the first mismatch
- [QA] Test with tampering at several positions

**4. Validations and constraints**

- None specific; the board-wide constraints apply.

### C-US10 Set how long consent stays valid

Rank 46 · 5 points · Should · Sprint 2 · Depends on A-US03, C-US03 · Moved from EP-C

**1. User story**

As an Org Privacy Admin, I want to set how long each consent stays valid, so that old consent expires on its own and is not relied on forever.

**2. Acceptance criteria**

- Consent older than the validity period returns deny EXPIRED
- The period is set in days and its default is documented

**3. Tasks**

- [BE] Validity setting and expiry check
- [FE] Validity field on the purpose screen
- [QA] Expiry tests

**4. Validations and constraints**

- None specific; the board-wide constraints apply.

## EP-E Privacy, Access Control, Audit and Demonstration

### E-US01 Separate each organization's data

Rank 3 · 3 points · Must · Sprint 1 · Depends on A-US01 · Split from E-US01

**1. User story**

As an Org Privacy Admin, I want to have my organization's data kept separate from every other organization, so that no one else can read or change my consent records.

**2. Acceptance criteria**

- Cross-organization access to any resource returns 403
- Automated tests cover each resource type

**3. Tasks**

- [BE] Organization scoping in every query and endpoint
- [QA] Isolation test suite
- [DO] Test data for two organizations
- [QA] One test per resource type

**4. Validations and constraints**

- E-V01 Validation: Validate that every resource type rejects access from another organization. Check: Each resource type returns 403 when requested by another organization.

### E-US09 Block unauthenticated access

Rank 4 · 2 points · Must · Sprint 1 · Depends on E-US01 · Split from E-US01

**1. User story**

As an Org Privacy Admin, I want requests without valid sign-in rejected, so that outsiders cannot reach my records.

**2. Acceptance criteria**

- Unauthenticated access returns 401

**3. Tasks**

- [BE] Organization scoping in every query and endpoint
- [QA] Isolation test suite
- [QA] Endpoint sweep test

**4. Validations and constraints**

- E-V02 Validation: Validate that unauthenticated and invalid-credential requests return 401. Check: Each protected endpoint returns 401 without valid credentials.

### E-US07 See a sample app that respects consent

Rank 21 · 3 points · Must · Sprint 1 · Depends on C-US03, C-US11

**1. User story**

As an App Developer, I want to see a sample app that only performs an action when consent is given, so that I can see the whole idea working in a real flow.

**2. Acceptance criteria**

- The operation (for example generating a wellness report) runs only after an allow decision
- After withdrawal the same request is denied and the reason is shown

**3. Tasks**

- [FS] Build the demonstration application
- [FE] Simple interface for the operation
- [DO] Deploy the demonstration application
- [FS] Separate project structure for the demo app
- [QA] Check that no platform internals are imported

**4. Validations and constraints**

- E-C03 Constraint: (from the problem statement) One or two demonstration applications, developed independently of the platform, show the platform in use. Check: The demo app lives in its own folder with its own dependencies; It uses only the public API and SDK and never touches the platform database; It can be started and deployed without the platform source.

### E-US08 Watch a scripted walkthrough of the whole lifecycle

Rank 22 · 3 points · Must · Sprint 1 · Depends on E-US07, D-US04, D-US07

**1. User story**

As a Product Owner (reviewer), I want to watch a short scripted walkthrough of the whole lifecycle, so that I can judge the product against the problem statement.

**2. Acceptance criteria**

- The script runs in about 2 minutes: configure, grant, verify allow, withdraw, verify deny, check the ledger
- It has been rehearsed at least twice on the deployed environment

**3. Tasks**

- [FS] Write the script
- [QA] Rehearse and time it
- [DO] Keep stable demonstration data and environment
- [QA] Write the test
- [DO] Run it after deployment

**4. Validations and constraints**

- E-V03 Validation: Validate the complete lifecycle automatically: grant, allow, withdraw, deny within the interval, ledger verification. Check: The test passes on the deployed environment and in CI.

### E-US02 Assign roles with limited rights

Rank 32 · 3 points · Must · Sprint 2 · Depends on E-US01 · Split from E-US02

**1. User story**

As an Org Privacy Admin, I want to give team members only the access they need, so that a mistake or misuse by one person cannot affect everything.

**2. Acceptance criteria**

- Roles Admin, Editor and Viewer exist and Viewer cannot modify anything

**3. Tasks**

- [BE] Role model and permission checks
- [FE] Member and role management screen
- [QA] Permission tests

**4. Validations and constraints**

- None specific; the board-wide constraints apply.

### E-US10 Apply role changes at once

Rank 33 · 2 points · Must · Sprint 2 · Depends on E-US02 · Split from E-US02

**1. User story**

As an Org Privacy Admin, I want a role change to apply on the next request, so that removed access stops immediately.

**2. Acceptance criteria**

- A role change takes effect on the next request

**3. Tasks**

- [BE] Role model and permission checks
- [QA] Permission tests

**4. Validations and constraints**

- None specific; the board-wide constraints apply.

### E-US04 Look up consent records for my applications

Rank 43 · 3 points · Should · Sprint 2 · Depends on E-US01, B-US02

**1. User story**

As an Org Privacy Admin, I want to look up consent records for my applications, so that I can answer a person's or an auditor's question.

**2. Acceptance criteria**

- Records are listed by app, purpose and status with pagination
- Only pseudonymous identifiers are shown

**3. Tasks**

- [BE] Records endpoint with pagination
- [FE] Records table in the organization dashboard
- [QA] Tests

**4. Validations and constraints**

- None specific; the board-wide constraints apply.

### E-US03 See who changed what

Rank 44 · 3 points · Should · Sprint 2 · Depends on E-US02

**1. User story**

As an Org Privacy Admin, I want to see who changed what in the administration area, so that actions are accountable.

**2. Acceptance criteria**

- Create, update, delete and role changes record actor, action, target and time
- The log is read-only and filterable by date

**3. Tasks**

- [BE] Audit event recording
- [FE] Audit log view
- [QA] Tests

**4. Validations and constraints**

- None specific; the board-wide constraints apply.

### E-US06 See my app's recent decisions

Rank 49 · 3 points · Could · Sprint 2 · Depends on C-US03

**1. User story**

As an App Developer, I want to see my app's recent decisions and the reasons for them, so that I can find out why a request was denied.

**2. Acceptance criteria**

- The latest 100 decisions with reason codes are listed
- Only my own application's decisions are visible

**3. Tasks**

- [BE] Decisions endpoint
- [FE] Decision list
- [QA] Isolation test

**4. Validations and constraints**

- None specific; the board-wide constraints apply.

### E-US05 Export records and the audit trail

Rank 50 · 3 points · Could · Sprint 2 · Depends on E-US03, E-US04

**1. User story**

As an Org Privacy Admin, I want to export consent records and the audit trail, so that I can share evidence with auditors.

**2. Acceptance criteria**

- The export respects organization isolation
- It includes timestamp, event type and notice version

**3. Tasks**

- [BE] CSV export
- [FE] Export action
- [QA] Isolation test for export

**4. Validations and constraints**

- None specific; the board-wide constraints apply.