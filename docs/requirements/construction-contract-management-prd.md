# Construction Contract Management System
## Product requirements document

**Version 0.3 · Draft for business review · December 8, 2026**

The internal enterprise tool serves authorized project owner, general contractor, and subcontractor staff. It provides controlled access to construction contract records, signed documents, contractual changes, key dates, and progress-payment references and statuses. This draft is for business validation. Once approved, the four documents form the requirements baseline for the software architect.

### Evidence and decision status

| Status | Meaning |
|---|---|
| Confirmed | The product serves project owner, general contractor, and subcontractor staff in a controlled enterprise workspace. Progress payments are limited to reference and status tracking. MVP internal approvals route by amount or authority threshold. A variation affects current contract value after owner or client approval is recorded. Project regions include the United States, China and Saudi Arabia. The UI supports English, Simplified Chinese and Arabic. Deployment is Linux with Docker. |
| MVP defaults | Awarded main contracts are the proposed pilot contract scope. The first pilot account boundary is confirmed in D01 and D09. The other MVP defaults remain subject to review. |
| Production inputs | The business owner supplies the named approvers and thresholds, contract-specific authority and deadlines, and applicable data-handling and retention policy before live use. |

### Target users and business objectives

| Candidate user | Job to be done |
|---|---|
| Contract administrator or commercial team member | Register contracts, locate the correct agreement, record changes, and prepare reviews. |
| Project manager or project engineer | Find project contracts, see open obligations, and provide evidence for a change. |
| Designated approver | Review the submitted revision and record a decision under delegated authority. |
| Finance or quantity surveying staff | See approved commercial changes and reconcile them with external financial records if access is approved. |
| Management or auditor | Understand portfolio status and reconstruct who reviewed, approved, or corrected a record. |
| System administrator | Manage user access and maintain agreed reference data. |

The proposed business process owner is the Head of Contracts or Commercial Manager. That role owns the workflow, register quality and business acceptance. The finance lead owns verification of payment statuses. An executive sponsor approves the authority matrix, and IT operates the service. One person may hold multiple roles subject to separation of duties. Name the actual people before the pilot. The first pilot grants accounts only to authorized staff of the operating general contractor. Project owner and subcontractor organizations may appear as project or contract parties. Their staff accounts are deferred. See D01 and D09.

| Objective | Proposed pilot measure | Proposed success threshold |
|---|---|---|
| Make contract evidence easy to find | Time authorized staff retrieving the active signed agreement from 10 representative pilot contracts. | Median at or below 2 minutes. |
| Establish a complete register | Divide complete active pilot records by the list of active contracts independently supplied by the business owner. | At least 95% at pilot exit. Completeness is defined by approved mandatory data and evidence. |
| Show the commercial impact of contract changes | Compare reported current contract values against 10 expected results including increases, decreases and pending changes. | All 10 reconcile under the approved calculation policy. |
| Make review decisions traceable | Sample 10 governed decisions, including returned or rejected cases where present. | All show the actor, outcome, time and reviewed revision. |

Targets and sample sizes are proposals. If the pilot population is smaller than a proposed sample, review the full population and agree the release threshold before testing.

### Product boundary

| Area | Proposed MVP | Proposed future scope or external responsibility |
|---|---|---|
| Project and contract register | Awarded main contracts with owners or clients, with fixed-price lump-sum valuation. Register after award, either before execution or as a verified signed record. | Subcontract administration is a future candidate. Project scheduling, project controls, cost planning, tendering and supplier selection stay with their existing processes unless separately commissioned. |
| Contract documents | Versioned documents, signed baseline evidence, controlled retrieval and history. | Document authoring, template libraries, e-signatures and external collaboration are future candidates. Signing occurs through the approved external process in the proposed MVP. |
| Contract approval and change control | Threshold-based internal approval routing, recorded execution, variations with owner or client approval recorded before value changes, and administrative closure. | Advanced delegation, portfolio roll-ups and formal claims or dispute case management are future candidates. |
| Obligations and reporting | Assigned milestones, explicit due dates, overdue view, scoped register and change summaries. | Automated reminder delivery, external reporting feeds and advanced dashboards are conditional or later. |
| Progress claims and payments | Confirmed scope is progress-payment status and reference tracking. Finance maintains the source reference and status. | Application preparation, valuation, certification, invoice posting and disbursement belong to external processes or a separately approved release. |
| Existing records | Enter a small pilot register manually from a verified spreadsheet and signed documents, then reconcile against the source list. | Bulk migration depends on source quality, volume and D10. |

**Pilot journey.** An administrator creates a contract under an authorized project and submits its baseline for review. An approver makes a decision on that revision. Authorized staff record execution evidence, assign key dates, and log a later variation. Once authorized staff record the owner or client approval of the variation, the contract value reflects its approved impact and reviewers can trace the original value, evidence and decision. Authorized staff can also see the recorded external progress-payment reference and status.

### Regional scope and operating defaults

| Project region | Default UI profile | Default currency | Project time zone |
|---|---|---|---|
| United States | English (United States), en-US | USD | Select the project location time zone, including daylight saving where applicable. |
| China | Simplified Chinese (China), zh-CN | CNY | Asia/Shanghai |
| Saudi Arabia | Arabic (Saudi Arabia), ar-SA, right-to-left layout | SAR | Asia/Riyadh |

Users can choose any supported UI language independently of project region. Record governing jurisdiction separately from region, including state or province where relevant. Capture the governing contract form, signed document language and actual contractual currency. Use Gregorian calendar dates for the MVP interface and reporting. Preserve the original text and files, including any dates or wording in a different calendar or language. The pilot serves one general-contractor legal entity and may include projects in all three regions. D04 governs readiness for each live deployment.

### Decisions and MVP defaults

| ID | Decision or MVP default | Production input or verification |
|---|---|---|
| D01 | Owner decision for review finding 1 (December 9, 2026). The first pilot serves authorized staff of one operating general contractor. Project owners and subcontractors may be recorded as parties. Commercial Manager or Head of Contracts owns the business process and acceptance. | Identify the operating entity and name the process owner, executive sponsor, finance lead and IT support owner. |
| D02 | Awarded main contracts are the proposed initial contract scope. Use fixed-price lump sum in MVP. Begin at award or verified signed registration. After required execution evidence is accepted, the contract becomes Active automatically when the effective date begins in the project time zone, or immediately on evidence acceptance if that date has already arrived. | Validate against sample agreements. Unit-rate remeasurement, cost-plus, and time and materials move to later releases. |
| D03 | Confirmed tracking only. Use the external application or certificate reference, source, and status. Finance maintains Reported submitted, Under review, Certified, Paid or Returned, as evidenced by the source. Authorized, project-scoped Finance staff may update existing references after contract closure under the same status and evidence rules. | Provide sample references. Use owner or certifier evidence for certification and the finance record for Paid. |
| D04 | Confirmed US, China and Saudi Arabia with English, Simplified Chinese and Arabic. Record applicable form, language, jurisdiction, governing document and project time zone. | The responsible owner validates real contracts, notice duties, data handling, hosting, and operating requirements before live regional use. Contract-form examples inform discovery. |
| D05 | The operating general contractor owns internal review for pilot baselines and variations. A project-scoped contract administrator from that entity submits the revision. The decision requires an independent, designated approver from that entity whose authority covers the project, record type, currency and amount. Use two authority tiers and route the exact threshold to the lower tier. | Executive sponsor approves actual thresholds, named authorities and replacements. Unconfigured routes stay blocked. |
| D06 | The owner or client gives approval through the process required by the governing agreement. After internal approval, an authorized, project-scoped contract administrator from the operating general contractor records the evidence. The submitting administrator may record it if authorized. Recording matching evidence applies the approved delta once. | Confirm authority and required signatures from the agreement. Use a signed change order or other evidence accepted under the agreement. Preserve the approval date separately from the recording date. |
| D07 | One contract currency per record from USD, CNY or SAR. Record the signed value and its explicit inclusive or exclusive tax basis. Use the same basis for all variations. | No tax calculation or FX conversion in MVP. Validate representative baseline and variation values per currency. |
| D08 | Require an accountable owner, an explicit due date and a traceable reference to a governing contract clause or a documented instruction approved under that contract. Use project-local calendar dates and an overdue view. | Commercial team validates the source reference, holiday adjustments and extensions before entry. Automated reminders are later. |
| D09 | Provision named pilot accounts only to authorized staff of the operating general contractor. Party records confer no access. For pilot register viewing, authorized staff with an explicit project assignment and contract-view permission can see all contract records and baseline prices for that project. The pilot has no per-contract visibility exceptions or price masking for those viewers. Documents, editing and other actions require their applicable project scope and role permissions. Separate system administration from business authority. Auditors see assigned projects only. | Confirm named user assignments before live use. A future shared-access release requires approval of participating organizations and their contract visibility, commercial data sharing, document access and permitted actions, with same-project acceptance tests. |
| D10 | Start with verified manual entry and original documents. Assign stable identity and require a unique contract reference per project. | Reconcile every pilot source row. Resolve duplicates explicitly with the commercial team. |
| D11 | The Commercial Manager closes after pending variations and outstanding obligations are resolved and all open payment references displayed at closure are acknowledged. Reported submitted, Under review, Certified and Returned are open. Paid requires no acknowledgement. The closure action preserves payment statuses and authorized visibility of the references. Later Finance status updates under D03 leave the contract Closed. | Manager records reason to reopen. Keep signed evidence, audit and holds under business policy. No automatic disposal in MVP. |
| D12 | Confirmed Linux with Docker. Use a small internal browser deployment with named enterprise accounts and manual evidence exchange. | IT chooses Linux host, access route, DNS, storage and backup environment. External integrations and federated identity are later. |
| D13 | Small pilot with 1,000 contracts, 10 concurrent active users and PDF documents up to 25 MB each as design targets. | Check browser coverage, p95 response, backup and recovery targets in the SRS. Validate against representative files. |
| D14 | MVP reports are a scoped contract register, variation log, overdue obligation list and a progress-payment status view under F07 and FR09. The payment view shows the contract, reference and current status, including references on closed contracts within the user's access scope. Register export requires separate F11 approval. | Commercial Manager signs off on representative pilot evidence and confirms accurate totals grouped by currency. |

### Approval and architect handoff

Use v0.3 as the requirements draft for ARC-01 (GLM 5.4). Use the confirmed pilot account boundary in D01 and D09. Confirm the remaining contract scope and business rules before baselining the design. Before production, the Commercial Manager and executive sponsor supply the signed authority matrix and representative contracts, and the responsible legal and operations owners confirm data handling, storage location and retention for the live rollout. Review the four documents as a package and record sign-off and any deferred decision under its ID. Validate a representative contract, variation, obligation and payment reference in each regional profile.

### References for the defaults

- The AIA change-order example captures both sum and time adjustments, and the separate payment form distinguishes application, certification and payment. These informed the separate variation and payment-status workflows. [AIA G701 instructions](https://acdoperations.zendesk.com/hc/en-us/articles/1500009322061-Instructions-G701-2017-Change-Order) · [AIA G702 instructions](https://help.aiacontracts.com/hc/en-us/articles/1500009308242-instructions-g702-1992-application-and-certificate-for-payment)
- The China construction model includes agreement, general clauses and special clauses. Saudi Arabia's Ministry of Finance publishes a model for general construction in its contracts collection. FIDIC provides a model for employer-designed works. Use these as discovery references where relevant and apply the actual signed form and particular conditions. [China GF-2017-0201](https://htsfwb.samr.gov.cn/View?id=c0fa2c9d-bc5a-4a76-88f2-2813afc31bf8) · [Saudi Ministry of Finance models](https://www.mof.gov.sa/ar/contracts-projects) · [FIDIC Red Book](https://www.fidic.org/books/construction-contract-2nd-ed-2017-red-book?id=1654)
- Fixed-price treatment is a recognized contract approach. Lump sum is selected here for pilot simplicity. [Acquisition.gov FAR fixed-price description](https://www.acquisition.gov/far/16.202-1)
- W3C guidance informs Arabic layout and mixed-direction rendering. OWASP ASVS is the verification reference for selected web access and audit controls. [W3C right-to-left guidance](https://www.w3.org/International/questions/qa-html-dir.en) · [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
