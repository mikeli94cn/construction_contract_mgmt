# Construction Contract Management System
## Business rules and workflows

**Version 0.3 · Draft for business review**

The internal enterprise tool serves authorized project owner, general contractor, and subcontractor staff. The proposed pilot focuses on awarded main contracts. Progress payments are represented by status and reference. The user confirmed amount- or authority-threshold routing for internal approvals and recorded owner or client approval as the trigger for variation value changes. The proposed pilot uses one operating legal entity and scoped enterprise access. Actual authority assignments, applicable contract conditions and retention schedules are production inputs. Decision IDs refer to the PRD.

### Rules

| ID | Proposed rule | Exceptions and decisions |
|---|---|---|
| BR01 | Each contract has a stable identity and a business reference unique within its project. Manual entry from a verified source is the default. | Compare the signed original and approved reference before resolving duplicates. Initial data entry for existing signed contracts requires Commercial Manager verification and recorded provenance. D02/D10. |
| BR02 | Access depends on the permitted business action, project scope and any record sensitivity restriction. A role grant and applicable project scope are both required in the candidate model. | Determine whether cross-project, delegated, temporary or field-level access is needed. Apply the approved scope to attachments, data exports and administration. D05/D09. |
| BR03 | A decision is tied to the submitted revision and its evidence. Material edits after submission require withdrawal or return and a fresh review of the changed revision. Approved and executed evidence is preserved. | Agree material fields, clerical correction policy and how replacement documents are authorized. Prevent two concurrent reviewers from silently replacing evidence on a submitted revision. D04/D05/D11. |
| BR04 | Use two tiers keyed by record type and currency. At or below the threshold routes to the lower tier, above routes to the higher tier. Use original signed or proposed baseline amount for the contract and absolute delta for a variation, including zero for time-only. One independent approver is required. | Executive sponsor sets thresholds and named authority. Missing or ambiguous configuration blocks decision. An unavailable reviewer can be replaced by an authorized same-tier reassignment with a reason. Returned and rejected decisions require a reason. D05. |
| BR05 | Internal approval, evidence of execution and active status represent distinct steps in the candidate lifecycle. Activation requires the confirmed evidence and effective-date conditions. | Agree handling of late uploads, future-effective contracts, corrections to signatures, and imported contracts already in force. D04/D05/D10. |
| BR06 | After required internal review, a contract administrator records owner or client approval evidence accepted under the governing contract. Recording it updates current value once. Match the evidence to the same contract and variation and capture the approval date separately from recording time. | Record authorized negative and time-only changes. Record the agreed revised date when the evidence authorizes time impact. Unresolved scope, partial approvals or retrospective adjustments route to commercial review. Enter only the documented approved scope through a separately reviewed corrected revision or reversing variation. D06. |
| BR07 | For fixed lump sum, current value equals the signed baseline plus deltas with recorded owner or client approval. Use one currency and one explicit tax basis throughout each contract. Input values have two decimal places and totals are reported separately by currency. | Reject a mismatched currency or basis. Finance resolves inconsistencies against approved evidence. Tax computation and FX conversion are deferred. D07. |
| BR08 | Record the contract source clause or approved instruction, responsible owner and explicit due date. An open date-only obligation becomes overdue at the start of the next project-local day. Use manually verified dates for any holiday or extension adjustment required by the signed agreement. | Record reassignment and changes to deadline with an actor and reason. A completed obligation is excluded from the current overdue list. D04/D08. |
| BR09 | The Commercial Manager closes the record after pending variations and outstanding obligations are resolved. Show open payment references and require acknowledgement. Closure is an administrative record. Closing a record leaves its evidence available for authorized retrieval. | A scoped Commercial Manager can reopen with a reason. Preserve signed evidence and history. Honor any hold designated by the business. Automated disposition is deferred. D11. |
| BR10 | Governed actions record the actor, action, target, revision and time. Decisions and corrections retain reasons when required. A duplicate request for the same business action has one effect. | Confirm which reads, exports and administrative changes are audited, which users can inspect the history and how audit data is retained. D09/D11/D13. |
| BR11 | Finance tracks the external payment application or certificate reference and current status within the contract and source. Candidate states are Reported submitted, Under review, Certified, Paid and Returned. Capture the matching external evidence for Certified or the finance source for Paid. | Status describes reported progress. Allow return and subsequent resubmission, preserving status history. A conflicting reference or status is resolved with Finance and the source owner before correction. D03. |
| BR12 | Keep project region, governing jurisdiction, project time zone, contract currency and UI language independent. User locale controls display and Arabic uses right-to-left layout. | Preserve originals and use the entered contractual date. A language switch leaves currency, amounts, source documents and record dates unchanged. D04/D07. |

### MVP authority matrix

Business actions require project scope. The candidate matrix describes job roles. Approve role assignments, contract visibility and commercial data access for each participating organization under D09 before granting cross-organization access. A check mark grants the proposed role permission. The approver column includes distinct authority assignments. The Commercial Manager administers business exceptions within those grants.

| Action | Contract admin | Project staff | Approver | Finance | Auditor | System admin |
|---|---|---|---|---|---|---|
| View scoped contract records | ✓ | ✓ | ✓ | ✓ | ✓ | — |
| Create or edit contract and variation drafts | ✓ | — | — | — | — | — |
| Submit contract or variation | ✓ | — | — | — | — | — |
| Review and record a decision | — | — | ✓ | — | — | — |
| Record execution evidence | ✓ | — | — | — | — | — |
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
| 2. Submit | Administrator submits the baseline and required evidence. | In review. The approved authority matrix determines the route for the submitted revision. Incomplete submissions stay in draft. |
| 3. Decide | Authorized approver acts under D05. | Internally approved, returned for revision, or rejected. A returned record is revised and resubmitted. Reuse of a rejected record requires a business decision. |
| 4. Record execution | Authorized staff record signed evidence and the agreed dates. | Executed or active according to the date policy. Evidence arriving after the effective date and future-effective agreements require confirmed handling. |
| 5. Close | Authorized business user checks unresolved items and records any required reason. | Closed if checks pass. Otherwise the lifecycle state stays unchanged. Reopen or correct only under the approved D11 procedure. |

#### Variation, obligation and payment reference

| Workflow | Candidate sequence | Exception path |
|---|---|---|
| Variation | Draft with impact and supporting evidence → submit revision → route by authority → record internal outcome → record owner or client approval → apply approved value impact. Schedule changes follow the date rule agreed under D06. | Return to revise. Preserve rejected outcomes. Supersede or reverse an effective change using the approved corrective process. |
| Obligation | Record source and due date → assign owner → monitor open or overdue status → record completion evidence. | Apply an authorized reassignment or extension and retain the old date and reason if policy requires it. |
| Payment reference | Create a contract-linked reference → record the externally reported status → update the status when authorized information arrives. | Resolve duplicate or disputed references with the designated source owner and retain the original event according to BR10. |

### Business exception tests

| ID | Scenario | Proposed expected result |
|---|---|---|
| EX01 | Missing signed document or future effective date | Activation follows the confirmed evidence and date policy. A blocked action identifies the unmet condition. |
| EX02 | Duplicate legacy contract reference with conflicting details | The candidate import or entry is flagged for review. The existing record stays intact pending the approved resolution. |
| EX03 | Approver submits their own item or has a delegation that expired | At decision time, follow the approved authority rules. A denied attempt produces zero change to the business outcome. |
| EX04 | Two reviewers act on the same pending revision | The approved workflow determines the result. For a single-decision step, a stale decision cannot replace the first accepted decision. |
| EX05 | Contract scope is revoked while a user has a document link or export open | Further protected retrieval or actions follow the revocation policy. A new retrieval grants zero unauthorized data. |
| EX06 | Variation is internally approved only, time-only, backdated, or superseded | An internal-only approval leaves value unchanged. Value and dates reconcile at the test date. Apply each authorized change once and preserve the evidence trail. |
| EX07 | Approval, document upload or import is interrupted and retried | The system reports the action outcome. Retry creates zero duplicate records or effects and exposes zero partial files. |
| EX08 | Closure requested with unresolved changes, obligations or payment references | Only items on the approved blocking list affect closure. An authorized exception, if allowed, has a recorded decision and reason. |
| EX09 | Status update arrives for a duplicate or mismatched payment reference | Follow the approved match and correction policy. The status of an unrelated contract remains unchanged. |
| EX10 | An archived agreement must be retrieved during its retention window | Authorized staff retrieve the applicable signed evidence and decision history. Handling after expiry or under hold follows D11. |
