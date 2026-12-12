# Delivery Order Management and AI Import

## 1. Feature Overview

| Information | Details |
|---|---|
| Project | Project 3B – Automated Delivery Order Verification and Progress Claim Reconciliation |
| Company | Tiong Seng Contractors |
| Feature Owner | Peh Yee (Member 2) |
| Primary User | Site Staff |

### 1.1 Business Problem

Site staff receive delivery orders (DOs) in various formats, including physical documents, scanned copies and photographs containing handwritten information.

Manually entering delivery details is time-consuming and increases the risk of transcription errors, duplicate records and undetected discrepancies. These issues may affect subsequent delivery verification and monthly progress claim reconciliation.

### 1.2 Proposed Solution

The system uses AI-assisted Optical Character Recognition (OCR) to extract delivery details from uploaded documents.

Site staff can review and correct extracted information, manage delivery order drafts and submit completed records for verification. The system also suggests matching purchase orders (POs) and flags potential discrepancies for review.

### 1.3 Objectives

- Reduce manual data entry.
- Minimise transcription errors through human review.
- Identify duplicate deliveries and PO mismatches early.
- Improve delivery record traceability through status tracking.
- Support accurate verification and progress claim reconciliation.

## 2. Actors and Responsibilities

### 2.1 Primary Actor

| Actor | Responsibilities |
|---|---|
| Site Staff | Upload signed delivery orders, review and correct extracted information, manage drafts, submit completed records for verification and monitor delivery statuses. |

### 2.2 Supporting Actors

| Actor | Responsibilities |
|---|---|
| AI OCR Service | Extract delivery information from uploaded documents and photographs. |
| Quantity Surveyor | View submitted delivery orders, verify deliveries against purchase orders and resolve discrepancies through the verification module. |
| Project Manager | Monitor delivery records and verification statuses through read-only access. |

### 2.3 Related System Modules

| Module | Interaction |
|---|---|
| Purchase Order Management (Member 1) | Provides purchase order records for preliminary matching and discrepancy detection. |
| DO–PO Verification (Member 3) | Receives submitted delivery orders for verification and discrepancy resolution. |
| Progress Claim Reconciliation (Member 4) | Uses verified delivery records for monthly claim reconciliation. |
| Authentication and Access Management (Member 5) | Controls access to delivery order functions according to assigned roles. |


## 3. Detailed Use Cases

### 3.1 UC01 – Import Delivery Order Using AI

**Primary Actor:** Site Staff

**Supporting Actor:** AI OCR Service

**Goal:** Digitise a signed delivery order and create a delivery record with accurate extracted information.

**Trigger:** Site Staff receives a signed delivery order following a material delivery.

#### Preconditions

- Site Staff is authenticated and authorised to access Delivery Orders.
- A signed delivery order is available for upload or digital capture.
- The AI OCR service is available.

#### Main Success Flow

| Step | User Action | System Response |
|---|---|---|
| 1 | Opens Delivery Orders. | Displays the Delivery Order Register. |
| 2 | Selects AI Import. | Displays available document upload options. |
| 3 | Uploads a supported PDF, JPG or PNG file. | Validates the file format and begins processing. |
| 4 | Waits for extraction to complete. | Extracts the DO number, PO reference, supplier, delivery date, material description, quantity and unit. |
| 5 | Reviews the extracted information. | Displays the original DO alongside extracted information and suggested PO matches. |
| 6 | Checks the extracted details against the original document. | Highlights potential discrepancies and validation issues. |
| 7 | Selects Save as Draft. | Creates and stores the delivery order draft. |
| 8 | Returns to the Delivery Order Register. | Displays the newly created record with Draft status. |

#### Alternative Flows

- **A1 – Mobile capture (Step 3):** Site Staff selects Take Photo or Choose from Gallery instead of uploading an existing file.
- **A2 – Manual correction (Step 6):** Site Staff corrects an inaccurate extracted value before saving.
- **A3 – Incomplete draft (Step 7):** Site Staff saves incomplete information as a draft for later completion.
- **A4 – Direct submission (Step 7):** Site Staff submits a complete and validated delivery order directly for verification instead of saving a draft.

#### Exception Flows

| ID | Exception | System Response |
|---|---|---|
| E1 | Unsupported file format | Rejects the file and prompts the user to upload a supported format. |
| E2 | Blurry or unreadable document | Flags the record as Needs Review and allows re-upload. |
| E3 | Missing or unreadable PO reference | Flags the record for manual PO matching review. |
| E4 | Duplicate delivery order | Flags the duplicate and requires justification before an override request can be submitted for review. |
| E5 | Excess delivery quantity | Generates an over-delivery alert and holds the record for review. |
| E6 | Return or re-delivery detected | Flags the record for manual review of the quantity adjustment. |

#### Postconditions

- A successfully saved delivery order is stored with Draft status.
- A directly submitted delivery order receives Pending Verification status.
- Unresolved exceptions requiring human review remain under Needs Review.
- Unverified delivery records are excluded from progress claim reconciliation.

### 3.2 UC02 – Search and View Delivery Orders

**Primary Actor:** Site Staff

**Goal:** Locate and retrieve existing delivery orders to review delivery information and monitor processing or verification status.

**Trigger:** Site Staff needs to locate or check the status of a delivery order.

#### Preconditions

- Site Staff is authenticated and authorised to access Delivery Orders.
- The Delivery Order Register is accessible.

#### Main Success Flow

| Step | User Action | System Response |
|---|---|---|
| 1 | Opens Delivery Orders. | Displays the Delivery Order Register with existing records and status counts. |
| 2 | Searches using a DO number or supplier name. | Retrieves records matching the search criteria. |
| 3 | Reviews the search results. | Displays the DO number, supplier, delivery date, linked PO and current status. |
| 4 | Selects View on the required record. | Displays the stored delivery order details. |
| 5 | Selects View Source DO. | Displays the original delivery document for comparison. |
| 6 | Returns to the register. | Displays the delivery records without modifying their stored information. |

#### Alternative Flows

- **A1 – Status filtering (Step 2):** Site Staff filters records using All DOs, Draft, Processing, Needs Review or Pending Verification.
- **A2 – Date filtering (Step 2):** Site Staff selects a date range to retrieve relevant delivery records.
- **A3 – Supplier filtering (Step 2):** Site Staff selects a supplier to retrieve associated delivery orders.
- **A4 – Reset filters (Step 3):** Site Staff clears the applied filters to restore the complete register.
- **A5 – Review flagged records (Step 4):** Site Staff opens a flagged delivery order to review the reason and available corrective actions.

#### Exception Flows

| ID | Exception | System Response |
|---|---|---|
| E1 | No matching records | Displays an empty result and allows the user to adjust or reset filters. |
| E2 | No records under the selected status | Displays an empty state with the corresponding zero record count. |

#### Postconditions

- The requested delivery order information is displayed when available.
- Existing delivery records and statuses remain unchanged during retrieval.
- Site Staff can proceed to edit or delete eligible drafts.

### 3.3 UC03 – Edit and Submit Delivery Order

**Primary Actor:** Site Staff

**Goal:** Correct inaccurate or incomplete delivery information and submit a validated delivery order for verification.

**Trigger:** Site Staff identifies incorrect or incomplete information in a saved delivery order draft.

#### Preconditions

- Site Staff is authenticated and authorised to manage delivery orders.
- An existing delivery order with Draft status is available.
- The original delivery document is accessible for comparison.

#### Main Success Flow

| Step | User Action | System Response |
|---|---|---|
| 1 | Opens the Draft tab in the Delivery Order Register. | Displays saved delivery order drafts. |
| 2 | Selects Edit on the required draft. | Displays editable delivery information alongside the original document. |
| 3 | Compares the extracted information against the original DO. | Displays previously saved values for review. |
| 4 | Corrects the extracted quantity from 8 m to 80 m. | Updates the displayed quantity while preserving other entered information. |
| 5 | Selects Save Changes. | Updates the existing draft and displays a success notification. |
| 6 | Reopens the corrected draft and selects Submit for Verification. | Validates mandatory fields, delivery quantities and PO matching information. |
| 7 | Reviews the submission confirmation. | Changes the record status from Draft to Pending Verification and makes it available to the Quantity Surveyor. |

#### Alternative Flows

- **A1 – Save without submission (Step 5):** Site Staff saves the corrected information and retains Draft status for later submission.
- **A2 – Direct submission (Step 5):** Site Staff selects Submit for Verification immediately after correcting the information. The system continues with validation.
- **A3 – Cancel editing (Step 4):** Site Staff cancels the changes and returns to the previously saved draft.
- **A4 – Complete incomplete draft (Step 4):** Site Staff enters previously missing mandatory information before submission.

#### Exception Flows

| ID | Exception | System Response |
|---|---|---|
| E1 | Missing mandatory information | Prevents submission and highlights the required fields. |
| E2 | Invalid delivery date | Displays a validation message and requires a valid date. |
| E3 | Zero or negative delivery quantity | Prevents submission and requires a quantity greater than zero. |
| E4 | Uncorrected OCR quantity discrepancy | Highlights the discrepancy and prompts the user to correct the quantity while preserving other entered information. |
| E5 | Attempt to edit an already submitted DO | Restricts editing by providing read-only access to the submitted record. |

#### Postconditions

- Successfully saved changes update the existing record without creating a duplicate.
- Successfully submitted records receive Pending Verification status.
- Submitted records become read-only for Site Staff.
- Records with unresolved validation errors cannot be submitted.
- Submitted records remain excluded from progress claim reconciliation until verified.

### 3.4 UC04 – Delete Delivery Order Draft

**Primary Actor:** Site Staff

**Goal:** Remove an unwanted or incorrectly created delivery order draft to maintain accurate delivery records.

**Trigger:** Site Staff identifies a draft that is no longer required.

#### Preconditions

- Site Staff is authenticated and authorised to manage delivery orders.
- A delivery order with Draft status exists.
- The delivery order has not been submitted for verification.

#### Main Success Flow

| Step | User Action | System Response |
|---|---|---|
| 1 | Opens the Draft tab in the Delivery Order Register. | Displays existing delivery order drafts. |
| 2 | Identifies the unwanted draft and selects Delete. | Displays a confirmation dialog identifying the selected DO number and warning that deletion cannot be undone. |
| 3 | Selects Delete Draft to confirm. | Deletes the selected draft and displays a success notification. |
| 4 | Reviews the updated register. | Removes the deleted record from the register and updates the relevant status counts. |

#### Alternative Flows

- **A1 – Cancel deletion (Step 3):** Site Staff selects Cancel. The system closes the confirmation dialog and retains the original draft.
- **A2 – Last draft deleted (Step 4):** If no drafts remain, the system displays an empty Draft tab with a zero record count.

#### Exception Flows

| ID | Exception | System Response |
|---|---|---|
| E1 | Delivery order is already submitted | Restricts deletion by removing the Delete action from submitted records. |
| E2 | Delivery order is held for review | Prevents deletion through the draft management workflow to preserve unresolved delivery records. |

#### Postconditions

- The selected draft is removed following successful confirmation.
- The register and status counts are updated.
- Cancelling deletion leaves the original record unchanged.
- Existing purchase orders and other delivery records remain unaffected.

## 4. Business Rules and Validation

### 4.1 Business Rules

| ID | Business Rule |
|---|---|
| BR01 | Only authorised Site Staff can import, create, edit, delete and submit delivery order drafts. |
| BR02 | AI-extracted information must be reviewed by Site Staff before submission. |
| BR03 | Incomplete delivery orders may be saved as drafts but cannot be submitted for verification. |
| BR04 | Only delivery orders with Draft status can be edited or deleted by Site Staff. |
| BR05 | Potential duplicate delivery orders are identified using the supplier and DO number. |
| BR06 | Duplicate override requests require justification and remain under review until an authorised reviewer resolves them. |
| BR07 | Delivery orders without a reliable PO match must be flagged for human review. |
| BR08 | Cumulative delivery quantities exceeding the ordered quantity and permitted tolerance must be flagged for review. |
| BR09 | Returns and re-deliveries require human review to prevent incorrect quantity adjustments. |
| BR10 | Successfully submitted delivery orders receive Pending Verification status. |
| BR11 | Only verified delivery orders are eligible for progress claim reconciliation. |
| BR12 | The Project Manager and Quantity Surveyor have read-only access within the Delivery Order Management module. |

### 4.2 Input Validation

| Field | Validation Requirement | System Response |
|---|---|---|
| Uploaded document | PDF, JPG or PNG format | Reject unsupported formats and request another file. |
| Document readability | Information must be sufficiently legible for extraction. | Flag unreadable documents and allow re-upload. |
| DO number | Required before submission. | Highlight missing DO number. |
| Supplier | Required before submission. | Prompt the user to select a supplier. |
| Delivery date | Must be a valid date. | Display an invalid date message. |
| Material description | Required before submission. | Highlight missing material information. |
| Delivered quantity | Must be numeric and greater than zero. | Reject invalid quantities and request correction. |
| Unit | Required before submission. | Prompt the user to provide a unit. |
| PO reference | Must have a reliable match before normal submission. | Flag unmatched records for human review. |
| Override justification | Required when requesting a duplicate override. | Disable submission until a reason is provided. |

## 5. CRUD Mapping and Wireframe Traceability

### 5.1 CRUD Mapping

| Operation | Use Case | User Action | Expected Outcome |
|---|---|---|---|
| Create | UC01 | Import a delivery order and select Save as Draft. | A new delivery order record is created. |
| Retrieve | UC02 | Search, filter and view delivery orders. | Existing delivery information is displayed. |
| Update | UC03 | Edit extracted information and save changes or submit for verification. | The existing record is updated without duplication. |
| Delete | UC04 | Select Delete and confirm draft deletion. | The selected draft is removed from the register. |

### 5.2 Wireframe Traceability

The following table maps each use case to its corresponding screens and interactions within the integrated Figma prototype.

| Use Case | Figma Screens and Navigation |
|---|---|
| UC01 – Import Delivery Order | Delivery Orders → AI Import → Processing → Review AI Extraction → Save as Draft → Delivery Order Register |
| UC02 – Search and View Delivery Orders | Delivery Order Register → Search or Filter → View → View Source DO |
| UC03 – Edit and Submit Delivery Order | Draft → Edit → Correct Information → Save Changes → Edit → Submit for Verification → Pending Verification |
| UC04 – Delete Delivery Order Draft | Draft → Delete → Delete Draft Confirmation → Updated Register |

### 5.3 Exception Flow Traceability

| Exception Scenario | Prototype Response |
|---|---|
| Unsupported file format | AI Import → Unsupported Format → Retry Upload |
| Unreadable document | Processing → Needs Review → Re-upload |
| Missing PO reference | PO Match Needs Review → Needs Review Register |
| Duplicate delivery order | Duplicate Detected → Review Override → Enter Justification → Submit for Review → Override Pending |
| Excess delivery quantity | Delivery Quantity Mismatch → Needs Review Register |
| Return or re-delivery | Manual Review Required → Needs Review Register |
| Incorrect OCR extraction | Review AI Extraction → Correct Quantity → Save or Submit |
| Invalid mandatory fields | Validation Errors → Correct Information → Resubmit |

### 5.4 Prototype Reference

[View Integrated Figma Prototype](https://www.figma.com/proto/h4OK3DoSxOAJfukowXnRjL/Tiong-Seng-Contractors?node-id=1-2973)

Select the Site Staff demo role to access the Delivery Order Management and AI Import workflow.

## 6. Detailed User Journey

### 6.1 User Profile

| Attribute | Description |
|---|---|
| Primary User | Site Staff |
| Context | Receiving construction materials at a project site. |
| Goal | Digitise and submit accurate delivery orders for verification. |
| Pain Points | Manual data entry, handwritten information, duplicate deliveries and difficulty tracking delivery statuses. |
| Desired Outcome | Accurate, traceable delivery records with reduced manual effort. |

### 6.2 Main User Journey

**Scenario:** Site Staff receives a signed delivery order for 80 metres of T16 reinforcing steel from Meridian Steel. The delivery order, DO-2208, references PO-1052, which contains an ordered quantity of 100 metres.

| Stage | User Action | System Response | Pain Point | Improvement |
|---|---|---|---|---|
| 1. Access DO Register | Opens Delivery Orders and selects AI Import. | Displays the register and available upload options. | Difficulty managing scattered physical documents. | Centralised delivery record management. |
| 2. Upload Document | Uploads a photograph of the signed DO. | Validates the file format and begins processing. | Manual transcription is time-consuming. | Digital document capture reduces manual entry. |
| 3. AI Extraction | Waits for document processing. | Extracts delivery details and suggests PO-1052 as a matching purchase order. | Handwritten information may be misinterpreted. | Automated extraction reduces repetitive work. |
| 4. Review and Correct | Identifies that 80 m was incorrectly extracted as 8 m and corrects the quantity. | Displays the original document alongside extracted information and updates the corrected value. | Incorrect quantities could affect subsequent reconciliation. | Human review improves data accuracy. |
| 5. Validate and Match | Reviews the matching PO and corrected delivery details. | Identifies a partial delivery of 80 m against 100 m ordered, with 20 m remaining. | Manual comparison may overlook discrepancies. | Automatic matching supports early discrepancy detection. |
| 6. Submit and Track | Selects Submit for Verification and checks the register. | Updates the status to Pending Verification and makes the record available to the Quantity Surveyor. | Difficulty tracking submitted documents. | Status tracking improves visibility and accountability. |

### 6.3 Alternative User Journeys

| Scenario | User Journey | Expected Outcome |
|---|---|---|
| Save an incomplete draft | Import DO → Review information → Save as Draft → Resume editing later | Incomplete information is retained without premature submission. |
| Correct a saved draft | Open Draft → Edit → Correct information → Save Changes | Existing delivery information is updated accurately. |
| Retrieve an existing DO | Open Register → Apply filters → View DO → View Source DO | The user retrieves the required delivery information. |
| Delete an unwanted draft | Open Draft → Delete → Confirm Deletion | The unwanted draft is removed. |
| Cancel deletion | Open Draft → Delete → Cancel | The original draft remains unchanged. |

### 6.4 Exception User Journeys

| Scenario | User Experience | System Response | Recovery or Next Action |
|---|---|---|---|
| Blurry photograph | Site Staff uploads an unreadable image. | Marks the record as Needs Review. | Upload a clearer photograph. |
| Missing PO reference | The PO reference cannot be reliably extracted. | Flags the delivery for human review. | Await manual matching review. |
| Duplicate delivery | A previously recorded DO number is detected for the same supplier. | Displays a duplicate warning. | Provide justification and submit an override request if legitimate. |
| Excess delivery | A new delivery of 30 m brings the cumulative quantity to 110 m against an order of 100 m with zero tolerance. | Flags an excess of 10 m and holds the delivery. | Await authorised review and resolution. |
| Invalid information | Site Staff attempts to submit incomplete or invalid details. | Highlights validation errors and prevents submission. | Correct the information and resubmit. |
| Return or re-delivery | A delivery requires a quantity adjustment. | Flags the record for manual review. | Await confirmation of the correct adjustment. |

### 6.5 Expected Business Value

- Reduced repetitive data entry through AI-assisted extraction.
- Improved delivery record accuracy through human validation.
- Earlier identification of potential delivery discrepancies.
- Greater traceability through centralised records and status tracking.
- Reduced risk of unsupported quantities entering progress claim reconciliation.

## 7. AI Collaboration and Refinement

### 7.1 Use of Generative AI

**AI Tool Used:** ChatGPT

**Prototyping Tool:** Figma

Generative AI was used to assist with:

- Developing use cases and user journey descriptions.
- Generating initial wireframe designs.
- Identifying workflow inconsistencies and missing interactions.
- Evaluating exception handling and CRUD coverage.
- Suggesting improvements to the prototype.

### 7.2 Critical Evaluation of AI-Generated Wireframes

The initial AI-generated prototype contained several workflow
limitations that could affect usability, data accuracy and
delivery record traceability.

The following table documents the identified limitations,
their potential impact and the refinements introduced.

| Initial Limitation | Potential Impact | Refinement Made | Justification |
|---|---|---|---|
| Flagged delivery records disappeared when returning to the register. | Unresolved deliveries could be overlooked. | Retained flagged records under Needs Review. | Improves traceability and ensures outstanding issues remain visible. |
| Duplicate override lacked justification and submission steps. | Duplicate records could be handled without sufficient accountability. | Required an override reason and submission for authorised review. | Prevents Site Staff from independently bypassing duplicate checks. |
| The missing PO scenario displayed a valid PO reference. | The exception scenario contradicted the source document. | Introduced a separate sample DO with an unreadable PO reference. | Ensures realistic and consistent exception testing. |
| OCR processing required manual navigation. | Created an unnecessary interaction during an automated process. | Introduced an automatic 1.5-second prototype transition. | Simulates automated document processing more realistically. |
| Quantity validation replaced previously entered information with unrelated errors. | Users could become confused or repeat data entry unnecessarily. | Preserved existing information while highlighting the specific quantity discrepancy. | Improves error recovery and reduces unnecessary rework. |
| Search and filter controls were initially non-interactive. | Users could not demonstrate record retrieval effectively. | Added interactive search, date and supplier filter examples. | Improves usability and demonstrates Retrieve functionality. |

### 7.3 Design Decisions and Justification

#### Human Review of AI Extraction

AI-generated information may contain inaccuracies, particularly
when processing handwritten quantities. The refined design
allows Site Staff to compare extracted information against
the original document before submission.

For example, an incorrectly extracted quantity of 8 m can
be corrected to 80 m before verification, reducing the risk
of inaccurate delivery records affecting reconciliation.

#### Controlled Duplicate Override

Potential duplicate deliveries require justification and
authorised review. Submitting an override request does not
automatically approve the delivery.

This maintains accountability while accommodating legitimate
deliveries where document references may have been reused.

#### Restricting Changes After Submission

Editing and deletion are restricted to draft delivery orders.
Submitted records become read-only for Site Staff to preserve
record integrity during verification.

### 7.4 Prototype Limitations

- OCR extraction is simulated using predetermined sample data.
- The automatic processing transition represents a simulated
  workflow rather than measured processing performance.
- Record persistence across successive imports is limited
  within the prototype.
- Actual OCR accuracy and data-entry time reduction require
  testing during implementation.

## 8. Supporting Evidence

### 8.1 Record Traceability Refinement

**Before Refinement**

After identifying a missing PO reference, the original prototype returned users to an empty Delivery Order Register. This created a risk of unresolved delivery records being overlooked.

<img width="2560" height="1560" alt="flagged_before" src="https://github.com/user-attachments/assets/23477964-9996-4a84-870a-46a405388f79" />


**After Refinement**

The refined prototype retains the flagged delivery order under Needs Review, displays the reason for the exception and provides an in-app alert.

<img width="2560" height="1560" alt="flagged_after" src="https://github.com/user-attachments/assets/1080d86e-efbf-47ad-ad36-93f77ad3789a" />


**Impact**

Improves record traceability and allows Site Staff to monitor unresolved deliveries without losing visibility of flagged records.

### 8.2 Duplicate Override Refinement

**Before Refinement**

The original prototype displayed a predetermined override reason and pending review status without allowing Site Staff to provide justification or explicitly submit a request.

<img width="2560" height="1560" alt="override_before" src="https://github.com/user-attachments/assets/8145b61f-2965-4773-8cd6-dfb29dbe0261" />

**After Refinement**

The refined prototype requires Site Staff to provide an override justification before enabling submission for review.

<img width="2560" height="1560" alt="override_after" src="https://github.com/user-attachments/assets/3d04fec8-ab4a-4311-af7f-63edfe61494a" />
Upon submission, the system displays a confirmation message and retains the delivery under Needs Review with an Override Pending status.

<img width="2560" height="1560" alt="override_pending" src="https://github.com/user-attachments/assets/f20c7274-de14-4687-85d8-8541b7c4fef5" />

**Impact**

Improves accountability by requiring documented justification and prevents Site Staff from independently approving potentially duplicate deliveries. Flagged deliveries remain excluded from reconciliation until authorised review is completed.

### 8.3 Missing PO Reference Refinement

**Before Refinement**

The original missing PO scenario displayed a source document containing a valid PO reference (PO-1052), contradicting the system's warning that no reliable PO match was found.

<img width="2560" height="1560" alt="missing_po_before" src="https://github.com/user-attachments/assets/9b5fe9f4-ba02-42f1-8d43-c30880987994" />

**After Refinement**

A separate sample delivery order was introduced with an unreadable PO reference. The PO matching status was changed to pending, and the remaining PO balance was marked as unknown.

<img width="2560" height="1560" alt="missing_po_after" src="https://github.com/user-attachments/assets/5cea9518-1e4d-4cf0-b81e-7002eee2ffae" />

**Impact**

Improves the accuracy and consistency of exception testing by ensuring that the source document supports the displayed warning. It also demonstrates why human review is necessary when automatic PO matching is unreliable.

### 8.4 AI Prompts and Refinement History

**AI Tool:** ChatGPT

#### 8.4.1 Earlier Wireframe Design Prompt

The following prompt excerpt was used during the development of the integrated wireframe.

> M2 — Delivery Order Management & AI Extraction. Preserve the DO register. Add single-file upload, mobile photo capture, processing, side-by-side source and extracted-field review on desktop, stacked review on mobile, manual correction, save/submit, failure recovery and draft deletion. Make it clear that confirming extracted fields sends the DO for verification.

**AI-Generated Output**

The AI-assisted wireframe included delivery order registration, document uploading, extraction review, manual correction and submission workflows.

#### 8.4.2 Critical Evaluation and Refinement

Further evaluation of the generated prototype identified inconsistencies in record retention, duplicate override handling and missing PO scenarios.

**Summary of Refinement Requests**

- Retain flagged delivery records under Needs Review.
- Require justification before submitting duplicate override requests.
- Correct the missing PO scenario using an unreadable reference.
- Automate processing transitions.
- Preserve existing information during validation errors.
- Improve search and filtering interactions.

#### 8.4.3 Evaluation of Final Output

The revised prototype demonstrates improved record traceability, exception handling and workflow consistency.

AI-generated suggestions were evaluated against the business requirements and existing user journey. Refinements were prioritised according to their impact on data accuracy, usability and accountability.

The before-and-after comparisons in Sections 8.1 to 8.3 demonstrate the resulting improvements.

## 9. References

1. Tiong Seng Contractors. Project 3B – Automated Delivery Order Verification and Progress Claim Reconciliation. SCCCI Proof-of-Concept Problem Statements.

2. Nanyang Polytechnic. Web Development Project Guidebook (26S2). Project requirements and Week 9 Proposal Presentation assessment rubric.

3. Project 3B Team. [Tiong Seng Contractors – Integrated Figma Prototype](https://www.figma.com/proto/h4OK3DoSxOAJfukowXnRjL/Tiong-Seng-Contractors?node-id=1-2973).

4. OpenAI. ChatGPT. AI-assisted requirements analysis, use case development, wireframe generation, critical evaluation and prototype refinement. December 2026.

