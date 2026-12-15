# Use Case — Progress Claim & Reconciliation Management

**Owner:** Addrick Tan Kai Jie (Member 4)  
**Project:** Project 3B — Tiong Seng Contractors  
**Prototype:** [Integrated Figma](https://www.figma.com/design/h4OK3DoSxOAJfukowXnRjL/)


## 1. Business Need and Goal

### Business Need

Tiong Seng Contractors spends 2–3 days each month matching delivery records against supplier invoices and claims. Approximately 2–3% of material claims contain errors that are only discovered at month-end.

The Quantity Surveyor requires an efficient reconciliation process to reduce manual checking, identify unsupported quantities and generate monthly supplier summaries using verified delivery records.

**Source:** Tiong Seng Contractors — Project 3B Problem Statement, Page 1.


### Use Case Goal

The Progress Claim & Reconciliation module aims to:

- Automatically retrieve verified delivery records.
- Compare supplier-submitted and verified quantities.
- Identify unsupported claim quantities.
- Record supplier-confirmed corrections.
- Finalise matched progress claims.
- Maintain traceable claim history and supporting records.


## 2. Actors and Boundaries

### Actors

| Actor | Role | Responsibility |
|---|---|---|
| Quantity Surveyor (QS) | Primary actor | Generates, retrieves, saves and deletes drafts, reviews discrepancies, records supplier-confirmed corrections, finalises matched claims, accesses claim history and previews Excel exports. |
| Project Manager (PM) | Secondary actor | Reviews progress claims, views finalised claim history and accesses Excel export previews within assigned projects. |
| Supplier | External stakeholder | Provides monthly submitted claims and confirms quantity corrections externally. |

### System Dependencies

| Module | Responsibility |
|---|---|
| Purchase Order Management (Member 1) | Provides supplier names, material descriptions, units and ordered quantities through linked PO records. |
| Delivery Order Management (Member 2) | Provides delivery order records. |
| DO–PO Verification (Member 3) | Provides verified delivery records and their verification status. |
| User Management and Authentication (Member 5) | Provides authenticated and authorised access based on assigned user roles. |

### Module Boundaries

- Member 4 retrieves existing PO, DO and verification records.
- Supplier and material information is retrieved using the linked PO number.
- Verified quantities are obtained from verified DO records.
- Draft, processing, pending verification, held and unresolved DOs are excluded.
- Member 4 does not repeat DO extraction or DO–PO verification.
- Access to Progress Claims is restricted to the Quantity Surveyor and Project Manager.
- Suppliers do not have a dedicated system role. The QS records their submitted claim information.
- The Project Manager has view and export access to progress claims. Draft generation, supplier corrections, draft management and claim finalisation are restricted to the Quantity Surveyor.


## 3. Preconditions and Trigger

### Preconditions

- The Quantity Surveyor is logged in and authorised to access the Progress Claim module.
- The supplier and relevant purchase order records exist in the system.
- The supplier's submitted claim is available for reconciliation.
- The claim period and relevant material can be identified.

### Trigger

The Quantity Surveyor receives a monthly supplier claim that requires reconciliation against verified delivery records.


## 4. Main Success Flow

| Step | User Action | Expected System Response |
|---|---|---|
| 1 | The QS opens Progress Claims. | Displays the progress claims register. |
| 2 | The QS selects Generate Monthly Draft. | Displays the monthly draft form. |
| 3 | The QS selects the supplier, claim period and relevant material/PO, then enters the supplier-submitted quantity. | Records the selected details and submitted quantity. |
| 4 | The QS selects Generate Draft. | Retrieves eligible verified DOs and displays the reconciliation details. |
| 5 | The QS reviews the claimed and verified quantities. | Calculates and displays the quantity difference and supporting delivery records. |
| 6 | The QS verifies that the quantities match and selects Finalise Claim. | Displays the finalisation confirmation. |
| 7 | The QS confirms finalisation. | Saves the finalised claim and displays the completed reconciliation. |
| 8 | The QS selects Export to Excel. | Displays the detailed Excel export preview. |
| 9 | The QS accesses Claim History. | Displays previously finalised claims for review. |

Steps 8 and 9 are optional post-finalisation actions. The main reconciliation process is successfully completed at Step 7.


## 5. Alternative and Exception Flows

### Alternative Flow 1 — Resolve Quantity Mismatch

1. The system detects a difference between the claimed and verified quantities.
2. The system displays the discrepancy and supporting delivery records.
3. The QS reviews the discrepancy and obtains confirmation from the supplier if a correction is required.
4. The QS selects Record Supplier Correction.
5. The QS enters the revised quantity and supplier confirmation reference.
6. The system recalculates the quantity difference.
7. If the quantities match, the QS proceeds to finalisation.
8. If the mismatch remains unresolved, the claim is retained as a draft for further review.

### Alternative Flow 2 — Save and Resume Draft

1. The QS selects Save Draft instead of finalising the claim.
2. The system saves the current reconciliation details.
3. The QS returns to the Progress Claims register.
4. The QS reopens the saved draft when ready.
5. The QS continues the reconciliation process.

### Alternative Flow 3 — Delete Draft

1. The QS selects Delete Draft.
2. The system displays a deletion confirmation.
3. The QS confirms the deletion.
4. The system removes the draft reconciliation.
5. Existing PO, DO and verification records remain unchanged.

### Alternative Flow 4 — Cancel Action

1. The QS selects Cancel during a correction, deletion or finalisation confirmation.
2. The system closes the relevant form or confirmation.
3. No unconfirmed changes are applied.

### Alternative Flow 5 — Refresh Delivery Evidence

1. The QS selects Refresh Evidence while reviewing a draft claim.
2. The system retrieves the latest eligible verified delivery records for the selected claim.
3. The system recalculates the verified quantity and quantity difference.
4. The supplier-submitted quantity remains unchanged unless a supplier-confirmed correction is recorded.
5. Any unresolved mismatch prevents claim finalisation.

### Exception Flow 1 — Missing or Invalid Input

1. The QS attempts to generate a draft or record a correction with missing or invalid required information.
2. The system displays a validation message.
3. The system prevents the action from proceeding.
4. The QS corrects the information and retries.

### Exception Flow 2 — No Eligible Verified Deliveries

1. The system finds no eligible verified delivery records for the selected claim.
2. The system informs the QS that supporting evidence is unavailable.
3. Held and unverified deliveries are excluded from reconciliation.
4. The claim remains unresolved until supporting evidence becomes available.

### Exception Flow 3 — Attempt to Finalise an Unmatched Claim

1. The claimed and verified quantities do not match.
2. The system prevents claim finalisation.
3. The QS must resolve the discrepancy or save the claim as a draft.

**Validation Note:** These exception flows describe the intended system behaviour. Their corresponding prototype interactions require further validation before implementation.


## 6. Postconditions and Design Rules

### Successful Postconditions

- The matched progress claim is finalised and saved.
- The original and revised claim quantities, where applicable, are retained.
- Supporting verified delivery records remain traceable.
- The finalised claim is available in Claim History.
- The QS can access the Excel export preview.

### Unsuccessful Postconditions

- Unresolved claims remain as drafts if saved.
- Cancelled actions do not apply unconfirmed changes.
- Deleted drafts are removed without affecting existing PO, DO or verification records.
- Unmatched claims cannot be finalised.

### Design Rules

- Claimed quantities must originate from the supplier's submitted claim.
- Only eligible verified DOs contribute to the verified quantity.
- Draft, processing, pending verification, held and unresolved DOs must be excluded until successfully verified.
- Supplier names, material descriptions, units and ordered quantities are retrieved from linked PO records.
- Verified delivery quantities must originate from verified DO records, not ordered PO quantities.
- Quantity difference = Claimed quantity - Verified quantity.
- Quantities must be compared using consistent units of measurement.
- Supplier corrections require a reason or confirmation reference.
- Supplier corrections must be supported by genuine supplier confirmation and must not modify the original delivery evidence or reduce the claimed quantity solely to force a match.
- Claims can only be finalised when quantities match and supporting evidence is available.
- Only authorised users can access Progress Claims.
- Only draft claims can be deleted.
- Finalised claims are retained as read-only snapshots to preserve historical reconciliation records.
- Subsequent corrections to delivery records must not silently overwrite previously finalised claim snapshots.
- Claim finalisation confirms quantity reconciliation and does not constitute payment approval.


## 7. Prototype Demonstration Scenario

### Scenario — Monthly Supplier Claim with Quantity Mismatch

The Quantity Surveyor reconciles a monthly supplier claim and identifies a difference between the submitted quantity and verified delivery records.

| Field | Demonstration Data |
|---|---|
| Supplier | Meridian Steel |
| Claim Period | November 2026 |
| Claim Reference | CLM-112 |
| Material | T16 reinforcing steel |
| Purchase Order | PO-1052 |
| Delivery Order | DO-2208 |
| Original Claimed Quantity | 100 m |
| Verified Quantity | 80 m |
| Excluded Held Delivery | 30 m |
| Initial Difference | +20 m |
| Supplier-Confirmed Revised Quantity | 80 m |
| Final Difference | 0 m |

### Expected Outcome

- The system identifies the unsupported quantity of 20 m.
- The held delivery of 30 m remains excluded.
- The QS records the supplier-confirmed revised quantity.
- The system recalculates the difference to 0 m.
- The matched claim is finalised and retained in Claim History.

All quantities and records are demonstration data, not actual company transaction data.


## 8. Prototype Traceability

| Prototype Screen | Use Case Function |
|---|---|
| Progress Claims | Access and manage progress claims. |
| Generate Monthly Draft | Enter claim details and retrieve verified deliveries. |
| Reconcile Progress Claim — Mismatch | Identify and review quantity discrepancies. |
| Draft Saved | Retain unresolved claims for further review. |
| Record Supplier Correction | Record supplier-confirmed quantity revisions. |
| Reconcile Progress Claim — Matched | Review matched quantities before finalisation. |
| Matched Draft | Retain a matched claim before finalisation. |
| Confirm Finalisation | Confirm the matched reconciliation before finalising the claim. |
| Finalised Progress Claim | Review completed reconciliation details. |
| Progress Claims — Finalised | Access finalised claim records. |
| Claim History | Retrieve previously finalised claims. |
| View Finalised Claim | Review historical claim details. |
| Delete Draft Confirmation | Confirm draft deletion. |
| Excel Export — Detailed Preview | Preview reconciliation data for export. |

### User Journey

The Quantity Surveyor's journey covers accessing Progress Claims, generating a monthly draft, reviewing reconciliation results, identifying discrepancies, resolving issues, finalising claims and retrieving historical records.

Refer to the user journey map in Section 9 for the detailed user actions, system responses, pain points and design opportunities.


## 9. AI Collaboration and Refinement Record

### AI Tools Used

- ChatGPT

### AI-Assisted Sections

- Initial wireframe generation.
- User workflow planning.
- Wireframe evaluation and refinement.
- Use case documentation.
- Alternative and exception flow identification.

### Original AI Prompt

**Purpose:** Generate wireframe suggestions for the Progress Claim & Reconciliation module.

**Prompt:**

> i am adopting the role of a quantity surveyor for the company linked, i need a wireframe that will solve the issues that the company is currently facing, along with proposed additional features that i can add for more convenient functionality. here is my user journey for reference

### Original User Journey Supplied to AI

<img width="1022" height="581" alt="original_user_journey" src="https://github.com/user-attachments/assets/3c8a41ab-520b-45a3-bdc3-c2243895dadb" />

The user journey was provided as a reference to guide
AI-assisted wireframe generation, focusing on the
Quantity Surveyor's actions, pain points, system
responses and design opportunities.

### Original AI-Generated Wireframe — V3

<img width="573" height="867" alt="v3_wireframe" src="https://github.com/user-attachments/assets/c1ed96f3-13da-4416-b415-839e4d8d4f28" />

#### Detailed Evaluation of V3

**Issue 1 — Repetitive Register Screens**

<img width="1212" height="912" alt="v3_register" src="https://github.com/user-attachments/assets/fdfa7aa4-caa6-49c4-8f20-31ecf7b70725" />

Similar progress claim register states increased the number of wireframe screens.

**Issue 2 — Repetitive History Screens**

<img width="1312" height="963" alt="v3_history" src="https://github.com/user-attachments/assets/3ae68182-5aa7-4ce1-91f2-4b8e1f64bde9" />

Multiple history-related screens created opportunities to consolidate the workflow.

### Student Evaluation

- Repetitive wireframe screens.
- Excessive manual claim creation steps.
- Repetitive claim history screens.

### AI Refinement Prompt — V3 to V4

**Actual Prompt:**

> but creating a claim has to be inputted manually? i always thought it was automatic?
>
> and also if you think the v3 is not good then what do you suggest?

**Critical Evaluation:**

I questioned the manual claim creation process and assessed whether the V3 workflow could be simplified through automation.

**Refinement:**

- Introduced automated monthly draft generation.
- Retained manual input of supplier-submitted quantities.
- Automatically retrieved verified delivery records.
- Simplified repetitive workflow states.

**Justification:**

Reduce manual reconciliation effort while maintaining accurate comparison between supplier-submitted and verified quantities.


### Student-Revised Wireframe — Latest Version

<img width="1300" height="822" alt="latest_wireframe" src="https://github.com/user-attachments/assets/b99ec772-0114-483d-b10d-b19d81987c09" />

#### Refinement 1 — Consolidated Register Screens

<img width="1896" height="325" alt="latest_register" src="https://github.com/user-attachments/assets/cb0e56d7-b317-4491-a0a5-847c7b9584e0" />

Consolidated similar register screens and introduced monthly draft generation to reduce repetitive manual steps.

#### Refinement 2 — Centralised Claim History

<img width="1817" height="568" alt="latest_history1" src="https://github.com/user-attachments/assets/373c14db-8fcc-482c-ba7d-b6ff91eeb7fb" />
<img width="1157" height="718" alt="latest_history2" src="https://github.com/user-attachments/assets/e2c7aa64-479e-4cc2-b96c-604d08452d84" />

Centralised claim history to simplify navigation and improve record traceability.

### Evaluation and Refinement

| Identified Issue | Refinement | Justification |
|---|---|---|
| Repetitive wireframe screens | Consolidated similar screens. | Simplifies navigation and reduces development complexity. |
| Excessive manual claim creation steps | Automated monthly draft generation and verified DO retrieval while retaining manual supplier quantity input. | Reduces manual effort while preserving independent claim information for accurate reconciliation. |
| Repetitive claim history screens | Centralised claim history. | Improves accessibility and traceability. |

### Critical Evaluation Evidence

<img width="1003" height="177" alt="critical_evaluation" src="https://github.com/user-attachments/assets/774884a7-0d58-494d-bbd9-27ac470aa34f" />

The conversation demonstrates my evaluation of manual claim creation and consideration of improvements to simplify the reconciliation workflow.


## Appendix B — Self-Check and Peer Review

### Self-Check

- [x] Use case addresses the company's business needs.
- [x] Actors and responsibilities are accurately defined.
- [x] Preconditions and postconditions are documented.
- [x] Main success flow is documented.
- [x] Alternative and exception flows are documented.
- [x] CRUD operations are covered.
- [x] Integration requirements are confirmed with relevant members.
- [x] User journey aligns with the latest prototype.
- [x] Prototype navigation is tested.
- [x] AI-generated outputs are critically evaluated and refined.
- [x] Original prompts and refinement evidence are complete.
- [x] All screenshots and links display correctly.

### Peer Review

Peer review feedback and subsequent refinements are documented separately in PeerReview_Addrick.md.
<img width="1022" height="581" alt="original_user_journey" src="https://github.com/user-attachments/assets/968a95a3-35b9-41c3-aded-1daab49e5b3a" />
<img width="1022" height="581" alt="original_user_journey" src="https://github.com/user-attachments/assets/d97336f2-3751-464b-845f-d7ab1c7a0157" />
