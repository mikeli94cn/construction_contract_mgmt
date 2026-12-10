# Construction Contract Management System
## Business rules and workflows

**Version 0.3 · Draft for business review**

The internal enterprise tool serves authorized project owner, general contractor, and subcontractor staff. The proposed pilot focuses on awarded main contracts. Progress payments are represented by status and reference. The user confirmed amount- or authority-threshold routing for internal approvals and recorded owner or client approval as the trigger for variation value changes. The pilot grants accounts only to authorized staff of the operating general contractor under D01 and D09. Actual authority assignments, applicable contract conditions and retention schedules are production inputs. Decision IDs refer to the PRD.

### Rules

| ID | Proposed rule | Exceptions and decisions |
|---|---|---|
| BR01 | Each contract has a stable identity and a business reference unique within its project. Manual entry from a verified source is the default. | Compare the signed original and approved reference before resolving duplicates. Initial data entry for existing signed contracts requires Commercial Manager verification and recorded provenance. D02/D10. |
| BR02 | Pilot access requires an authorized staff account from the operating general contractor. A party recorded on the same project or contract gains no access through that relationship. Authorized pilot staff with contract-view permission on an assigned project can see all its contract register records and baseline prices. Per-contract visibility exceptions and price masking are outside the pilot. Document access, editing and other actions require their applicable project scope and role permissions. | Apply the same scope to search and counts, contract details, attachments, history and administration. Apply it to register export if F11 is approved for the release. D01/D09. |
| BR03 | A decision is tied to the submitted revision and its evidence. Material edits after submission require withdrawal or return and a fresh review of the changed revision. Approved and executed evidence is preserved. | Agree material fields, clerical correction policy and how replacement documents are authorized. Prevent two concurrent reviewers from silently replacing evidence on a submitted revision. D04/D05/D11. |
| BR04 | Use two tiers keyed by record type and currency. At or below the threshold routes to the lower tier, above routes to the higher tier. Use original signed or proposed baseline amount for the contract and absolute delta for a variation, including zero for time-only. The operating general contractor owns the review. A project-scoped contract administrator from that entity submits the revision. A designated approver must be a different person from the submitter and have authority under that entity's matrix for the project, record type, currency and amount. | Executive sponsor sets thresholds and named authority. Missing or ambiguous configuration blocks decision. An unavailable reviewer can be replaced by an authorized same-tier reassignment with a reason. Returned and rejected decisions require a reason. D05. |
| BR05 | Keep internal approval or verified legacy intake, accepted execution evidence, and activation as distinct events. After the applicable approval or intake checks, a contract with accepted execution evidence stays Executed until the effective date begins in the project time zone, then becomes Active automatically. If the effective date has already arrived when evidence is accepted, activate at acceptance. A contract awaiting evidence keeps its existing state when the date arrives. Preserve the contractual effective date and record the actual activation time. | Follow the applicable rules for signature corrections and verified legacy intake. D02/D04/D05/D10. |
| BR06 | After internal approval, a project-scoped contract administrator from the operating general contractor with evidence-recording permission records the owner or client's approval under the governing agreement. The original submitter may record it if authorized. Match the evidence to the internally approved revision of the same contract and variation. Apply the approved delta once and capture the approval date separately from recording time. | Record authorized negative and time-only changes. Record the agreed revised date when the evidence authorizes time impact. Unresolved scope, partial approvals or retrospective adjustments route to commercial review. Enter only the documented approved scope through a separately reviewed corrected revision or reversing variation. D06. |
| BR07 | For fixed lump sum, current value equals the signed baseline plus deltas with recorded owner or client approval. Use one currency and one explicit tax basis throughout each contract. Input values have two decimal places and totals are reported separately by currency. | Reject a mismatched currency or basis. Finance resolves inconsistencies against approved evidence. Tax computation and FX conversion are deferred. D07. |
| BR08 | Require an accountable owner, an explicit due date and a reference to either a governing contract clause or a documented instruction approved under that contract. If neither source is supplied, reject creation, identify the missing source and save no obligation. An open date-only obligation becomes overdue at the start of the next project-local day. Use manually verified dates for any holiday or extension adjustment required by the signed agreement. | Record reassignment and changes to deadline with an actor and reason. A completed obligation is excluded from the current overdue list. D04/D08. |
| BR09 | The Commercial Manager closes the record after pending variations and outstanding obligations are resolved. For closure, Reported submitted, Under review, Certified and Returned payment references are open. Paid requires no acknowledgement. Show all open references and block closure until the Commercial Manager acknowledges all of them. The closure action preserves payment statuses, authorized visibility of the references and access to evidence. Finance may later update an existing reference under BR11 while the contract stays Closed. | A scoped Commercial Manager can reopen with a reason. Preserve signed evidence and history. Honor any hold designated by the business. Automated disposition is deferred. D11. |
| BR10 | Governed actions record the actor, action, target, revision and time. Record execution evidence acceptance and automatic activation as separate events for the contract revision. Attribute evidence acceptance to the authorized staff member who accepted it and automatic activation to the system, including when activation follows immediately after evidence acceptance. Decisions and corrections retain reasons when required. A duplicate request for the same business action has one effect. | Confirm which reads, exports and administrative changes are audited, which users can inspect the history and how audit data is retained. D09/D11/D13. |
| BR11 | Finance tracks the external payment application or certificate reference and current status within the contract and source. Candidate states are Reported submitted, Under review, Certified, Paid and Returned. Capture the matching external evidence for Certified or the finance source for Paid. Authorized, project-scoped Finance staff may update an existing reference on a closed contract under the same status and evidence rules. Preserve the prior status, actor, time and supporting source reference in the history. The contract stays Closed. | Status describes reported progress. Allow return and subsequent resubmission, preserving status history. A conflicting reference or status is resolved with Finance and the source owner before correction. D03. |
| BR12 | Keep project region, governing jurisdiction, project time zone, contract currency and UI language independent. User locale controls display and Arabic uses right-to-left layout. | Preserve originals and use the entered contractual date. A language switch leaves currency, amounts, source documents and record dates unchanged. D04/D07. |

### MVP authority matrix

The candidate matrix applies to authorized staff of the operating general contractor. Business actions require project scope and role permission. A check mark grants the proposed role permission. The approver column includes distinct authority assignments. The Commercial Manager administers business exceptions within those grants.

| Action | Contract admin | Project staff | Approver | Finance | Auditor | System admin |
|---|---|---|---|---|---|---|
| View scoped contract records | ✓ | ✓ | ✓ | ✓ | ✓ | — |
| Create or edit contract and variation drafts | ✓ | — | — | — | — | — |
| Submit contract or variation | ✓ | — | — | — | — | — |
| Review and record a decision | — | — | ✓ | — | — | — |
| Record execution evidence | ✓ | — | — | — | — | — |
| Record owner or client variation approval evidence | ✓ | — | — | — | — | — |
| Update assigned obligations | ✓ | ✓ | — | — | — | — |
| Maintain progress-payment references and statuses | — | — | — | ✓ | — | — |
| View review history | ✓ | — | ✓ | — | ✓ | — |
| Administer access and approved reference data | — | — | — | — | — | ✓ |

The Commercial Manager may close and reopen scoped contracts and appoint internal project users. The Commercial Manager may serve as a designated approver when the authority matrix permits it. There is no approval override in MVP. Project roles may only access commercial information for their assigned projects. Auditors can see assigned projects across the portfolio through explicit scope grants. Exports sit in the conditional backlog.

### Workflows

#### Contract baseline and closure

| Step | Actor or event | Candidate result and exception path |
|---|---|---|
| 1. Register | Contract administrator records the owner or client agreement under an authorized project. | Draft. Missing mandatory fields or ambiguity in the original value is resolved before submission according to policy. |
| 2. Submit | An authorized contract administrator submits the baseline and required evidence under D05. | In review. The approved authority matrix determines the route for the submitted revision. Incomplete submissions stay in draft. |
| 3. Decide | A designated approver of the operating general contractor acts under D05. | Internally approved, returned for revision, or rejected. A returned record is revised and resubmitted. Reuse of a rejected record requires a business decision. |
| 4. Record execution | Authorized staff record signed evidence and the agreed dates. | Executed when evidence is accepted before the project-local effective date. Active automatically when that date begins, or at evidence acceptance if it has already arrived. BR05. |
| 5. Close | The scoped Commercial Manager reviews outstanding obligations, pending variations and open payment references under BR09, and acknowledges any open payment references. | Close when the checks pass. A blocker leaves the lifecycle state unchanged. Reopen or correct only under D11. |

#### Variation, obligation and payment reference

| Workflow | Candidate sequence | Exception path |
|---|---|---|
| Variation | Draft with impact and supporting evidence → submit revision → route by authority → record internal approval → the owner or client gives approval under the agreement → an authorized contract administrator records the evidence → apply approved value impact. Schedule changes follow the date rule agreed under D06. | Return to revise. Preserve rejected outcomes. Supersede or reverse an effective change using the approved corrective process. |
| Obligation | Record the required source reference and due date → assign owner → monitor open or overdue status → record completion evidence. | Apply an authorized reassignment or extension and retain the old date and reason if policy requires it. |
| Payment reference | Create a contract-linked reference → record the externally reported status → authorized Finance staff update the status when supporting information arrives, including for existing references on closed contracts. | Resolve duplicate or disputed references with the designated source owner and retain the original event according to BR10. |

### Business exception tests

| ID | Scenario | Proposed expected result |
|---|---|---|
| EX01 | Execution evidence is missing, accepted before the effective date, or accepted on or after it | Missing evidence prevents activation. Early acceptance keeps the contract Executed until the effective date begins in the project time zone. Acceptance on or after that date activates the contract immediately. Preserve the effective date and record the actual activation time. |
| EX02 | Duplicate legacy contract reference with conflicting details | The candidate import or entry is flagged for review. The existing record stays intact pending the approved resolution. |
| EX03 | Reviewer is the submitter, has expired delegation, or has the right project and tier but lacks authority under the operating general contractor's matrix | Deny the decision. The revision remains pending and the contract value stays unchanged. |
| EX04 | Two reviewers act on the same pending revision | The approved workflow determines the result. For a single-decision step, a stale decision cannot replace the first accepted decision. |
| EX05 | Contract scope is revoked while a user has a document link or, if F11 is approved, access to an export | Further protected retrieval or actions follow the revocation policy. A new retrieval grants zero unauthorized data. |
| EX06 | Variation is internally approved only, time-only, backdated, or superseded | An internal-only approval leaves value unchanged. Value and dates reconcile at the test date. Apply each authorized change once and preserve the evidence trail. |
| EX07 | Approval, document upload or import is interrupted and retried | The system reports the action outcome. Retry creates zero duplicate records or effects and exposes zero partial files. |
| EX08 | Closure requested with pending variations, outstanding obligations or open payment references | Pending variations and outstanding obligations block closure. When those checks pass, closure succeeds if there are no open payment references or the Commercial Manager acknowledges every open reference. An unacknowledged open reference blocks closure. Closure leaves payment statuses unchanged. |
| EX09 | Status update arrives for a duplicate or mismatched payment reference | Follow the approved match and correction policy. The status of an unrelated contract remains unchanged. |
| EX10 | An archived agreement must be retrieved during its retention window | Authorized staff retrieve the applicable signed evidence and decision history. Handling after expiry or under hold follows D11. |
