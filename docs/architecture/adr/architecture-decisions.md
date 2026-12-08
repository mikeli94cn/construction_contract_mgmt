# Architecture Decisions and Approval

**Version 0.2 · Complete for architecture review**

The design uses the confirmed scope and delegated MVP defaults in requirements v0.2. Use synthetic data for the first demonstration. Actual authorities, governing agreements, workflow owners, hosting and retention are live-pilot inputs. [Requirements decisions](../../requirements/construction-contract-management-prd.md#decisions-and-mvp-defaults) · [First-slice brief](../../requirements/construction-contract-management-first-slice-brief.md)

## Baseline decisions and verification

| ID | Design baseline | Live input or verification |
|---|---|---|
| D01 | One general-contractor entity. Commercial Manager or Head of Contracts owns business acceptance. | Name the process owner, executive sponsor, finance lead and IT support owner. |
| D02 | Awarded fixed-price main contracts, ordinary draft or verified signed intake. One owner/client counterparty per contract in the MVP. | Confirm the field set and party model on representative signed agreements. |
| D03 | Application or certificate reference per source and contract. Finance records the five reported statuses, using matching certification and finance source references. | Finance approves sample sources, transitions and correction evidence per region. |
| D04 | US, China and Saudi Arabia. Project region, jurisdiction and zone, contract form and signed language, Gregorian presentation and three selectable UI locales. | Regional owners verify actual terms, official notice needs, records location, backup location and cross-region access. |
| D05 | Two tiers by kind and currency, exact threshold in the lower tier. One independent named reviewer, same-tier reassignment with reason. | Executive sponsor approves threshold entries and scoped primary and replacement rosters. |
| D06 | Apply exact internally reviewed delta after recording accepted owner or client evidence. Record approved date separately. Use approved revised date for time impact. | Commercial Manager confirms allowed proof, authorized signers and any corrective or backdated treatment. |
| D07 | USD, CNY or SAR, two decimals, one explicit tax basis per contract. Group totals by currency and keep tax bases distinct. | Finance reconciles baseline and change examples in all three currencies and confirms the source tax basis. |
| D08 | Record an explicit due date from source clause or approved instruction. Overdue begins on the next local day. Track reason for date/owner change. | Validate actual due dates, evidence requirements and holiday adjustments against contract terms. |
| D09 | Named local users, project-scoped grants, separate system administration and approval authority. Commercial Manager appoints ordinary scoped roles. Common commercial visibility is a synthetic-data default. | Confirm roster, segregation, auditor project coverage, access owner for each project and same-project commercial visibility. |
| D10 | Verified manual entry, project-unique reference and signed legacy provenance recorded separately from approvals. | Business supplies verified source inventory, signed originals, provenance and duplicate resolution. |
| D11 | Commercial Manager closes when variations and obligations are resolved. Open payment references require acknowledgement. Reopen with reason. Retain closed evidence, audit and recorded holds. | Records and legal owners approve retention, hold and regional evidence access policy. Automated disposal is deferred. |
| D12 | Linux Docker, private browser access, named local accounts and manual evidence exchange. | IT approves host, ingress, DNS, enrollment, scanner and backup operations. |
| D13 | 1,000 contracts, 10 concurrent users, PDF 25 MB, Chrome and Edge desktop, and the v0.2 pilot operating targets. | Verify host sizing, representative file mix, availability, storage and recovery in S12. |
| D14 | Scoped register, variation log, overdue obligations and payment status views. Exports are conditional. | Confirm pilot report samples and release thresholds with the business owner. |

## Design decisions to review

- Use a PostgreSQL `bytea` content table and one transactional backup boundary for metadata, immutable evidence and decisions. Interpret 25 MB as 25,000,000 bytes. Verify storage and restore with representative files.
- Configure one primary and named eligible replacements per project, person, tier, kind and currency. Sponsor-approved threshold publication is independent of project roster administration. A configured route without an eligible primary creates a pending unassigned review so the Commercial Manager can reassign it. A missing threshold or roster blocks submission.
- Use a verified legacy intake command that preserves source provenance and signed evidence, with ordinary activation checks. Legacy intake creates an execution event and a verification record. Historical approvals remain source evidence.
- Treat `PAID` as the only settled tracking status for closure. Compare exact open payment IDs and versions acknowledged by the manager. Version comparisons prevent a stale acknowledgement from confirming a newly changed set.
- Treat file retention and regional hosting as rollout decisions. Keep manual hold markers and restrict evidence disposal in the MVP. Each region requires an approved data location and applicable access and retention controls before live rollout.

## Production inputs and release gates

| Gate | Required evidence | Status |
|---|---|---|
| Architecture and coding | Review this package and authorize the synthetic S00–S02 demonstration. | Awaiting architecture approval |
| Synthetic demonstration | Record the five brief checks and verify localized register and project isolation on Linux Docker. | Pending implementation |
| First use of real data | Signed D09 same-project visibility decision and passing acceptance evidence for the approved policy. Complete before entering, importing, uploading or restoring any real contract data. | Pending business sign-off and verification |
| Live workflow | Signed authority policies, real named users, representative contracts and region approval. Record authority and business verification under D01–D11. | Production inputs pending |
| Pilot release | Approved hosting and data-handling arrangements, restored backup, reconciled pilot data, and signed business acceptance. | Pending pilot verification |

For production decisions record the agreed policy or document reference, named approver, date and any deferred scope impact. Maintain the approved requirement and acceptance evidence alongside the release. Conditional F11–F13 are implemented only if commissioned with a specific contract, permissions and acceptance cases. F14–F19 remain future candidates. [Feature priorities](../../requirements/construction-contract-management-prioritized-features.md)

### D09 commercial visibility sign-off

The Commercial Manager documents the proposed access matrix and the Project Owner signs it. Record an explicit yes or no on whether `PROJECT_STAFF` may see original and current values and variation deltas for every contract in an assigned project. For each scoped role, record the allowed commercial fields, any sensitive contract exceptions, and access to related documents, history and reports. Include any approved export and specify whether restricted records may appear in lists or counts. Record the approver, date, policy reference and applicable project scope. Status is **pending**. [BR02](../../requirements/construction-contract-management-business-rules.md#rules)

If the business requires restrictions, agree the affected designs and tests before implementing them. Close the gate only after verification against synthetic fixtures confirms the signed policy. [S12 acceptance](../../design/implementation-slices.md#same-project-commercial-access-acceptance)
