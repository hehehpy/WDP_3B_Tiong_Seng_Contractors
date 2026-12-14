# Project 3B — Procurement and Purchase Order Management

> **Reading guide:** Sections 1–5 explain the group problem and handoffs; Sections 6–12 define my individual Procurement workflows; Sections 13–16 contain verification, AI collaboration and outstanding decisions; Sections 17–18 conclude and identify sources. The detailed test matrix is expandable on GitHub.

## Quick navigation

| Part | Contents |
|---|---|
| A — Business context | [Project information](#1-project-and-submission-information) · [Business problem](#2-overall-business-problem-and-user-needs) · [Group solution and individual scope](#3-proposed-group-solution-and-individual-scope) · [Actors](#4-actors-and-access-boundaries) · [Group journey](#5-end-to-end-group-user-journey) |
| B — Individual specification | [Use case catalogue](#6-individual-use-case-catalogue) · [Detailed use cases](#7-detailed-individual-use-cases) · [Business rules](#8-business-rules-and-validation-matrix) · [Status lifecycle](#9-status-lifecycle-and-record-invariants) · [Individual journey](#10-detailed-individual-user-journey) · [Integration](#11-integration-contracts-and-handoffs) · [Demonstration data](#12-demonstration-dataset-and-calculation-checks) |
| C — Design evidence | [Traceability and tests](#13-requirement-to-wireframe-traceability-and-acceptance-tests) · [Design evidence and AI record](#14-ai-collaboration-design-refinement-and-supporting-evidence) · [Self-check and peer review](#15-self-check-and-peer-review) · [Limitations](#16-assumptions-open-decisions-and-limitations) |
| D — Conclusion | [Rubric alignment](#17-rubric-alignment-and-conclusion) · [Sources](#18-sources) |

---

## 1. Project and submission information

| Item | Details |
|---|---|
| Student | Tan Yi Xuan |
| Individual responsibility | Member 1 — Procurement / Purchase Order Management |
| Project | 3B — Automated Delivery Order (DO) Verification and Progress Claim Reconciliation |
| Client | Tiong Seng Contractors |
| Application | ConstructFlow |
| Core feature | Purchase Order Management |
| Additional feature | Real-Time Search and Advanced Filtering |
| Prototype basis | Procurement V3.1, supplied Full and Upgrade plugin package |
| Assessment | Week 9 Proposal Presentation |
| Shared prototype | [Integrated team Figma prototype](https://www.figma.com/proto/h4OK3DoSxOAJfukowXnRjL?node-id=0-1&t=b5yWNtxpU9yxntWk-6) |
| Document status | AI-assisted revised draft; student verification and peer review pending |

This individual use case places Procurement within the complete group solution while defining only Member 1's implementation responsibility in detail. Other modules are described as dependencies, not as individual achievements. Intended application behaviour and the current clickable prototype are distinguished throughout.


---

## 2. Overall business problem and user needs

### 2.1 Client context and evidence

Tiong Seng Contractors is a Singapore construction and civil engineering company. Its Project 3B challenge concerns the handling of material delivery orders, matching them against purchase orders and reconciling supplier invoices and progress claims.

According to the official Project 3B problem statement [S1], quantity surveyors and storekeepers spend 6–8 hours weekly entering and checking paper or photographed DOs against POs, and a further 2–3 days monthly matching deliveries to supplier invoices and claims. Approximately 2–3% of material claims contain errors discovered only at month-end. The consolidated problem statement [S2] identifies varied and sometimes handwritten delivery documents, separated DO/PO/claim records and manual reconciliation as underlying causes, creating risks of overpayment, underpayment and delayed certification.

These figures describe the client's reported problem, not measured results from ConstructFlow.

### 2.2 Group-level business needs

| ID | Business need and root cause | User problem / business consequence | Proposed group response | Expected value |
|---|---|---|---|---|
| BN-01 | Centralised and reliable reference data: PO, DO and claim records are separated [S2]. | Staff must locate information across files; inconsistent references can compromise verification. | Member 1 maintains structured POs; Members 2–4 reuse shared references. | Less repeated retrieval and fewer reference inconsistencies. |
| BN-02 | Efficient document digitisation: DO formats vary, including photos and handwritten details [S1–S2]. | Site staff and QS spend time transcribing and checking delivery information. | Member 2 extracts DO fields with human review; Member 1 supports standardised text-PDF PO import. | Reduced re-entry effort and more consistent structured records. |
| BN-03 | Earlier discrepancy detection: errors currently surface at month-end [S1–S2]. | Incorrect suppliers, materials or quantities may go unnoticed until reconciliation. | Member 3 compares DOs with eligible POs and flags discrepancies for review. | Earlier investigation and lower risk of unresolved mismatches. |
| BN-04 | Efficient monthly claim reconciliation: manual matching takes 2–3 days monthly [S1]. | QS must consolidate deliveries and supplier claims; incorrect amounts can delay certification. | Member 4 compares supplier claims against eligible verified deliveries and presents differences. | Faster reconciliation and clearer supporting evidence. |
| BN-05 | Controlled access and historical record integrity (proposed design need derived from shared records). | Unauthorised or accidental changes to referenced records could undermine downstream checks. | Member 5 manages access; all modules enforce record protection. | Accountability and preservation of verification and reconciliation history. |
| BN-06 | Efficient retrieval and operational visibility (proposed design need). | Users may need to locate an order or understand outstanding deliveries without reviewing every document. | Member 1 provides advanced PO search, filtering and read-only delivery progress. | Faster retrieval and more informed follow-up. |

BN-05 and BN-06 are design-derived needs, not additional client statistics or independently confirmed interview findings.

### 2.3 Overall project targets and how Procurement contributes

| Official target [S1] | Proposed measurement for the implemented application | Procurement contribution |
|---|---|---|
| At least 90% accuracy when extracting supplier, date, item, quantity and PO number from DO photos/scans | Compare extracted fields before correction against independently checked ground truth; missing fields count as errors. | Provides reliable PO reference fields for comparison. This is a DO extraction target, not a guaranteed PO parser accuracy. |
| Match DOs to POs and flag mismatches on the day of delivery | Compare delivery date and first mismatch-alert date on known discrepancy cases; record missing or late alerts. | Makes validated Open POs available and excludes Drafts from verification. |
| Monthly supplier reconciliation summary within minutes | Time the workflow for a representative month's supplier records, including review and correction. | Supplies stable PO references and preserves linked order history. |
| Reduce manual data entry by 70% | Compare comparable manual and system-assisted workflows, including review and correction; reduction = (baseline time − assisted time) / baseline time × 100%. Define the agreed data-entry metric with the team. | Reduces repeated PO entry through text-PDF import, structured records and reuse of reference data. |

These targets belong to the group project. No target is claimed as achieved by the Week 9 prototype.

## 3. Proposed group solution and individual scope

### 3.1 Integrated solution

ConstructFlow is a proposed shared web application that digitises delivery documentation, maintains structured purchase orders, compares deliveries against orders, supports discrepancy resolution and assists supplier progress claim reconciliation. Role-based access controls govern each user's permitted actions.

| Member / module | Input | Responsibility | Output / handoff |
|---|---|---|---|
| 1 — Procurement | Original PO information or supported text PDF | Register, validate, maintain and retrieve PO records and material lines. | Eligible Open PO reference data for DO matching and verification. |
| 2 — DO Management and AI Import | Paper DOs, scans, photos and associated references | Extract, review and prepare delivery records for verification. | Reviewed DO data or records needing further review. |
| 3 — Verification and Discrepancy Management | Eligible PO and submitted DO information | Verify deliveries and manage mismatches. | Verification results and eligible verified delivery quantities. |
| 4 — Progress Claim Reconciliation | Supplier claim information and eligible verified deliveries | Compare claimed and supported quantities and review discrepancies. | Reconciliation results and finalised claim information according to the agreed workflow. |
| 5 — Authentication and Access Management | User credentials and assigned access | Authenticate users and enforce role/project permissions. | Authorised session and permitted module access. |

The exact statuses and permissions of other modules are governed by their owners' approved use cases. This document does not redefine them.

### 3.2 Individual procurement problem

Even if a DO is extracted correctly, verification may still be unreliable if the underlying PO number, supplier, material description, quantity or unit is incorrect or unavailable. Procurement therefore acts as an upstream reference-data owner. A wrongly registered order can propagate inconsistent information into matching, verification and claim reconciliation. Incomplete drafts must not become eligible references, and linked orders must be protected against destructive changes.

The Procurement Officer also needs to recover incomplete work, locate records efficiently and consult original or sample documents without re-entering information unnecessarily. These are design-derived user needs supported by the proposed module, rather than findings from a separate user interview.

### 3.3 Individual feature scope and objectives

| ID | Individual objective | Feature | Related business needs |
|---|---|---|---|
| PO-R01 | Create complete, unique purchase order records | Manual registration and field validation | BN-01, BN-03 |
| PO-R02 | Reduce repetitive entry while maintaining human oversight | Selectable-text PDF import and review; manual recovery | BN-02 |
| PO-R03 | Preserve incomplete work | Save and resume draft; unsaved-change confirmation | BN-01, BN-05 |
| PO-R04 | Retrieve correct order and document information | Read-only details, original PDF where available, View PO sample | BN-01, BN-06 |
| PO-R05 | Maintain consistent order information | Edit eligible POs, material lines and recalculated totals | BN-01, BN-03 |
| PO-R06 | Remove eligible records without breaking history | Delete confirmation and linked-record protection | BN-05 |
| PO-R07 | Reduce record retrieval effort | Real-time search, combined filters, sort and reset | BN-06 |
| PO-R08 | Display reliable delivery progress | Material-level ordered, verified and remaining quantities | BN-03, BN-04, BN-06 |
| PO-R09 | Enforce authorised access and integration | Shared permissions and stable references | BN-01, BN-05 |

Core feature: Purchase Order Management, including CRUD, validation, multi-material orders, draft recovery and document handling.

Additional feature: Real-Time Search and Advanced Filtering.

Out of individual scope: DO OCR, verification decisions, discrepancy resolution, claim finalisation, authentication implementation, scanned/handwritten PO OCR, official PO issuance, GST calculations and live client-system integration. Viewing synthetic PO samples is not equivalent to generating or issuing official purchase orders.

## 4. Actors and access boundaries

| Actor | Group responsibility | Procurement interaction |
|---|---|---|
| Procurement Officer (primary) | Maintain PO reference data | Register, review imports, manage drafts, view, edit/delete eligible records and search/filter. |
| Site Staff / Storekeeper | Capture and prepare DOs | Consumes relevant PO references through the DO module; no direct PO modification assumed. |
| Quantity Surveyor | Verify DOs and reconcile claims | Consumes eligible PO material data through assigned modules; verified delivery results feed Procurement's progress display. |
| Project Manager | Monitor project information | Proposed authorised read-only PO and delivery-progress access, subject to approved team matrix. |
| Supplier | Provides delivery/claim documentation in the business workflow | External stakeholder; no direct Procurement editing access assumed. |
| Administrator / access-management owner | Manage permitted access | Access is controlled by Member 5; not a procurement CRUD responsibility. |
| PO text extraction component | Read supported PO PDFs | Supplies candidate fields for human review, never automatically approves registration. |
| Verification and reconciliation modules | Process DO checks and claims | Consume eligible PO references; supply verified quantities and dependency information. |

The application is the system under design, not a human actor. Internal modules are listed as supporting systems. The current procurement package does not independently establish the final access matrix; direct access by secondary actors must be confirmed before implementation.

## 5. End-to-end group user journey

| Stage | Actor / owner | User action and system response | Handoff / safeguard |
|---|---|---|---|
| G1 — Access | All authorised users / M5 | Sign in; system grants role-appropriate access. | Deny unauthorised operations. |
| G2 — Register PO | Procurement Officer / M1 | Enter or review imported PO fields; validate and register. | Open PO with material references; drafts remain excluded. |
| G3 — Capture DO | Site Staff / M2 | Upload delivery documentation, review extracted details and prepare record. | Reviewed DO passed to verification or held for review. |
| G4 — Verify | Quantity Surveyor / M3 | Compare submitted DO against eligible PO. | Mismatches flagged; only eligible verified quantities proceed. |
| G5 — Resolve exceptions | Authorised verification user / M3 | Review and resolve discrepancies according to agreed rules. | Preserve evidence and decision history; do not silently change the original PO. |
| G6 — Monitor | Procurement / M1 and authorised viewers | Review verified quantities and outstanding material balances. | Read-only values derived from verification results. |
| G7 — Reconcile | Authorised claim user / M4 | Review monthly supplier claims against eligible verified deliveries. | Document differences and reconciliation outcomes. |
| G8 — Preserve history | All modules | Maintain stable references and enforce permission/dependency checks. | Prevent destructive changes that undermine prior verification or claims. |

### Shared exception paths

- Invalid PO: Member 1 holds registration until required corrections are made; no eligible reference is supplied.
- Missing or ambiguous PO match: the DO/verification workflow must hold or flag the issue instead of treating the delivery as verified.
- DO extraction failure: Member 2 handles recovery; PO PDF extraction failure is separately handled by Member 1.
- Unresolved delivery discrepancy: Member 3 handles the issue; Member 4 uses only eligible verified delivery data.
- Linked PO modification or deletion: Procurement enforces the agreed protection policy; existing verification and claim references must not be invalidated.


---

## 6. Individual use case catalogue

| ID | Use case | Requirements | CRUD / purpose |
|---|---|---|---|
| UC-PO-01 | Register purchase order manually | PO-R01, R03, R05 | Create |
| UC-PO-02 | Import and review purchase order PDF | PO-R01, R02 | Create |
| UC-PO-03 | Save and resume draft | PO-R03 | Create / Update |
| UC-PO-04 | View purchase order details | PO-R04, R08 | Read |
| UC-PO-05 | View purchase order sample | PO-R04 | Read |
| UC-PO-06 | Update eligible purchase order | PO-R05, R06 | Update |
| UC-PO-07 | Delete eligible purchase order | PO-R06 | Delete |
| UC-PO-08 | Search, filter and sort | PO-R07 | Additional feature |
| UC-PO-09 | Monitor delivery progress | PO-R08 | Read |

All use cases require PO-R09 authorisation. Numbered exception and alternative IDs are local to their use case (for example, UC-PO-01/E1).

## 7. Detailed individual use cases

### UC-PO-01 — Register purchase order manually

**Primary actor:** Procurement Officer. **Goal:** create accurate and eligible PO reference data. **Trigger:** an order needs to be registered. **Priority:** core.

**Preconditions:** authenticated user with create permission; order information is available; no existing registered order is being edited.

| Step | User action | System response |
|---|---|---|
| 1 | Opens Purchase Orders. | Displays authorised records, summary counts and Add Purchase Order. |
| 2 | Selects Add Purchase Order, then Manual Entry. | Opens the registration form. |
| 3 | Enters PO number, supplier, project, order date and optional delivery date/remarks. | Displays required indicators and accepts available values. |
| 4 | Enters material description, quantity, unit and unit price. | Displays each material amount. |
| 5 | Adds further material rows if necessary. | Provides additional fields and recalculates subtotal when values are valid. |
| 6 | Reviews the order and selects Create PO. | Checks required fields, valid dates, numerical values, at least one valid line and uniqueness. |
| 7 | Confirms valid registration through submission. | Saves PO and material lines together, sets status to Open and displays success feedback. |
| 8 | Reviews the register or opens the new record. | Shows the new PO, consistent counts and correct details. Makes eligible reference data available downstream. |

**Alternative flows:** A1 (step 5): remove a material row and recalculate; A2 (step 6): save as draft via UC-PO-03; A3 (steps 3–6): cancel or leave a changed form, then continue editing, save as draft where applicable or discard; A4: cancel method selection without creating data.

**Exception flows:**

| ID | Condition | System response / recovery |
|---|---|---|
| E1 | Mandatory PO number, supplier, order date, material description or unit missing | Show field-specific messages; return to the form for correction. |
| E2 | PO number already exists | Reject duplicate; require a unique number without changing the existing record. |
| E3 | Invalid calendar date | Reject invalid date and request correction. Delivery-date ordering is a proposed additional check pending agreement. |
| E4 | Quantity is zero, negative or invalid | Reject registration; request a positive numeric quantity. |
| E5 | Unit price missing, non-numeric or negative | Reject completed registration; require valid nonnegative pricing. |
| E6 | No valid material rows | Prevent registration and allow Add Item. |
| E7 | Storage or connectivity failure | Intended implementation: retain recoverable input, show failure and avoid partial saved records or false success. |
| E8 | Permission denied | Intended implementation: refuse the request; no new record. |

**Success postconditions:** one unique Open PO is saved with its material lines; totals and counts reflect the record; eligible downstream access is available. **Failure postconditions:** no invalid Open PO is created; existing records remain unchanged.

**Prototype example:** PO-1053, Meridian Steel, Project A, T16 reinforcing steel, 100 m at SGD 12.00/m = SGD 1,200.00. A second Binding wire line can be demonstrated.

### UC-PO-02 — Import and review purchase order PDF

**Primary actor:** Procurement Officer. **Supporting component:** selectable-text PDF parser. **Goal:** reduce repeat entry while retaining human confirmation. **Trigger:** user has a PO PDF.

**Preconditions:** authorised create access; source document available; supported standardised PDF with selectable text for successful extraction.

| Step | User action | System response |
|---|---|---|
| 1 | Chooses Add Purchase Order → Import PDF. | Shows upload screen and supported format guidance. |
| 2 | Selects a PDF. | Validates format and shows filename with replacement/removal options. |
| 3 | Selects Continue. | Shows processing state and attempts to read selectable text. |
| 4 | Reviews import result. | Displays original document preview alongside candidate PO and material information. |
| 5 | Compares extracted values with the source and corrects permitted fields. | Updates candidate information and recalculates amounts as applicable. |
| 6 | Selects Confirm & Create PO. | Validates reviewed information using UC-PO-01 rules. |
| 7 | Reviews registration result. | Saves valid Open order, associates original document where supported and updates register. |

**Alternative flows:** A1 (step 2): replace or remove selected file; A2 (step 6): save reviewed data as draft; A3: cancel import; A4: continue editing or discard unsaved review changes where prompted.

| Exception | Response / recovery |
|---|---|
| E1 — Unsupported file (e.g. PO-1053.jpg) | Reject file, display supported format and Retry Upload. |
| E2 — Scanned PDF without selectable text | Explain extraction failure; offer Retry Upload or Enter Manually. |
| E3 — Missing/inaccurate candidate values | Human review and correction before registration; no automatic approval. |
| E4 — Duplicate or invalid reviewed data | Apply registration validation and retain correctable information. |
| E5 — File access/processing failure | Intended implementation: show failure, permit retry or manual entry; no false registration. |

**Recovery journey:** failure → Retry Upload → select another file, or failure → Enter Manually → complete and validate form → register or save draft.

**Success postconditions:** reviewed valid data is saved with correct status; supported original document is associated where applicable. **Failure postconditions:** failed extraction does not create an Open record; user can recover.

**Prototype evidence and limit:** sample files PO-1053.pdf, PO-1053-scan.pdf and PO-1053.jpg are predefined choices. Processing and extraction are simulated. The scanned document is explicitly not retained as an attachment in the manual fallback preview. The native PDF review uses preset changes, not unrestricted editing of every extracted field.

### UC-PO-03 — Save and resume draft

**Primary actor:** Procurement Officer. **Goal:** preserve incomplete work without making it eligible for verification. **Trigger:** missing order or material information, or work interrupted.

**Preconditions:** authorised create/update access; minimum draft requirements satisfied (final minimum fields pending confirmation).

| Step | User action | System response |
|---|---|---|
| 1 | Enters available information manually or reviews PDF import. | Displays current values. |
| 2 | Selects Save as Draft. | Checks draft requirements and saves the record with Draft status. |
| 3 | Returns to register. | Shows saved draft, correct counts and Resume action. |
| 4 | Opens the existing draft. | Retrieves previously saved information. |
| 5 | Completes missing fields and material lines. | Calculates amounts and validates required registration fields. |
| 6 | Selects Create PO (or equivalent registration action). | Updates the same record from Draft to Open if valid. |
| 7 | Reviews the updated register. | Retains the identifier and updates status counts without adding a duplicate. |

**Alternative flows:** A1: save further progress while retaining Draft status; A2: continue editing after an unsaved-change warning; A3: discard changes and restore last saved data; A4: eligible draft deletion via UC-PO-07.

**Exceptions:** E1: minimum draft information missing — request correction; E2: duplicate identifier — prevent duplicate storage; E3: incomplete/invalid registration — remain Draft; E4: save failure — intended implementation preserves last committed draft.

**Success postconditions:** saved work is retrievable; successful completion updates the same identifier; drafts are excluded from verification. **Failure postconditions:** last saved draft is preserved; no invalid Open order is created.

**Prototype examples:** resume PO-1051 or save/resume PO-1053. The exact draft validation rules must be confirmed; the package uses predefined partial and completed states.

### UC-PO-04 — View purchase order details

**Primary actor:** Procurement Officer. **Secondary actor:** authorised read-only viewer, subject to access matrix. **Goal:** retrieve accurate order information. **Trigger:** user selects a PO for inspection.

**Preconditions:** authorised view access; record exists.

| Step | User action | System response |
|---|---|---|
| 1 | Opens register and selects View on a record. | Retrieves the corresponding identifier, not another PO. |
| 2 | Reviews order details and status. | Shows supplier, project, dates, remarks and status. |
| 3 | Reviews Ordered Materials. | Displays line descriptions, quantities, units, prices and subtotal where available. |
| 4 | Reviews progress, linked DOs and supporting document. | Displays available verified information and explicit unavailable/empty states. |
| 5 | Selects an available document or View PO sample if needed. | Opens the corresponding document or sample, with return to the same record. |
| 6 | Returns to register. | Preserves the appropriate saved record state. |

**Alternatives:** A1: Edit PO for eligible record (UC-PO-06); A2: Resume Draft (UC-PO-03); A3: View PO sample (UC-PO-05); A4: no supporting document — display No PDF attached; A5: no linked deliveries for a known new order — show empty state.

**Exceptions:** E1: unavailable historical material/pricing data — explicitly label unavailable; E2: unavailable verification information — do not assume zero; E3: protected linked record — show applicable restriction; E4: missing record or unauthorised request — intended implementation returns appropriate error and safe navigation.

**Postconditions:** correct record displayed; no data modified. Failed retrieval does not disclose unauthorised information.

**Prototype examples:** PO-1048 has unavailable material/price details; PO-1051 has draft state; PO-1052 has linked history; PO-1053 demonstrates new and updated records.

### UC-PO-05 — View purchase order sample

**Primary actor:** Procurement Officer. **Goal:** inspect a recognisable formatted PO sample. **Trigger:** select View PO sample. **Preconditions:** authorised view access and corresponding sample available.

| Step | User action | System response |
|---|---|---|
| 1 | Opens a PO details page. | Displays its matching record and sample action. |
| 2 | Selects View PO sample. | Opens formatted sample for the same PO. |
| 3 | Inspects sample. | Displays available supplier/site information, dates, PO number, material lines and subtotal. |
| 4 | Selects Back to purchase order. | Returns to the same PO details state. |

**Alternatives:** A1: Draft sample marked Draft / Not for Issue; A2: incomplete historical record marked incomplete; A3: PO-1053 sample reflects preset material or quantity state. **Exceptions:** E1: unavailable quantities/prices explicitly indicated; E2: unavailable sample — intended implementation provides an explanation rather than a broken link.

**Postconditions:** read-only inspection; no issue/approval transaction or PO modification occurs. This is a synthetic sample preview, not a confirmed PDF generation/download feature. The original imported PDF is a separate supporting document and is not automatically rewritten after editing the structured PO.

### UC-PO-06 — Update eligible purchase order

**Primary actor:** Procurement Officer. **Goal:** amend eligible PO information consistently. **Trigger:** correction or authorised amendment needed.

**Preconditions:** authorised edit access; order exists; dependency and editing rules permit the change. The registered PO identifier is protected.

| Step | User action | System response |
|---|---|---|
| 1 | Opens eligible PO and selects Edit PO. | Displays prefilled editable form and protected identifier. |
| 2 | Changes permitted information, e.g. material quantity. | Recalculates amount and subtotal. |
| 3 | Adds/removes materials where permitted. | Updates line list and calculated values. |
| 4 | Selects Save Changes. | Revalidates data and dependency restrictions. |
| 5 | Reviews success feedback. | Updates existing record, retaining its identifier. |
| 6 | Opens updated details/register/sample. | Displays the consistent saved scenario and read-only delivery quantities. |

**Alternatives:** A1: cancel unchanged form; A2: discard unsaved changes and restore previous state; A3: continue editing after confirmation; A4: draft completion follows UC-PO-03 instead.

**Exceptions:** E1: invalid required fields or numbers — block save and request correction; E2: prohibited modification to linked order — block; E3: attempt to change protected identifier — reject; E4: concurrent dependency change or update failure — intended implementation rechecks eligibility and preserves committed data.

**Success postconditions:** same PO updated, subtotal consistent and dependent records protected. **Failure postconditions:** no invalid update or duplicate; previous saved information remains.

**Prototype example:** PO-1053 T16 reinforcing steel changes from 100 m × SGD 12.00 = SGD 1,200.00 to 120 m × SGD 12.00 = SGD 1,440.00. With Binding wire (20 kg × SGD 4.50), the combined subtotal is SGD 1,530.00 after the quantity change. The package demonstrates selected edit states for PO-1053; it does not establish unrestricted edits for every existing order.

### UC-PO-07 — Delete eligible purchase order

**Primary actor:** Procurement Officer. **Goal:** remove an unnecessary eligible record without damaging linked history. **Trigger:** user identifies an unwanted PO.

**Preconditions:** authorised deletion access; order exists; approved deletion policy permits deletion; no dependent delivery or claim records prevent the operation.

| Step | User action | System response |
|---|---|---|
| 1 | Opens eligible PO and selects Delete PO. | Checks eligibility and displays exact PO number in confirmation. |
| 2 | Reviews permanent-deletion warning. | Offers Cancel and destructive Delete action. |
| 3 | Confirms Delete. | Rechecks dependency and permission conditions before removal. |
| 4 | Reviews returned register. | Removes eligible PO and its lines; displays success and consistent counts. |

**Alternative:** A1: cancel confirmation; retain record unchanged.

**Exceptions:** E1: linked delivery/claim history — disable or deny deletion and explain; E2: ineligible status or permission — deny; E3: new dependency arises during operation — deny and refresh; E4: storage failure — intended implementation avoids partial deletion and false success.

**Success postconditions:** eligible record removed; unrelated records retained. **Failure postconditions:** protected records and history preserved.

**Prototype:** PO-1053 (including unlinked Open state) demonstrates deletion; PO-1052 displays protection warning. V3.1 does not expose an equivalent deletion action for every other draft. Approval of unlinked Open deletion is outstanding. Do not describe a drafts-only deletion rule as already approved. Test whether deleting PO-1053 preserves the completed PO-1051 state and counts.

### UC-PO-08 — Search, filter and sort purchase orders

**Primary actor:** Procurement Officer. **Secondary actor:** permitted viewer. **Goal:** locate relevant records efficiently. **Trigger:** specific order or subset required. **Preconditions:** authorised register access.

| Step | User action | System response |
|---|---|---|
| 1 | Opens Purchase Orders. | Displays accessible records, summary cards and search/filter controls. |
| 2 | Enters PO number or supplier search. | Intended application updates matching records as the query changes. |
| 3 | Selects supplier, project, status and/or date range. | Applies selected conditions together. |
| 4 | Changes sorting direction. | Orders displayed POs consistently with selected direction. |
| 5 | Reviews results and selects relevant PO. | Displays matching count and opens corresponding details. |
| 6 | Selects Reset Filters where necessary. | Restores appropriate unfiltered saved records. |

**Alternative flows:** A1: search only; A2: single filter; A3: combined filters; A4: ascending/descending sorting; A5: reset all conditions. **Exceptions:** E1: no matches — show no-results and reset; E2: conflicting search/filter — show no matches; E3: invalid date range — intended implementation requests correction; E4: unauthorised records — exclude from results and counts.

**Success postconditions:** accurate results, counts and sort order; no underlying record changed. **Failure postconditions:** empty or invalid criteria do not delete records or expose restricted information.

| Prototype scenario | Expected result |
|---|---|
| Search PO-1048 | PO-1048 only |
| Search Meridian Steel | Matching Meridian records in current state |
| Supplier Harbour Materials | Harbour records |
| Draft status | Draft records only |
| Project A | Matching Project A records (all supplied demo records use this project) |
| 11 Nov 2026 | Matching order dates |
| Harbour + Draft + Project A + 11 Nov | Matching draft while PO-1051 remains Draft; none after completion if no other match |
| PO-1048 + Harbour Materials | No matches |
| PO-9999 | No matches |
| Sort ascending/descending | Order numbers follow indicated direction |
| Reset | Restores all accessible records in saved scenario |

**Prototype limit:** preset search choices and filter states, not arbitrary live queries. Some filter combinations and sorting transitions are limited. The single-project dataset cannot demonstrate exclusion across projects; add approved synthetic test data in a future revision if needed. Real-time arbitrary searching is an implementation objective, not a claim of current Figma capability.

### UC-PO-09 — Monitor delivery progress

**Primary actor:** Procurement Officer. **Secondary actor:** authorised read-only viewer. **Supporting module:** Member 3. **Goal:** identify verified and outstanding quantities. **Trigger:** review delivery progress for an order.

**Preconditions:** PO exists; view permission; applicable verification information available or explicitly unavailable.

| Step | User action | System response |
|---|---|---|
| 1 | Opens PO details. | Retrieves ordered material lines. |
| 2 | Reviews Delivery Progress. | Retrieves eligible verified quantities associated with each material line. |
| 3 | Reviews figures. | Calculates remaining quantity and percentage per compatible unit/material line. |
| 4 | Reviews Linked Delivery Orders. | Shows associated DO reference and available verified quantities. |
| 5 | Returns to register or follows permitted workflow. | No verification decision is performed in Procurement. |

**Alternatives:** A1: known new Open order with no deliveries — verified 0 and remaining equal to ordered; A2: multiple material lines — separate progress; A3: Draft — ineligible for verification; A4: historical data unavailable — explicitly unavailable, not zero.

**Exceptions:** E1: incompatible units — do not aggregate; E2: verified exceeds ordered — intended application flags discrepancy and preserves actual quantities; E3: failed retrieval — show unavailable rather than false zero; E4: attempted editing of verified quantity — no direct procurement editing action, enforce server-side protection later.

**Postconditions:** progress reflects eligible verification results without modifying them; unresolved discrepancies remain under Member 3. Missing information does not become a confirmed quantity.

**Prototype example:** PO-1052, T16 reinforcing steel, 100 m ordered, DO-2208 with 80 m verified, 20 m remaining, 80% progress. This is synthetic demonstration data and not live integration evidence.

## 8. Business rules and validation matrix

| Rule | Requirement | Applies to / expected enforcement |
|---|---|---|
| BR-01 | PO number unique across saved records under agreed scope. | UC01–03; reject duplicate registration, preserve existing PO. |
| BR-02 | Completed registration requires PO number, supplier, valid order date and valid material data. | UC01–03, UC06; missing fields block registration. Project/date/remarks optionality follows approved requirements. |
| BR-03 | Quantity finite and greater than zero for completed orders. | UC01, UC02, UC06. |
| BR-04 | Material description and valid unit required. | UC01, UC02, UC06. |
| BR-05 | Unit price required for registration; finite and nonnegative. | UC01, UC02, UC06; draft requirements separately agreed. |
| BR-06 | At least one valid material line before registration. | UC01–03, UC06. |
| BR-07 | Line amount = quantity × unit price; subtotal = sum of valid line amounts. | UC01, UC02, UC06; use consistent SGD precision. GST outside demonstrated scope. |
| BR-08 | Drafts are not eligible for verification; completion updates same record. | UC03, UC09. |
| BR-09 | Registered identifier protected during editing. | UC06. |
| BR-10 | Linked delivery/claim history blocks prohibited deletion and modification. | UC06–07; verify dependency rather than infer from progress percentage alone. |
| BR-11 | Only eligible unlinked orders may be deleted after confirmation. | UC07; eligibility of Open orders requires approval. |
| BR-12 | PO import supports agreed standardised selectable-text PDFs; review before registration. | UC02; scanned failure, unsupported format and manual fallback. |
| BR-13 | Verified quantities read-only and derived from eligible verification records. | UC09. |
| BR-14 | Remaining = ordered − verified; percentage = verified / ordered × 100 when ordered > 0 and values known. | UC09; do not hide over-delivery or divide by zero. |
| BR-15 | Quantities in incompatible units must not be summed. | UC09; separate lines. |
| BR-16 | Unknown values distinct from actual zero. | UC04–05, UC09; current form shows zero placeholders/totals in some incomplete states, which should be clarified before implementation. |
| BR-17 | Filtering/sorting changes views, not stored records; counts reflect authorised results. | UC08. |
| BR-18 | Actions restricted by authenticated role/project permissions. | All use cases; backend enforcement is future work. |
| BR-19 | Unsaved edits must not overwrite committed records without saving. | UC01–03, UC06. |
| BR-20 | Synthetic sample documents labelled appropriately; no official issuance implied. | UC05. |
| BR-21 | Validate actual file type, safe storage, size limit and access when implemented. | UC02, UC04; exact limit to agree. |
| BR-22 | Proposed check: expected delivery date cannot precede order date, where applicable. | UC01, UC06; confirm with team before treating as approved rule. |

## 9. Status lifecycle and record invariants

| Starting state | Action | Result | Invariant |
|---|---|---|---|
| Unsaved | Save eligible draft | Draft | No verification eligibility |
| Unsaved | Valid registration | Open | Unique PO and valid lines |
| Draft | Save draft changes | Draft | Same record |
| Draft | Valid completion | Open | Total record count unchanged |
| Open eligible | Save valid amendment | Open | Same PO identifier; totals updated |
| Eligible unlinked | Confirm deletion | Removed | No dependent history lost |
| Protected linked | Attempt prohibited action | Unchanged | Existing references retained |
| Any changed form | Discard | Last saved state | No unsaved changes committed |

Removed is an operation outcome, not a stored status in the demonstrated prototype. Draft and Open are the demonstrated PO statuses. Summary counts must reconcile with saved records: total = Open + Draft for this two-status dataset. Closing a success banner, filtering or navigating back must not undo a successful operation.

## 10. Detailed individual user journey

### Persona: Procurement Officer

The proposed persona needs accurate reference data, efficient registration, recovery from incomplete work, clear error messages, reliable retrieval and safe record maintenance. The pain points and anticipated emotions are design hypotheses to be validated with users, not fabricated interview evidence.

| Stage | User action | Pain point / concern | Touchpoint and response | Expected emotion | Traceability |
|---|---|---|---|---|---|
| 1 | Opens register | Scattered records | Central register and counts | Relieved | UC04, UC08 |
| 2 | Chooses input method | Repeated transcription | Manual or PDF import | Confident | UC01, UC02 |
| 3 | Enters materials | Calculation errors | Multiple lines and computed subtotal | Focused | UC01 |
| 4 | Reviews imported data | Extraction may be wrong | Source preview and review | Cautious, then reassured | UC02 |
| 5 | Corrects errors | Uncertainty over what failed | Field errors and retry/manual recovery | Supported | UC01, UC02 |
| 6 | Saves incomplete work | Information not ready | Draft and resume | Relieved | UC03 |
| 7 | Registers completed PO | Uncertainty about successful save | Success feedback and updated register | Confident | UC01–03 |
| 8 | Finds an order | Time spent searching | Search, filters, sort, no-results and reset | Satisfied | UC08 |
| 9 | Inspects details/document | Need to confirm source information | Read-only details and sample | Informed | UC04–05 |
| 10 | Reviews delivery progress | Unclear outstanding material | Per-line quantities and linked DOs | In control | UC09 |
| 11 | Corrects eligible PO | Risk of lost work or wrong total | Prefilled edit, calculation, save/discard | Reassured | UC06 |
| 12 | Removes unwanted record | Accidental deletion or broken history | Confirmation and protection warning | Secure | UC07 |

### Detailed alternate journeys

**Import failure:** choose scanned PDF → processing → explanation that selectable text is unavailable → Retry Upload or Enter Manually → review/complete required fields → validation → successful registration or draft. The current fallback does not attach the failed scan.

**Draft recovery:** enter partial information → Save as Draft → register shows Draft → Resume → complete material fields → register same identifier as Open → counts change by status, not total.

**Protected record:** find PO-1052 → View → inspect linked DO-2208 and protection warning → prohibited deletion unavailable → return without altering data.

**Search failure:** enter nonexistent or conflicting criteria → no-results state → reset or revise criteria → matching register → correct record details.

## 11. Integration contracts and handoffs

These are conceptual data/behaviour agreements, not Week 15 API specifications or completed database schemas.

| Interface | Producer → consumer | Required shared information / rule | Failure behaviour |
|---|---|---|---|
| I-01 Eligible PO reference | M1 → M2/M3 | Stable PO identifier, supplier, project, status, material-line reference, description, quantity and unit; only eligible Open records. | Missing/ambiguous/incomplete reference must be held for review, not silently matched. |
| I-02 Verified delivery result | M3 → M1 | PO and material-line reference, DO reference, compatible verified quantity/unit and eligibility/status. | Unknown/unavailable results remain explicitly unavailable. |
| I-03 Claim dependency | M3/M4 → M1 | Existing delivery/claim relationship information sufficient to check protected changes. | If dependency cannot be safely established, do not permit destructive operation until checked. |
| I-04 Reconciliation support | M1/M3 → M4 | Stable PO references and eligible verified delivery information; pricing where relevant under agreed scope. | Do not treat draft/unverified data as approved claim support. |
| I-05 Access | M5 → all modules | Authenticated identity and permitted actions/project scope. | Deny unauthorised action, including direct requests in future backend. |

### Worked integration scenario

PO-1052 orders 100 m of T16 reinforcing steel from Meridian Steel. The supplied V3.1 example shows DO-2208 associated with 80 m verified. Procurement displays 20 m remaining and 80% progress; the verification module owns the verified quantity. The reconciliation module may use the eligible verified delivery evidence, subject to its own claim rules. Procurement cannot infer a supplier claim, claim payment or approval from the 80 m figure alone. Linked delivery/claim history protects the PO from prohibited deletion.

This scenario is a design illustration using synthetic package data. Matching the live Member 2–5 screens and actual permission matrix is a team integration test, not something established by the Procurement ZIP alone.

## 12. Demonstration dataset and calculation checks

| PO | Supplier | Project | Order date | Initial status | Purpose |
|---|---|---|---|---|---|
| PO-1048 | Meridian Steel | Project A | 12 Nov 2026 | Open | Historical record with unavailable material and pricing details. |
| PO-1051 | Harbour Materials | Project A | 11 Nov 2026 | Draft | Resume and complete an existing draft. |
| PO-1052 | Meridian Steel | Project A | 12 Nov 2026 | Open | Linked order; 100 m ordered, 80 m verified, SGD 1,200.00. |
| PO-1053 | Meridian Steel | Project A | 12 Nov 2026 | Scenario-dependent | New-order slot for create/import/draft/edit/delete. |

| Material | Quantity | Unit | Unit price SGD | Amount SGD |
|---|---:|---|---:|---:|
| T16 reinforcing steel | 100 | m | 12.00 | 1,200.00 |
| Binding wire | 20 | kg | 4.50 | 90.00 |
| Combined subtotal | — | — | — | 1,290.00 |

Changing steel to 120 m gives SGD 1,440.00 for steel and SGD 1,530.00 with binding wire. Removing binding wire restores SGD 1,440.00. Quantities of metres and kilograms are never added together. These are arithmetic checks on synthetic examples, not company prices or tested backend calculations.


---

## 13. Requirement-to-wireframe traceability and acceptance tests

The Full plugin declares the following representative screen families/IDs. Actual installed Figma frame names may use existing Procurement frames or `PO3 / ...` names, and some states are implemented through visibility variables. The Upgrade installer adds samples to an existing V3 installation. Inspect the final shared file before recording test results.

| Requirement | Use case | Package screen / state reference | Acceptance test IDs |
|---|---|---|---|
| PO-R01 | UC01 | Procurement · Purchase Orders; Add Purchase Order; empty / required / invalid / zero / full / open success | T01–T06 |
| PO-R02 | UC02 | upload / selected / processing / review / scan / reading / failure / unsupported / fallback | T07–T10 |
| PO-R03 | UC03 | partial / draft saved / 1051form / finish / done; discard overlays | T11–T14 |
| PO-R04 | UC04–05 | 1048 / 1051 / 1052 / 1053 details; PO3 / Sample document / PO-1048 through PO-1053 | T15–T18 |
| PO-R05 | UC06 | 1053form edit family; quantity and multi-line variants; updated success | T19–T22 |
| PO-R06 | UC07 | delete / deleted; PO-1052 protected detail | T23–T25 |
| PO-R07 | UC08 | search / number / name / supplier / project / status / date / combined / conflict / none / desc | T26–T31 |
| PO-R08 | UC09 | PO-1052 progress; draft and unavailable progress; two-material states | T32–T34 |
| PO-R09 | All | Shared entry/navigation; permission and integration checks | T35–T38 |

### Acceptance test plan

<details>
<summary>Expand full acceptance test matrix (T01–T40)</summary>

All native Figma execution results below are pending student verification. Source code inspection establishes designed states, not successful runtime execution. Tests marked future implementation require a functioning application or additional agreed prototype states.

| ID | Test action | Expected outcome | Status |
|---|---|---|---|
| T01 | Register valid PO-1053 manually | Open order appears, total 4 from initial 3; Open 3, Draft 1 | Pending |
| T02 | Submit blank registration form | Required-field messages; no new Open record | Pending |
| T03 | Choose preset duplicate/invalid scenario | Duplicate PO and invalid date shown; submission blocked | Pending |
| T04 | Choose zero/negative quantity scenario | Quantity error; no registration | Pending |
| T05 | Inspect negative price and missing-unit states | Appropriate field errors | Pending |
| T06 | Remove last material row | Registration blocked; Add Item recovery | Pending |
| T07 | Choose supported PDF and Continue | Processing then review with original preview | Pending |
| T08 | Review supported import and confirm | Correct preset PO saved; supporting PDF view available | Pending |
| T09 | Choose JPG or scanned PDF | Unsupported-format or extraction-failure state | Pending |
| T10 | Retry failed import / Enter Manually | Correct recovery path; scan retention limitation clear | Pending |
| T11 | Save partial PO-1053 | Draft visible; total 4, Open 2, Draft 2 from initial state | Pending |
| T12 | Resume PO-1051 and complete | Same identifier becomes Open; total unchanged | Pending |
| T13 | Resume saved PO-1053 and register | Existing Draft becomes Open without duplicate | Pending |
| T14 | Cancel changed form and choose discard/continue | Correct previous state or form retained | Pending |
| T15 | View all available POs | Correct record details for each identifier | Pending |
| T16 | Open each PO sample and return | Corresponding sample and same details page | Pending |
| T17 | Inspect PO-1048 and draft sample | Unavailable fields and Draft / Not for Issue clearly labelled | Pending |
| T18 | Open supporting PDF where available | Correct document; distinguish source from generated sample | Pending |
| T19 | Edit PO-1053 from 100 m to 120 m | SGD 1,440.00 for steel-only scenario | Pending |
| T20 | Add binding wire | 100 m steel + binding wire subtotal SGD 1,290.00 | Pending |
| T21 | Update steel to 120 m with binding wire, then remove wire | SGD 1,530.00 then SGD 1,440.00 | Pending |
| T22 | Save edit and inspect list/details/sample | Same PO identifier, consistent saved values and counts | Pending |
| T23 | Open deletion confirmation and cancel | PO-1053 remains | Pending |
| T24 | Delete eligible PO-1053 | Removed; counts correct; unrelated PO-1051 state retained | Pending |
| T25 | Inspect linked PO-1052 | Protection warning and no prohibited delete action | Pending |
| T26 | Search by PO number and supplier | Matching records and counts | Pending |
| T27 | Apply supplier/status/date filters | Matching records | Pending |
| T28 | Apply project filter | Project A records; cross-project exclusion requires more data | Pending |
| T29 | Combined search/filter and conflicting criteria | Expected matching or no-results state | Pending |
| T30 | Toggle sort and Reset Filters | Correct order and full saved listing | Pending |
| T31 | Filter after create/update/draft completion | No stale values or lost saved records | Pending |
| T32 | Open PO-1052 progress | 80/100 m verified, 20 m remaining, 80%, DO-2208 | Pending |
| T33 | Inspect new, draft and historical orders | Correct zero, ineligible and unavailable distinctions | Pending |
| T34 | Inspect multi-material progress | Separate unit-specific indicators | Pending |
| T35 | Dismiss success and navigate back | Newly saved record remains | Pending |
| T36 | Enter Procurement through shared authorised flow | Correct entry and return navigation | Pending |
| T37 | Compare read-only permissions and PO/DO references across modules | Agreed permissions and shared data consistent | Pending team verification |
| T38 | Inspect all affected frames and controls | No clipping, overlap, wrong destination or dead-end on demonstrated path | Pending |
| T39 | Arbitrary inputs, concurrent updates, direct unauthorised requests and dependency checks | Server rejects invalid actions atomically | Future implementation |
| T40 | Real file upload/extraction, storage, arbitrary search and retrieval | Actual application behaviour meets agreed requirements | Future implementation |

</details>

### Individual success measures (proposed, not measured)

| Measure | Acceptance criterion / method |
|---|---|
| Registration integrity | All agreed invalid/duplicate test inputs rejected; valid submissions create exactly one PO with correct lines. |
| Calculation correctness | All predefined calculation cases agree with independently computed amounts/subtotals. |
| Draft integrity | Draft completion changes status without increasing the record count. |
| Record protection | All tested prohibited linked-record deletions/modifications blocked. |
| Retrieval correctness | Expected result sets and counts match actual filters and sorting; no unauthorised records exposed. |
| Procurement usability | Compare time and correction count for representative manual registration vs supported PDF review; compare record retrieval time with unfiltered browsing. Establish baseline before setting a numerical improvement claim. |
| Integration accuracy | Compare PO number, supplier, material reference, unit, ordered quantity and verified result across agreed shared scenarios. |
| Prototype coverage | Every core use case and representative exception has a working demonstrated path; failures and untested cases recorded. |

## 14. AI Collaboration, Design Refinement and Supporting Evidence

### 14.1 AI tools and scope of assistance

ChatGPT assisted with the use case draft, requirements analysis, wireframe guidance, prototype review and refinement prompts. It also assisted with documentation, acceptance test planning and preparing the visual comparisons below. Figma was used for the interactive design, with Procurement V3.1 providing the later reference states.

The design assistance is separate from the proposed PDF extraction function. The prototype uses sample data; no measured extraction accuracy or live backend performance is claimed.

### 14.2 Critical evaluation of the wireframe

| Earlier limitation | Potential impact | Refinement represented in V3.1 | Justification |
|---|---|---|---|
| Existing records had limited visible actions and inconsistent sorting. | Users may struggle to retrieve the correct order. | Record-specific View and Resume actions and consistent sort states. | Improves retrieval and data consistency. |
| Only one material line was demonstrated in the earlier form. | Multi-material orders could not be adequately demonstrated. | Additional material rows with individual quantities, units and amounts. | Supports practical construction orders. |
| Draft-saving confirmation did not demonstrate reopening an older draft. | Incomplete work may need to be re-entered. | Prefilled Resume Draft and completion states. | Supports interrupted work and prevents duplicate registration. |
| Earlier PDF review did not show the original document beside extracted values. | Incorrect extracted values may go unnoticed. | Side-by-side document and extracted-field review. | Supports human checking before registration. |
| Linked records require safeguards against deletion. | Verification and reconciliation history could be compromised. | Protected PO-1052 state and eligible unlinked deletion scenario. | Preserves dependent records; final deletion policy requires confirmation. |
| Search and filtering had limited demonstrated coverage. | Users could not adequately demonstrate efficient retrieval. | Preset search, combined filters, sorting and no-results states. | Supports the additional feature and realistic retrieval scenarios. |

### 14.3 Design decisions and justification

#### Human review of imported information

Retain selectable-text PDF import with manual correction and a manual-entry fallback. A plausible extracted quantity can still be inaccurate, so the original document should be available for comparison before registration. Scanned DO OCR remains outside the Procurement scope.

#### Draft management and record protection

A draft should be resumable rather than requiring a second registration. Registered PO identifiers should remain stable so downstream records can retain their references. The protected-record scenario demonstrates why orders linked to deliveries or claims must not be deleted. The eligibility of unlinked Open orders remains a team decision.

#### Material-level calculations

Calculate amounts per material line and add monetary amounts to obtain the subtotal. Physical quantities measured in metres and kilograms must not be added together. Delivery progress is displayed per applicable material line.

### 14.4 Prototype limitations

- PDF extraction, file selection and calculations use simulated example states.
- Search and filtering demonstrate predefined scenarios rather than arbitrary live queries.
- The failed scanned PDF is not retained in the current manual fallback preview.
- The prototype uses a limited set of example records and one simulated new-order slot.
- Native Figma interactions, persistence, actual processing accuracy and performance require verification or implementation testing.

### 14.5 Supporting evidence

The earlier images are captures from the supplied Figma recording. The later images are captures of the V3.1 HTML reference supplied with the plugin package, not live native Figma screenshots. They show the design progression; they do not establish successful installation or live application behaviour.

#### 14.5.1 — Record accessibility and sorting

| Evaluation | Observation |
|---|---|
| Before | Earlier register places the newly registered record above lower PO numbers while displaying ascending sorting; older rows show no View action in this frame. |
| After | The V3.1 register shows ascending identifiers and record-specific View/Resume actions, with four records in the selected registration-success scenario. |
| Reason for refinement | Improves reliable retrieval and consistency between the chosen sort order and visible results. |
| Traceability | UC-PO-04, UC-PO-08; T15, T30 |

**Before**

![Before register](<img width="3024" height="1724" alt="01_before_register" src="https://github.com/user-attachments/assets/7f3d18b3-7761-4854-a70b-61bcdf4317dc" />)

**After**

![After register](<img width="1280" height="780" alt="01_after_register" src="https://github.com/user-attachments/assets/077ae9cf-de1d-4698-a340-53babe58d4ae" />)


#### 14.5.2 — Multiple material lines and calculations

| Evaluation | Observation |
|---|---|
| Before | The earlier filled form shows one material line. Additional line handling is not demonstrated in this capture. |
| After | The later form shows T16 reinforcing steel and binding wire with distinct quantities, units and prices, plus a combined monetary subtotal. |
| Reason for refinement | Supports realistic multi-material orders without adding incompatible physical quantities. |
| Traceability | UC-PO-01, UC-PO-06; T05, T20–T21 |

**Before**

![Before materials](<img width="3024" height="1724" alt="02_before_materials" src="https://github.com/user-attachments/assets/da447047-605c-4113-b2b7-5beb9ddf2441" />
)

**After**

![After materials](<img width="1280" height="780" alt="02_after_materials" src="https://github.com/user-attachments/assets/6743d1a4-a838-4b5b-9dd9-f96b7e079197" />
)


#### 14.5.3 — Recover saved drafts

| Evaluation | Observation |
|---|---|
| Before | The earlier draft confirmation provides Continue editing and Back to Purchase Orders. This frame alone does not establish retrieval of older drafts. |
| After | The later reference includes a prefilled form for an existing draft (PO-1051), with missing material information available for completion. |
| Reason for refinement | Supports interrupted work and avoids unnecessary duplicate registration. |
| Traceability | UC-PO-03; T11–T14 |

**Before**

![Before draft](<img width="3024" height="1724" alt="03_before_draft" src="https://github.com/user-attachments/assets/33846d7f-8b03-4286-8ec5-ef20f995109b" />
)

**After**

![After draft](<img width="1280" height="780" alt="03_after_draft" src="https://github.com/user-attachments/assets/6345216a-f62d-49fa-9b17-382b348c52bb" />
)


#### 14.5.4 — Review imported PDF before registration

| Evaluation | Observation |
|---|---|
| Before | The earlier review displays extracted order and material fields without a visible side-by-side source document in this capture. |
| After | The later review places the original document preview next to the extracted fields. |
| Reason for refinement | Enables human comparison before confirmation; does not establish extraction accuracy or backend processing. |
| Traceability | UC-PO-02; T07–T10 |

**Before**

![Before pdf](<img width="3024" height="1724" alt="04_before_pdf" src="https://github.com/user-attachments/assets/8a744374-8308-4ffd-b505-2b25d0536b47" />
)

**After**

![After pdf](<img width="1280" height="780" alt="04_after_pdf" src="https://github.com/user-attachments/assets/6aa2d62d-e8bb-485d-ba5d-8de2ec71214f" />
)


#### 14.5.5 Additional supporting screenshots

These screenshots document specific later states. No equivalent earlier image has been selected for these examples, so they are not presented as verified before-and-after pairs.

#### R05 — Required-field validation

Field-specific error messages show the intended correction path (UC-PO-01; T02).

![R05 — Required-field validation](<img width="1280" height="780" alt="05_after_validation" src="https://github.com/user-attachments/assets/29db97d1-4a00-4e0d-99b7-f8601b533187" />
)

#### R06 — Linked-record protection and progress

PO-1052 displays verified delivery progress and a protection warning (UC-PO-07/09; T25, T32).

![R06 — Linked-record protection and progress](<img width="1280" height="780" alt="06_after_protection" src="https://github.com/user-attachments/assets/0fafb5ad-08b6-4d27-9795-e3a7d0214744" />
)

#### R07 — Combined filtering

The register displays the preset combined-filter result (UC-PO-08; T29).

![R07 — Combined filtering](<img width="1280" height="780" alt="07_after_filter" src="https://github.com/user-attachments/assets/ac67a98f-deec-4454-9312-132c8744ed83" />
)

#### R08 — Unsaved changes

A confirmation offers recovery choices before discarding work (UC-PO-01/03/06; T14).

![R08 — Unsaved changes](<img width="1280" height="780" alt="08_after_unsaved" src="https://github.com/user-attachments/assets/e1f15549-36bd-4542-a52f-b101bb0dda7b" />
)

### 14.6 AI prompts and refinement history

**AI tool:** ChatGPT

The following are selected genuine requests from the design discussion. Response descriptions are summaries, not verbatim transcripts. The selection excludes repetitive exchanges and is not a complete record of assistance.

#### 14.6.1 PDF workflow feasibility

**User question (excerpt)**

> for the pdf part is there a better way other than pdf because im not sure if im able to code and extract information from pdf

**Generated output (summary)**

The response proposed manual entry with optional PDF attachment as a simpler alternative and explained that the client uses selectable-text PO PDFs. It distinguished PO processing from the DO OCR requirement.

**Resulting design**

The later V3.1 reference retains selectable-text import with manual review and failure recovery. The attachment-only alternative is not described as an implemented feature.

#### 14.6.2 Prototype review and refinement

**User question (excerpt)**

> can u check if my procurement meets the requirements and i can get distinction, tell me what i can improve on

**Generated output (summary)**

The review identified record access, sorting, editing, validation, multiple materials, PDF review and record protection as areas to verify or improve. An editing prompt was subsequently drafted.

**Follow-up direction (excerpt)**

> this prompt is for figma to edit my wireframe, so dont add in the AI usage in the wireframe prompt, and what that is not needed in the wireframe pls dont add as well

The follow-up narrowed the prompt to actual prototype changes rather than academic documentation. Sections 14.2–14.5 describe the later design states and their rationale.

#### 14.6.3 Use case alignment

**User direction (excerpt)**

> the business needs and user problems should include the overall then my individual part

**Generated output (summary)**

The use case was reorganised to establish the group business problem, project targets and module handoffs before describing the individual Procurement workflows. This retained Procurement as the individual scope.

### 14.7 Review of the AI-assisted use case draft

| Earlier draft | Revised documentation | Reason |
|---|---|---|
| “PDF documents are retained as supporting evidence rather than automatically extracted” | UC-PO-02 describes selectable-text import, review and fallback. | Matches the later reference design rather than the earlier simplification proposal. |
| “Delete unlinked draft purchase orders” | UC-PO-07 describes eligible unlinked deletion and flags Open-order eligibility for confirmation. | Avoids contradicting the V3.1 deletion scenario. |
| Unit price treated as optional | Registration requires a nonnegative price, subject to agreed rules. | Aligns the description with the required pricing field. |
| Business problem focused on Procurement | Sections 2–5 explain the group context, then the individual workflows. | Shows how accurate PO data supports the complete client solution. |
| General search and calculation descriptions | Intended application behaviour is separated from preset prototype examples. | Avoids claiming functionality or test results that have not been established. |

### 14.8 Review record

The following checks are based on the supplied earlier recording and later reference captures. They are not live Figma acceptance-test results.

| Check | Evidence and outcome |
|---|---|
| Are record-specific actions and ordering represented? | Section 14.5.1 shows the later register with View/Resume actions and ascending order. |
| Can multiple materials be represented? | Section 14.5.2 shows separate material rows and monetary amounts. |
| Is reopening a draft represented? | Section 14.5.3 shows the prefilled PO-1051 form. |
| Can imported information be compared with its source? | Section 14.5.4 shows the later side-by-side review. |
| Is linked-record protection represented? | The PO-1052 supplementary capture displays protection and progress information. |

---

## 15. Self-Check and Peer Review

### 15.1 Self-Check

The following review concerns the documentation and supplied prototype evidence; it does not establish successful live Figma execution.

| Review Area | Evaluation |
|---|---|
| Requirements alignment | Group business needs and individual Procurement responsibilities are documented. |
| Use case completeness | Preconditions, main, alternative and exception flows, and postconditions are defined. |
| Data consistency | Validation, calculations, status transitions and record protection rules are specified. |
| Prototype alignment | Use cases are mapped to the V3.1 prototype scenarios; live interaction results are not yet verified. |
| Integration | Dependencies between Procurement and other modules are identified. |

### 15.2 Peer Review

| Reviewer | Feedback | Refinement / Response |
|---|---|---|
| [Name] | [Actual feedback] | [Action taken] |
| [Name] | [Actual feedback] | [Action taken] |

---

## 16. Assumptions, open decisions and limitations

| ID | Outstanding issue | Required decision / mitigation |
|---|---|---|
| A-01 | Role permissions | Confirm exact access matrix, including Project Manager and other viewers, with Member 5. |
| A-02 | Deletion eligibility | V3.1 permits deletion of unlinked Open PO-1053; confirm whether business policy allows this and which drafts are deletable. |
| A-03 | Editing linked orders | Agree which fields are protected and how amendments preserve verification/claim history. |
| A-04 | Draft and date validation | Confirm minimum draft fields, expected delivery date rule and uniqueness scope. |
| A-05 | PDF feasibility | Confirm supported templates, parser feasibility, file limits and fallback document retention. |
| A-06 | Incomplete data and pricing | Preserve unknown vs zero distinction; confirm mandatory pricing and treatment of historical incomplete records. |
| A-07 | Integration data | Agree exact material-line identifiers, verification eligibility and unit compatibility rules. |
| A-08 | Prototype state coverage | Native Figma testing must check state consistency after draft completion, filtering, editing, deletion and back navigation. |

**Current limitations:** V3.1 provides predefined demonstration states and one simulated new-order slot (PO-1053). File selection and extraction, inputs, calculations, search and filters are simulated; not every arbitrary action or combination is supported. All supplied demo orders use Project A. The package exposes selected editing/deletion scenarios, not full arbitrary CRUD for every record. Original PDF preview and formatted samples are distinct. Scanned fallback does not retain the failed scan. The source package does not verify live shared Figma installation, actual role access or cross-module runtime behaviour. No real database, server-side enforcement, PDF processing, performance target or payment outcome is claimed.

The final application is intended to use Flask and Python as required by the guidebook. Detailed database schema, API interfaces, system architecture and folder structure belong to Week 13/15, not this Week 9 use case.


---

## 17. Rubric alignment and conclusion

| Excellent criterion (Week 9) | Document coverage | Evidence still required |
|---|---|---|
| Comprehensive actors and scenarios | Sections 4–7 | Confirm role matrix and scenario coverage. |
| Preconditions, postconditions and exception flows | Section 7 | Verify corresponding native interactions. |
| Detailed, accurate user journey | Sections 5 and 10 | Review with team and intended users where possible. |
| Directly usable structured AI prompt input | Requirements, rules and use cases | Selected actual exchanges included; attach the original generation prompt and output if available. |
| Complete logical prototype derived from use case | Sections 11–13 traceability | Actual screenshots, test results and integration checks. |
| Thorough evaluation, annotation and refinement | Section 14 | Student annotations and genuine peer review. |
| Group business needs and practical proposal | Sections 2–3 | Group confirms evidence and presents integrated workflow. |

Procurement is the reference-data foundation of ConstructFlow. Accurate, validated PO records support delivery verification, discrepancy handling and reconciliation, while draft recovery, protection and search improve day-to-day usability. The design adds value through clear handoffs and realistic exception handling, rather than unnecessary additional features. The proposed success measures and traceability support later development and testing without overstating Week 9 prototype capability.

## 18. Sources

- S1 — `03_Tiong_Seng_Contractors (1).pdf`, p. 1, Project 3b, Techno Semester Hackathon, NYP School of IT × SCCCI & EM Services, October 2026. Official challenge facts and group targets.
- S2 — `SCCCI_PoC_Problem_Statements (1).docx`, PS 3b. Consolidated pain points, root causes and expected future state.
- S3 — Web Development Project guidebook excerpt supplied by the student, §§2.5–2.8 and §3.2 (Week 9 rubric). Assessment and responsible AI requirements.
- S4 — `Procurement_V3_1 2(1).zip`, `Full/code.js`, `Upgrade/code.js`, `START.txt` and supplied `PO_All_Samples.html` reference. Procurement scenario design and installation limitations; native execution not independently verified.
- S6 — `Screen Recording 2026-12-13 at 2.38.16 AM.mov`, Earlier Figma demonstration evidence.
- S5 — [Shared ConstructFlow Figma prototype](https://www.figma.com/proto/h4OK3DoSxOAJfukowXnRjL?node-id=0-1&t=b5yWNtxpU9yxntWk-6). Student-supplied integration reference; final version and access to verify.

Keep confidential client source documents and any NDA-restricted material out of publicly accessible repositories. Use approved anonymised or synthetic evidence.
