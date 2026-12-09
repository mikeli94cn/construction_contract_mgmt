# Construction Contract Management System
## Prioritized feature list

**Version 0.3 · Draft for business review**

The internal enterprise tool serves authorized project owner, general contractor, and subcontractor staff. The proposed pilot covers awarded main contracts and includes progress-payment reference and status tracking. Internal approvals route by amount or authority threshold. Variation value changes follow recorded owner or client approval. Pilot accounts are limited to authorized staff of one operating general contractor. The pilot covers the US, China and Saudi Arabia and runs on Linux with Docker. Rankings are proposed for delivery planning. P0 is a candidate MVP requirement. P1 is conditional and enters the MVP only by explicit decision. P2 is a future candidate.

### Candidate MVP

| Rank | Feature | Outcome and proposed slice | Dependencies and sign-off |
|---|---|---|---|
| P0.1 · F02 | Scoped access and decision history | Verify that only authorized staff of the operating general contractor can use the pilot. Enforce project and role permissions and verify the same-project and different-project cases. Apply auditing to governed events as each slice is added. | D01/D05/D09/D11. FR03/FR11, NFR01. |
| P0.2 · F01 | Main contract register and search | Register an owner or client agreement, its project and counterparties, and find it by the agreed filters. | F02, D02/D04/D07/D10. FR01/FR02. |
| P0.3 · F03 | Document versions and signed evidence | Retrieve the signed baseline and each document revision used in review. | F01/F02, D04/D13. FR04. |
| P0.4 · F04 | Threshold-based baseline review and execution | Demonstrate routing below, at and above the threshold under the operating general contractor's matrix, denial of a reviewer without authority for the submission, a return and resubmission, signed evidence retrieval, and automatic activation with early and late evidence. | F02/F03, D02/D04/D05/D10. FR05/FR06. |
| P0.5 · F05 | Variation register and commercial effect | Show that internal approval preserves current value and that an authorized contract administrator recording matching owner or client approval evidence applies the approved delta once. | F04, D05–D07. FR07. |
| P0.6 · F06 | Obligations and due dates | Require a contract clause or approved instruction reference when creating an obligation. Verify outstanding, overdue and completed views. | F01/F02, D04/D08. FR08. |
| P0.7 · F10 | Progress-payment references and status | Link external progress-payment references to main contracts and record status updates. | F01/F02, D03. FR13. |
| P0.8 · F07 | Operational views | Review the scoped contract register, variation log, overdue obligation list and progress-payment status view. Use payment references and statuses tracked under F10. Register export follows the separate F11 decision. | F01/F05/F06/F10, D09/D14. FR09. |
| P0.9 · F08 | Closure and historical retrieval | Use tracked payment references to verify when acknowledgement is required. Demonstrate contract closure and access to history. | F04/F05/F06/F10, D11. FR10 and FR13. |
| P0.10 · F09 | Pilot data and release verification | Reconcile a representative set of contracts, demonstrate recovery, and collect business acceptance evidence. Start data sampling early and finish this slice before launch. | D10–D14. FR12 and approved NFRs. |
| P0.11 · F20 | Regional profiles and language support | Deliver English, Simplified Chinese and Arabic for all MVP workflows, Arabic right-to-left layout, local formatting and USD/CNY/SAR precision. Begin in the first slice and verify each subsequent slice in all locales. | D04/D07/D13. FR14, NFR09, BR12. |

### Conditional and future scope

| Priority | Feature | Trigger |
|---|---|---|
| P1 · F11 | Register export | Explicit approval for the release, with a named recipient, approved fields and filters, and a justified use case. Apply FR09 export acceptance criteria when approved. D09/D14. |
| P1 · F12 | Automated deadline reminders | A confirmed need beyond the due-date view, with delivery channel, calendar, timing and escalation ownership. D04/D08. |
| P1 · F13 | Bulk import | Pilot volume or time constraints justify an import, with agreed field mapping, duplicate resolution and reconciliation. D10/D13. |
| P2 · F14 | Progress-payment application, valuation, retention and certification | Business approval of a separate commercial workflow, authority policy and finance boundary. D03/D07. |
| P2 · F15 | Subcontracts and links to main contracts | Business approval for downstream commitments, separate permissions and any back-to-back change or notice rules. D01/D02. |
| P2 · F16 | Counterparty portal and e-signature | Approved external identity, visibility, signing evidence and operating process. D04/D09/D12. |
| P2 · F17 | Formal notices, claims and disputes | Confirmed forms, notice processes, dispute ownership and evidence policies. D04/D11. Promote any essential day-one obligation explicitly. |
| P2 · F18 | Accounting, procurement or project system integration | Confirmed external systems, data owners, reconciliation rules and acceptable failure behavior. D03/D12. |
| P2 · F19 | Portfolio analytics and complex commercial rules | A demonstrated need for multi-entity reporting, cross-currency aggregation, unit-rate or cost-plus valuation, and approval policies beyond the MVP threshold matrix. D01/D02/D05/D07/D14. |

### Release sequence

Run a walkthrough with an awarded lump-sum main contract first. Establish the project locale, currency and time-zone fields during the register slice. Validate actual authority thresholds and acceptable approval evidence before activating the live approval workflow. Verify the same paths in all three locales on Linux with Docker. Deliver the register and signed baseline before variation calculations. Progress-payment tracking and obligation tracking can proceed once the register and access policies are validated. Use the representative data set for end-to-end acceptance alongside permission, audit and recovery checks. Release business scope by approved requirement ID and record changes to priority with the business owner.
