# Implementation Slices and Acceptance

**Version 0.2 · Complete for architecture review**

Use this handoff with the [architecture](../architecture/architecture.md), [data model](data-model.md), [API contracts](api-contracts.md) and [decisions](../architecture/adr/architecture-decisions.md). The runnable first demonstration combines S00–S02. It needs only synthetic accounts and records. Actual authority assignments, governing terms and regional data-handling approvals enter at the production gates. The architecture phase ends before code changes. [First-slice brief](../requirements/construction-contract-management-first-slice-brief.md)

## Common implementation and verification

- Use a root Maven project with `src/main/java`, `src/main/resources/templates` and `src/main/resources/db/migration`. Configure Surefire for `*Test` and Failsafe for `*IT`. `./mvnw clean verify` runs both. Run Testcontainers against the pinned PostgreSQL 18 release with distinct migration and runtime roles. Assign Flyway migration numbers in merge order; prove a fresh setup and upgrade from the previous slice. Keep production-like constraints and grants in integration tests.
- Keep API and workspace adapters on the same application facades. Cover allowed action, role and project denial, wrong parent, CSRF, validation, stale version and replay as applicable. Assert state, receipt and audit effects at the DB boundary. Coordinate races with independent database connections or API requests, barriers and bounded timeouts. Use a fixed clock for date boundaries. Separate command atomicity from visible query scope tests.
- Add matching message keys to `en-US`, `zh-CN` and `ar-SA` for each journey. Check that key sets match, that rendered journeys contain zero untranslated application messages, and that locale switching preserves stored data. Run browser checks on current stable Chrome and Edge desktop. Inspect Arabic navigation, tables, forms, validation and mixed-direction identifiers. Record browser version, fixture, expected and actual result.
- Each slice is done when its workspace journey, API contract, migrations and cumulative `./mvnw clean verify` pass. Record trace IDs, synthetic test data, verification commands, results and the approvals or live inputs used. Keep real credentials, passwords and actual files out of test fixtures and source control.

## First demonstration acceptance

Use `docker compose -f compose.yml -f compose.demo.yml up --build --wait` on Linux. Bind the demo app port to `127.0.0.1` and retain the PostgreSQL named volume. Document the URL and operator instructions for setting fixture account secrets. Seed `demo.admin` scoped to all three projects and `demo.cn` scoped only to the China project as contract administrators. Seed three regional projects and three fictitious counterparties. Use `US-DEMO` in `America/Los_Angeles`, `CN-DEMO` in `Asia/Shanghai` and `SA-DEMO` in `Asia/Riyadh`. Seed no preexisting drafts so the first verification creates them through the workspace. Use one USD, one CNY and one SAR contract, mixed-script references such as `CN-项目-01` and `SA-عقد-01`, both tax bases and a planned end date. Use fictional Chinese and Arabic counterparty names. Limit seeding to explicit demo configuration with credentials provided outside source control. Rerun the startup command without recreating fixture accounts or records.

| Check | Steps and expected result | Trace |
|---|---|---|
| FD01 Save and find | Sign in as `demo.admin`. Open an assigned project, create the draft, find it by exact reference and reload detail. Verify project, counterparty, owner, original amount, currency, tax basis, form, language and entered date. | S01–S02, F01, FR01–FR02 |
| FD02 Validate input | Submit a case/normalization-equivalent reference in the same project and a separate draft with a required field missing. Verify clear localized errors, unchanged scoped count and zero inserted drafts. | S02, BR01, FR01 |
| FD03 Check scope | Create test records in the assigned China and unassigned US and Saudi projects. As `demo.cn`, apply the same list filters and compare expected counts. Request an unassigned detail directly in workspace and API. Expect 404 and zero protected fields. | S01–S02, F02, FR03, NFR01 |
| FD04 Verify localization | Complete the register path in `en-US`, `zh-CN` and `ar-SA`. Enter representative Chinese and Arabic names in draft titles and find them by title prefix. Verify seeded legal names find the correct counterparties by name prefix. Check Arabic layout and mixed-direction reference placement. Check USD, CNY and SAR codes and both tax labels. Switch language within one record; requery API and compare amount, currency, basis, date and project zone. | S01–S02, F20, FR14, BR12 |
| FD05 Run and restart | Sign in from Chrome and Edge on the Linux Docker demo. Restart the application and database containers with the volume retained, sign in again and retrieve the saved draft. | S00–S02, D12, NFR08–NFR09 as applicable |

Do the first demonstration from actual application entry points after implementation. Its feature boundary is the `DRAFT` register with project-scoped local login and three locales. S03 and later deliver evidence, review, execution, variations, obligations, payment tracking and closure.

## S00 Boot and Docker runtime

- **Objective** · Build, package and start the workspace with real PostgreSQL and a repeatable Linux Docker runtime.
- **Dependencies** · Architecture approval and an approved persistence decision reflected in `AGENTS.md`, the architecture and this slice. IT host selection is required for the real-data pilot. [Persistence decision](../architecture/adr/persistence.md)
- **Modules** · `platform`, `web`.
- **Implementation** · Pin a supported Spring Boot 4.1.x patch, Java 21, Maven Wrapper and PostgreSQL 18 image version. Create Compose base and bounded demo override. Separate app/database/migration runtime, bind demo to loopback and persist PostgreSQL. Configure MVC, default-deny security, the approved persistence stack, Flyway, Actuator, problem response base, UTF-8 message bundles and cross-module dependency test. Document wrapper and Compose commands.
- **Tests** · Verify the resolved runtime dependencies match the approved persistence stack. Verify clean migration, transaction rollback and runtime DDL denial against PostgreSQL. Boot the containerized JAR. Check liveness and readiness on connected and disconnected database, unauthorized protected routes and discovery of unit and integration tests.
- **Done** · A fresh Linux checkout builds and starts via the documented commands and `verify` runs an integration test against PostgreSQL.

## S01 Named local users and project scopes

- **Objective** · Admit named staff, restrict the workspace by project and support localized authentication and administration. F02, FR03, FR11 and FR14 foundations.
- **Dependencies** · S00. Use documented D01, D04, D09 and D12 defaults for synthetic accounts.
- **Modules** · `access`, `audit`, `platform`, `web`.
- **Implementation** · Add users, regional projects, grants, audit and receipts. Implement local login, temporary password bootstrap/update and secure sessions. Implement system-admin and scoped Commercial Manager grant editing, one eligible account lookup and revocation with user versions. Add locale selection and three translated bundles, RTL scaffolding and project regional defaults. Seed demo users and projects through a demo-only bootstrap. Implement current-permission verification for successful receipt replay.
- **Tests** · Named login, invalid and disabled account denial, generic failure and throttling, first-use and expired password, password/session invalidation, and CSRF. Verify no hash or secret in responses/history. Revoke one project's grant from an active session. Race permission check against revocation, then repeat with a draft command in S02. Manager cannot grant privileged roles, change their own roles or appoint to another project. Verify admin/session locale paths in all three locales.
- **Done** · The demo boots with scoped users and regional projects. An admin can provision and revoke safely, and users can switch all authentication and project pages across the three locales.

## S02 Localized searchable draft register

- **Objective** · Complete the first runnable demonstration. F01, F20, FR01–FR03 and FR14 for the register.
- **Dependencies** · S01 and D02/D04/D07/D10 defaults. Synthetic data only.
- **Modules** · `records`, `access`, `audit`, `platform`, `web`.
- **Implementation** · Add counterparty directory, contract root and editable revision. Implement first-slice forms, draft API and scoped search/detail. Capture actual currency and explicit tax basis, form and signed document language. Use project jurisdiction/zone and regional suggestions. Implement Unicode lookup and project uniqueness, exact and prefix reference search and name prefix filters. Use `STANDARD` intake and `DRAFT` state in the demo. Leave commercial value and execution unavailable until later slices.
- **Tests** · Execute FD01–FD05. Validate two-decimal exact input, missing field, Unicode-equivalent duplicate and distinct-project reuse. Race two creates using the same normalized reference. Seed accessible matches and a matching inaccessible row and assert rows, counts and direct scope are correct. Verify replays and stale draft edits against versions. Verify a Chinese and an Arabic name through save/search and localized form errors.
- **Done** · The first demonstration checks pass on Linux Docker, with recorded evidence of persistence, project isolation and three locale journeys.

## S03 Versioned PDF evidence

- **Objective** · Upload, version and retrieve the same baseline PDF bytes. F03, FR04 and NFR09.
- **Dependencies** · S02, D04/D13 defaults. Evidence scanner and access procedures confirmed before real files.
- **Modules** · `evidence`, `records`, `access`, `audit`, `platform`, `web`.
- **Implementation** · Add document, version and byte storage, baseline upload and content routes. Parse and scan validated PDF with byte/request/concurrency bounds. Keep content, version, target version and audit in one transaction. Check associated project scope again on download. Register other evidence purposes in consuming slices.
- **Tests** · Retrieve hashes of both uploaded versions. Accept a valid 25,000,000-byte PDF and reject 25,000,001 bytes, malformed format and scanner rejection/unavailability. Inject a DB failure after metadata insert, verify rollback and successful same-key retry. Revoke access after issuing a URL and verify direct retrieval fails.
- **Done** · Scoped staff can compare and download exact version bytes. Files outside the policy and failed writes leave zero visible evidence.

## S04 Two-tier baseline review

- **Objective** · Submit an exact revision to one independent named reviewer and retain the outcome. F04, FR05 and FR11.
- **Dependencies** · S03. Synthetic per-currency threshold and named roster fixtures. Actual sponsor policy and assignments required for live routing.
- **Modules** · `workflow`, `records`, `evidence`, `access`, `audit`, `reporting`, `platform`, `web`.
- **Implementation** · Add threshold publication by kind/currency and scoped tier rosters, revision freeze and exact evidence links. Create review, assignment inbox and submit/decide/withdraw commands. Support manager same-tier reassignment with reason. Add contract audit and revision history. Persist frozen threshold version, tier and routed amount.
- **Tests** · For each currency threshold T use T−0.01, T and T+0.01. Verify exactly T selects lower, missing threshold or roster blocks submission, unavailable or self primary leaves a visible pending unassigned review, and only named same-tier independent replacements can take it. Deny a stale or revoked reviewer and race two decisions. Change active policy after submit and verify existing tier and prior decision/evidence survive return and resubmit.
- **Done** · Authorized staff can submit, reassign, return, revise and approve. All acceptance boundaries and history checks pass.

## S05 Execution, signed legacy intake and activation

- **Objective** · Record external execution through standard or verified signed intake, then activate with the project-local date rule. F03, F04 and FR06.
- **Dependencies** · S04. D02/D04/D10 contract provenance and signed evidence defaults.
- **Modules** · `workflow`, `records`, `evidence`, `access`, `audit`, `platform`, `web`.
- **Implementation** · Add signed PDF purpose, standard execution, legacy verification and explicit activation. Preserve executed revision and exact file. A Commercial Manager verifies existing signed sources with source reference and note, without an invented historical review. Display original and current value and dates from the executed baseline.
- **Tests** · Deny missing, wrong-purpose or cross-contract signed proof, invalid state and non-manager legacy verification. Reject missing provenance. Compare legacy verification and execution audit against an empty internal review history; approved standard path retains a review. Test future-effective activation at the boundary and earlier late signing evidence with reported versus recorded dates. Replay leaves one execution.
- **Done** · Standard and verified signed baselines are retrievable after activation with correct provenance and dates.

## S06 Variation draft and internal review

- **Objective** · Record and internally approve a revision of a contract-linked change. F05 and FR07 internal stage.
- **Dependencies** · S05 and D05–D07 defaults.
- **Modules** · `records`, `evidence`, `workflow`, `audit`, `platform`, `web`.
- **Implementation** · Add variation identities, revisions and evidence; reuse the review services with kind `VARIATION`. Enforce same contract currency and tax basis. Support manager request for a fresh reviewed revision when approved scope requires correction before client approval.
- **Tests** · Create, return and resubmit. Apply exact threshold for positive and negative magnitude, and route a time-only zero delta. Deny mismatched currency, tax basis or evidence, inactive parent and inaccessible path. Return an internally approved scope for correction and verify the prior decision stays immutable. Confirm internal approval alone leaves current value unchanged.
- **Done** · Users complete a variation review and retrieve its exact revision and decision.

## S07 Owner or client approval and current value

- **Objective** · Record owner/client approval and apply its exact commercial and approved schedule effect once. F05 and FR07 value stage.
- **Dependencies** · S06 and D06/D07. Use synthetic proof and approvals until actual authority/evidence policy is approved.
- **Modules** · `workflow`, `records`, `evidence`, `audit`, `platform`, `web`.
- **Implementation** · Add client evidence purpose, approval command, immutable record and recorded-date current value. Preserve approval and optional effective dates. Apply approved revised end date in recorded order. Correct applied value with a linked reviewed reversal or compensating variation. Require a fresh internally reviewed revision to record a different approved scope before application.
- **Tests** · At baseline 100,000.00, recorded deltas +10,000.00 and −2,000.00 give 108,000.00; pending +5,000.00 leaves it unchanged, then gives 113,000.00 once recorded. Race same-key and distinct-key actions and verify one effect. Verify approved time-only changes, missing/wrong proof, separately recorded approval date, schedule precedence and a compensating variation.
- **Done** · Reconcile the displayed contract value and end date to the executed baseline and the exact recorded client approvals.

## S08 Obligations and due dates

- **Objective** · Assign, monitor, extend and complete contractual obligations. F06, FR08.
- **Dependencies** · S05 and D04/D08/D09. Independent of variation work after S05.
- **Modules** · `obligations`, `access`, `records`, `evidence`, `audit`, `platform`, `web`.
- **Implementation** · Capture required source clause or approved instruction, owner, date and whether completion evidence is required. Add list, filters, assignment, deadline changes with reasons and completion. Apply project-local deadline rule, preserve original source and verify evidence and assignee scope.
- **Tests** · Check before, at and after the following local midnight and after completion. Include a US daylight saving case, Shanghai and Riyadh. Test assignment and revocation, invalid source, stale update, required-but-absent proof and mismatched file. Verify extension and reassignment before/after audit.
- **Done** · Scoped staff can track, reassign and complete obligations and reconstruct changes.

## S09 Reported progress-payment status

- **Objective** · Track source-scoped application and certificate references and their history. F10, FR13.
- **Dependencies** · S05 and D03/D09 defaults. Independent of S06–S08 after S05.
- **Modules** · `payments`, `records`, `access`, `audit`, `platform`, `web`.
- **Implementation** · Add stable reference and source, status catalog, append-only transitions and finance correction. Validate certification/paid evidence references and reported times. Present five status labels in all locales and show the externally reported timeline with actor and recording time.
- **Tests** · Follow submission, certification with source proof and paid with finance proof. Follow return and resubmission. Deny missing evidence, wrong role, duplicate same-source/same-contract, invalid transitions and cross-contract routes. Allow the same reference from another source. Verify verified correction and retry produce one event without replacing history.
- **Done** · Finance can maintain external statuses and scoped readers can reconcile exact status history.

## S10 Scoped operational views and history

- **Objective** · Provide register, variation log, overdue obligation and payment status views. F07, FR09, FR11 and FR14.
- **Dependencies** · S02, S04 and S07–S09. D07/D09/D14.
- **Modules** · `reporting`, `records`, `workflow`, `obligations`, `payments`, `access`, `audit`, `web`.
- **Implementation** · Implement the four report routes and workspace paths. Reuse scoped query facades. Compute authorized rows, totals and counts in one snapshot. Group approved and pending change sums by currency and tax basis. Apply the overdue filter by project zone and preserve source/payment status drill-down and audited corrections.
- **Tests** · Compare known fixture rows and aggregates across regions, currencies and tax bases. Verify status counts, overdue lists, approved and pending changes, and current payment sources. Confirm revoked scope yields zero protected rows or counts. Reconstruct a baseline decision, variation approval and correction. Verify all four localized views.
- **Done** · All scoped views and totals reconcile to the approved fixture and history permissions.

## S11 Closure, reopening and retained evidence

- **Objective** · Close and reopen under a scoped Commercial Manager while retaining evidence and acknowledging open payments. F08, FR10 and NFR06.
- **Dependencies** · S05, S07–S09 and D11. Live retention and hold authority supplied before pilot.
- **Modules** · `closure`, `records`, `obligations`, `payments`, `access`, `audit`, `web`.
- **Implementation** · Serialize closure against child changes. Block on unresolved variation and open obligation counts. Require exact acknowledgement of open payment versions and record them with reason. Implement manager reopening, hold placement and release, and preserve searchable evidence and history.
- **Tests** · Test each blocker, unauthorized closure/reopen and required reasons. Observe `PAYMENT_ACKNOWLEDGEMENT_REQUIRED` on absent or stale acknowledgement, then close with an open acknowledged reference. Stage a payment/obligation change race and confirm closure either reflects committed blockers/acknowledgements or prevents the later child write. Reopen with reason, retain signed evidence, and verify held records and history survive close/reopen.
- **Done** · Close, acknowledged payment review, historical retrieval and reopen work for the approved actors. Holds are visible and evidence remains intact.

## S12 Linux pilot data and release verification

- **Objective** · Prove operation, recovery, localization and business acceptance on the approved Linux Docker host. F09, F20, FR12, FR14 and NFR01–NFR09.
- **Dependencies** · S00–S11. Confirm all applicable live inputs under D01–D14 before using real records. Complete the signed D09 decision and same-project commercial access tests using synthetic data before entering, importing, uploading or restoring any real contract data. Commission any necessary P1 work separately.
- **Modules** · All MVP modules and deployment configuration.
- **Implementation** · Set up named staff, signed authority policies, private ingress, scanner, alerting and daily encrypted backups in the authorized locations. Reconcile each approved source item as loaded, failed, accepted duplicate or intentionally excluded with reason and owner. Use verified signed intake when applicable. Record browser, performance, recovery and operational evidence. Keep the requirements package and business acceptance record with the release.
- **Tests** · Rehearse all journeys with representative project data per region. Run full allow/deny matrix, separate search/detail loads, keyboard and language checks on Chrome and Edge, isolated restore, and support alert routing. Verify restored signed-file hashes, audit and source counts against the recovery point. Measure the agreed two-week pilot availability window.
- **Done** · All agreed functional and nonfunctional checks pass, source inventory reconciles and the named business owner records the release decision with any accepted residual defects.

### Same-project commercial access acceptance

Use the signed D09 matrix to set expected results. In one project, give two test users different business roles, including `PROJECT_STAFF`, and seed contracts with distinct synthetic original and current values, variation deltas and evidence. Include a record subject to each approved sensitivity exception. Use a separate unassigned project to verify cross-project isolation. [D09 sign-off](../architecture/adr/architecture-decisions.md#d09-commercial-visibility-sign-off)

- Verify the `PROJECT_STAFF` user can see exactly the amounts allowed by the signed policy and compare with a role authorized for the full record where that role exists. Repeat for each role and applicable exception. Test allowed and denied access through register, detail, direct API calls, evidence downloads, history, reports and any approved exports.
- Where the policy restricts records or amounts, verify they cannot be recovered through nested fields, evidence metadata or bytes, counts, totals, filters, sorting or a prior command receipt. After revoking a relevant grant, repeat direct retrieval and replay. Record the signed policy reference and expected and actual results before releasing the real-data gate.

## Release acceptance and traceability

| Coverage | Evidence |
|---|---|
| FR01–FR03 | FD01–FD03 plus S01–S03 and S10. Register writes, filter/count accuracy, project scope and revocation. |
| FR04–FR06 | S03–S05. Exact evidence versions, two tiers, reassignment, execution, verified legacy provenance and date boundaries. |
| FR07–FR10 | S06–S11. Currency and tax matching, applied value, obligations, scoped reports and closure acknowledgement. |
| FR11–FR14 | S01, S04, S07–S12 and FD04. Governed event reconstruction, all source rows reconciled, payment source evidence and localized journeys. |
| EX01–EX10 | Run missing/future execution (S05), legacy duplicate (S02/S12), self approval and stale/racing reviewers (S04), revoked download (S03), recorded variations (S07), interruption (S03/S04/S07), closure (S11), payment mismatch (S09) and retained evidence (S11/S12). |
| NFR01–NFR02 | Cross-project isolation and the signed D09 same-project matrix pass independently. Atomic retry and failure tests produce one accepted effect or zero on failure. |
| NFR03 | Measure search and detail separately at 1,000 contracts and 10 concurrent active users. p95 target ≤ 2 seconds for each, excluding document transfer. |
| NFR04 | Daily backup, RPO ≤ 24 hours and RTO ≤ 4 hours. Time the restore and reconcile scoped data, exact files, history and credentials. |
| NFR05 | At least four of five representative users complete assigned tasks unaided. Check keyboard, labels, focus and localized error recovery. |
| NFR06 | Demonstrate scoped closed-file retrieval and manual hold placement/release, and verify the signed retention procedure. |
| NFR07 | Target 99% during the two-week agreed support window, excluding notified maintenance. Simulate outage and confirm notification. |
| NFR08 | Demonstrate the approved Linux Docker host, operating access route, internal named accounts, file scanning, backup and authorized storage location. |
| NFR09 | Verify current stable Chrome and Edge desktop in all three languages and exact 25 MB PDF accept/reject boundary without partial files. |
| Business measures | Confirm D14 measures based on median signed retrieval ≤ 2 minutes, ≥ 95% register completeness, 10 values reconciled and 10 traceable decisions, or record an approved adjustment for sample size. |

Record the requirement ID, test, environment, fixture/source, expected and actual result, date and reviewer for each gate. [SRS acceptance](../requirements/construction-contract-management-srs.md) · [PRD pilot measures](../requirements/construction-contract-management-prd.md)
