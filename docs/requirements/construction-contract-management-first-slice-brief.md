# Construction Contract Management
## First slice for architect review

Use the v0.3 requirements draft to design a first runnable demonstration of the main contract register. The internal enterprise tool serves authorized project owner, general contractor, and subcontractor staff. Confirm pilot participants and access rules separately from this synthetic demonstration. Record business approval of the baseline before treating it as signed off.

### Demonstration goal

An internal contract administrator signs in, opens an assigned project, creates a draft fixed-price main contract for an owner or client, and finds it again by reference. A second staff account with access to a different project cannot see it. The same record can be viewed in English, Simplified Chinese and Arabic.

### Scope and traceability

| Area | First-slice outcome | Requirements |
|---|---|---|
| Internal access | Named demonstration accounts and explicit project membership. Enforce role and project scope on register operations and details. | F02, FR03 and NFR01 as applicable to register access |
| Contract register | Show seeded project and counterparty records. Create a contract draft, list and filter the register, and open contract details. Capture reference, counterparty, responsible owner, fixed-price amount, currency and explicit tax basis. Use the region and time zone recorded for the project. | F01, FR01, FR02, BR01 and D02/D07/D10 |
| Regional experience | Seed a fictitious US, China and Saudi project. Display the same workflow in en-US, zh-CN and ar-SA, with right-to-left layout for Arabic. Locale changes presentation while record values stay intact. | F20, FR14 and BR12 |
| Runtime | Demonstrate from a browser against a Linux Docker deployment with synthetic data. | D12 and the slice-specific portion of NFR08 |

### Demonstration checks

| Check | Expected result |
|---|---|
| Save and find | Save a draft for an assigned project. Find it by exact reference and check that project, counterparty, owner, currency and tax basis match the input. Reload and retrieve the same draft. |
| Validate input | Try a duplicate reference in the same project and a draft with a missing required field. Both actions identify the problem and create zero additional records. |
| Check user scope | Compare register results and counts for users assigned to different projects. Directly opening an unassigned project's record is denied and returns no protected details. |
| Verify localization | Complete the register path in all three locales. Check Arabic layout and a mixed-direction contract reference. Verify USD, CNY and SAR labels in fixture records. Switch UI language and verify the underlying currency, amount and project dates remain intact. |
| Run on Linux | Start the demonstration in Docker, use it from a browser, and restart the service. Verify a saved draft is still retrievable. |

Document upload, signing and execution, approval decisions, variations, obligations and progress-payment tracking follow in later slices. The register demo uses a draft status and synthetic accounts and commercial data.

### Decisions by stage

| Stage | Inputs |
|---|---|
| Architecture and first demonstration | The architect selects the technical design and records it for review. Use the v0.3 requirements and synthetic project, user and contract data. |
| Before live approval routing | The business supplies actual currency-specific authority thresholds, named approvers, and contract-specific approval evidence. |
| Before a real-data pilot | The responsible owners approve user assignments, sample contracts, hosting and backup arrangements, and applicable evidence retention and regional data-handling policies. |

The architect should return the proposed technical design, the first-slice boundary and an acceptance checklist mapped to the checks above. After implementation, use the running demonstration and the recorded test outcomes for slice review.

### Requirements baseline

- [construction-contract-management-prd.md](construction-contract-management-prd.md)
- [construction-contract-management-srs.md](construction-contract-management-srs.md)
- [construction-contract-management-business-rules.md](construction-contract-management-business-rules.md)
- [construction-contract-management-prioritized-features.md](construction-contract-management-prioritized-features.md)
