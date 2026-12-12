# Delivery Order Management and AI Import

## 1. Feature Overview

| Information | Details |
|---|---|
| Project | Project 3B – Automated Delivery Order Verification and Progress Claim Reconciliation |
| Company | Tiong Seng Contractors |
| Feature Owner | Ng Peh Yee (Member 2) |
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

### 1.4 Scope and success measures

Member 2's workflow ends when a delivery order reaches **Pending Verification** or is held under **Needs Review**. A suggested purchase order match helps Site Staff check the delivery. The Quantity Surveyor makes the verification decision in Member 3's module. Member 4 uses only verified deliveries in monthly reconciliation.

The Project 3B brief sets three targets relevant to this workflow. The prototype illustrates the process. The following tests are proposed for the implemented application.

| Target from the brief | How to measure it |
|---|---|
| At least 90% OCR field accuracy | Compare extracted values **before manual correction** with independently checked values on anonymised printed and handwritten DOs. Divide correct fields by all expected fields, counting missing values as errors. |
| 70% reduction in data-entry time | Time the same set of DOs manually and with AI Import, including correction time. Divide the time saved by the original manual time. |
| Same-day mismatch flags | Compare each known mismatch's upload date with its first alert date. Count missing alerts as failures. |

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

The use cases define intended application behaviour. Section 5 identifies the clickable examples. Section 7.4 explains what the prototype simulates. Exception IDs are local to each use case, so UC01-E3 refers to the missing PO scenario.

### 3.1 UC01 – Import Delivery Order Using AI

**Primary Actor:** Site Staff

**Supporting Actor:** AI OCR Service

**Goal:** Digitise a signed delivery order and create a delivery record with accurate extracted information.

**Trigger:** Site Staff receives a signed delivery order following a material delivery.

#### Preconditions

- Site Staff is authenticated and authorised to access Delivery Orders.
- A signed delivery order is available for upload or digital capture.

#### Main Success Flow

| Step | User Action | System Response |
|---|---|---|
| 1 | Opens Delivery Orders. | Displays the Delivery Order Register. |
| 2 | Selects AI Import. | Displays available document upload options. |
| 3 | Uploads a supported PDF, JPG or PNG file. | Validates the file format and begins processing. |
| 4 | Waits for extraction to complete. | Attempts to extract the DO number, PO reference, supplier, delivery date, material description, quantity and unit. It checks for a matching PO. |
| 5 | Reviews the extracted information. | Displays the original DO next to the extracted fields. The corrected example shows the suggested PO and remaining balance. |
| 6 | Checks the extracted details against the original document. | Highlights potential discrepancies and validation issues. |
| 7 | Selects Save as Draft. | Creates and stores the delivery order draft. |
| 8 | Returns to the Delivery Order Register. | Displays the newly created record with Draft status. |

#### Alternative Flows

- **A1 – Mobile capture (Step 3):** Site Staff selects Take Photo or Choose from Gallery instead of uploading an existing file.
- **A2 – Manual correction (Step 6):** Site Staff corrects an inaccurate value against the signed DO, checks the suggested PO, then resumes at Step 7.
- **A3 – Incomplete draft (Step 7):** Site Staff saves incomplete information as a draft for later completion.
- **A4 – Direct submission (Step 7):** Site Staff submits a complete and validated delivery order directly for verification instead of saving a draft. Continue at UC03 Step 6 for submission checks, without reopening a draft.

#### Exception Flows

| ID | Exception | System Response |
|---|---|---|
| ID and step | Exception | Response and next action |
|---|---|---|
| E1 · 3 | Unsupported file | Reject the file before processing. Choose a PDF, JPG or PNG and repeat Step 3. |
| E2 · 4 | Blurry or unreadable scan | Show **Needs Review**. Select **Re-upload** and retry with a clearer copy. |
| E3 · 4–6 | No reliable PO match | Hold the DO under **Needs Review**. Show the source and reason for manual matching. Section 8.3 shows an unreadable reference. |
| E4 · 4–6 | Possible duplicate | Compare the existing DO. If this is a separate delivery, provide a reason and submit an override request. The record stays under **Needs Review** while the request is pending. |
| E5 · 4–6 | Cumulative delivery exceeds tolerance | Show the excess and hold the delivery for authorised review. See the calculation in Section 6.4. |
| E6 · 4–6 | Return or re-delivery | Hold the record until a reviewer confirms the original delivery and quantity adjustment. |
| E7 · 4 | OCR service unavailable (proposed) | Report the service failure and offer a retry. Do not submit a record or classify the image as unreadable solely because the service failed. |

#### Postconditions

- Saving creates a **Draft**. Unsupported files and service failures do not produce a submitted DO.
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
| 2 | Searches by DO number, for example DO-2208. The intended application also supports supplier-name searches. | Retrieves records matching the search criteria. |
| 3 | Reviews the search results. | Displays the DO number, supplier, delivery date, linked PO and current status. |
| 4 | Selects View on the required record. | Displays the stored delivery order details. |
| 5 | Selects View Source DO. | Displays the original delivery document for comparison. |
| 6 | Returns to the register. | Displays the delivery records without modifying their stored information. |

#### Alternative Flows

- **A1 – Status filtering (Step 2):** Site Staff filters records using All DOs, Draft, Processing, Needs Review or Pending Verification.
- **A2 – Date filtering (Step 2):** Site Staff selects a date range to retrieve relevant delivery records.
- **A3 – Supplier filtering (Step 2):** Site Staff selects a supplier to retrieve associated delivery orders.
- **A4 – Reset filters (Step 3):** Site Staff clears the applied filters to restore the complete register.
- **A5 – Review flagged records (Step 4):** Site Staff selects Review on a flagged record and checks its reason. For an unreadable scan, use Re-upload (UC01-E2). For a possible duplicate, follow UC01-E4.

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
| 4 | Corrects the quantity from 8 m to 80 m after checking the signed DO. | Updates the displayed quantity while preserving other entered information. |
| 5 | Selects Save Changes. | Updates the existing draft and displays a success notification. |
| 6 | Reopens the corrected draft and selects Submit for Verification. | Validates mandatory fields, delivery quantities and PO matching information. |
| 7 | Checks the confirmation and register status. | Changes the record status from Draft to Pending Verification and makes it available to the Quantity Surveyor. |

#### Alternative Flows

- **A1 – Save without submission (Step 5):** Site Staff saves the corrected information and retains Draft status for later submission.
- **A2 – Direct submission (Step 5):** Site Staff selects Submit for Verification immediately after correcting the information. The system applies the Step 6 checks without reopening the draft.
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

For E1–E4, correct the affected fields and retry Step 6. If the details cannot be confirmed, retain the draft. If submission exposes an unresolved PO, duplicate or quantity issue, follow UC01-E3 to E6. For E5, return to UC02 to view the submitted record.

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
- **A2 – Last draft deleted (Step 4):** If no drafts remain, the Draft count falls to zero. Opening the tab shows an empty state.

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
| BR04 | Site Staff may edit or delete saved DOs only in Draft status. Re-uploading an unreadable document and requesting a duplicate review are separate recovery actions. |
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

### 4.3 Status and claim eligibility

| Status | Meaning and available action | Eligible for claims? |
|---|---|---|
| Processing | OCR is reading the file. Wait for its result. | No |
| Draft | Site Staff can resume, correct, delete or submit after validation. | No |
| Needs Review | The record is held. Follow the displayed recovery action. Override pending is a reason within this status. | No |
| Pending Verification | The Quantity Surveyor can review the submitted DO. Site Staff can view it. | No |
| Verified | Member 3 has confirmed the delivery. Member 4 can include it for the relevant supplier and month. | Yes |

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
| Unsupported file format | AI Import → Try unsupported file → Format warning → Upload File |
| Unreadable document | Processing → Needs Review → Re-upload |
| Missing PO reference | PO Match Needs Review → Needs Review Register |
| Duplicate delivery order | Duplicate DO → Review override → Fill demo reason → Submit for Review → Needs Review (Override pending) |
| Excess delivery quantity | Delivery Quantity Mismatch → Needs Review Register |
| Return or re-delivery | Manual Review Required → Needs Review Register |
| Incorrect OCR extraction | Review AI Extraction → Correct Quantity → Save or Submit |
| Invalid mandatory fields | Try invalid details → Submit for verification → Correct information → Submit for verification |

The exception buttons in AI Import open sample scenarios. They demonstrate the intended response without performing live detection. UC01-E7 is a proposed service failure path with no corresponding Figma screen.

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

**Scenario:** Site Staff receives a signed delivery order for 80 metres of T16 reinforcing steel from Meridian Steel. The delivery order, DO-2208, references PO-1052, which contains an ordered quantity of 100 metres. Assume no earlier verified deliveries for this example.

| Stage | User Action | System Response | Pain Point | Improvement |
|---|---|---|---|---|
| 1. Access DO Register | Opens Delivery Orders and selects AI Import. | Displays the register and available upload options. | Difficulty managing scattered physical documents. | Centralised delivery record management. |
| 2. Upload Document | Uploads a photograph of the signed DO. | Validates the file format and begins processing. | Manual transcription is time-consuming. | Digital document capture reduces manual entry. |
| 3. AI Extraction | Waits for document processing. | Reads the handwritten quantity as 8 m and checks the PO reference. | Handwritten information may be misinterpreted. | Automated extraction reduces repetitive work. |
| 4. Review and Correct | Identifies that 80 m was incorrectly extracted as 8 m and corrects the quantity. | Displays the original document alongside extracted information and updates the corrected value. | Incorrect quantities could affect subsequent reconciliation. | Human review improves data accuracy. |
| 5. Validate and Match | Reviews the matching PO and corrected delivery details. | Suggests PO-1052. The corrected 80 m would leave 20 m against the 100 m order. Verification is still pending. | Manual comparison may overlook discrepancies. | Automatic matching supports early discrepancy detection. |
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
| Excess delivery | In a later scenario, 80 m is already verified. A further 30 m would bring the total to 110 m against 100 m ordered with zero tolerance. | Flags an excess of 10 m and holds the delivery. | Await authorised review and resolution. |
| Invalid information | Site Staff attempts to submit incomplete or invalid details. | Highlights validation errors and prevents submission. | Correct the information and resubmit. |
| Return or re-delivery | A delivery requires a quantity adjustment. | Flags the record for manual review. | Await confirmation of the correct adjustment. |

### 6.5 Expected Business Value

- Reduced repetitive data entry through AI-assisted extraction.
- Improved delivery record accuracy through human validation.
- Earlier identification of potential delivery discrepancies.
- Greater traceability through centralised records and status tracking.
- Reduced risk of unsupported quantities entering progress claim reconciliation.

## 7. AI Collaboration and Refinement

### 7.1 AI tools and scope of assistance

ChatGPT assisted with the requirements, use cases, validation rules, navigation mapping and user journey in Sections 1–6. It also helped evaluate the prototype, draft the explanations in Sections 7–9 and render the supplied Figma frames for comparison. Figma was used for the interactive prototype.

The AI used during design is separate from the proposed OCR service. The prototype uses sample values. No live OCR accuracy result is claimed.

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
| The missing PO scenario displayed a valid PO reference. | The same reference matched in the success example, leaving the failure unexplained. | Introduced a separate sample DO with an unreadable PO reference. | Ensures realistic and consistent exception testing. |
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

- Take Photo, Choose from Gallery and Upload File lead to a sample processing screen. A separate mobile camera flow and stacked mobile layout have not been verified.
- Search, filters, quantity edits and override reasons use predefined examples. “Fill demo reason” simulates entering a justification.
- Section 4.2 defines intended validation. The prototype demonstrates selected cases, including a missing supplier, invalid date and zero quantity. Arbitrary inputs and service outages require implementation tests.

- OCR extraction is simulated using predetermined sample data.
- The automatic processing transition represents a simulated
  workflow rather than measured processing performance.
- Record persistence across successive imports is limited
  within the prototype.
- Actual OCR accuracy and data-entry time reduction require
  testing during implementation.

## 8. Supporting Evidence

The images below are local renders of saved Figma frames from *ConstructFlow · Project 3B Base Prototype.fig* and *Tiong Seng Contractors (3).fig*. Each comparison describes the navigation used to reach the recorded state.

### 8.1 Record Traceability Refinement

**Before Refinement**

In UC01-E3, selecting **AI Import → Missing PO → Back to Delivery Orders** led to **All DOs (0)**, even though the previous screen said the DO was held. This created a risk of unresolved delivery records being overlooked.

![Flagged before](https://github.com/user-attachments/assets/23477964-9996-4a84-870a-46a405388f79)

**After Refinement**

Repeating the same path shows **Needs Review (1)** with DO-2208 and the alert **No confirmed PO**.

![Flagged after](https://github.com/user-attachments/assets/1080d86e-efbf-47ad-ad36-93f77ad3789a)

**Impact**

Improves record traceability and allows Site Staff to monitor unresolved deliveries without losing visibility of flagged records.

### 8.2 Duplicate Override Refinement

**Before Refinement**

In UC01-E4, **Duplicate DO → Review override** displayed a predetermined override reason and pending review status without allowing Site Staff to provide justification or explicitly submit a request.

![Override before](https://github.com/user-attachments/assets/8145b61f-2965-4773-8cd6-dfb29dbe0261)

**After Refinement**

The revised screen initially has no active submission link. Selecting **Fill demo reason** supplies a sample justification and enables **Submit for Review**.

![Override after](https://github.com/user-attachments/assets/3d04fec8-ab4a-4311-af7f-63edfe61494a)

Upon submission, the system displays a confirmation message and retains the delivery under Needs Review with an Override Pending status.

![Override pending](https://github.com/user-attachments/assets/f20c7274-de14-4687-85d8-8541b7c4fef5)

**Impact**

Improves accountability by requiring documented justification and prevents Site Staff from independently approving potentially duplicate deliveries. Flagged deliveries remain excluded from reconciliation until authorised review is completed.

### 8.3 Missing PO Reference Refinement

**Before Refinement**

In UC01-E3, **Missing PO → View source DO** showed PO-1052, the same reference matched in the successful example. The sample gave no reason for the failed match.

![Missing po before](https://github.com/user-attachments/assets/9b5fe9f4-ba02-42f1-8d43-c30880987994)

**After Refinement**

A separate sample delivery order was introduced with an unreadable PO reference. The PO matching status was changed to pending, and the remaining PO balance was marked as unknown.

![Missing po after](https://github.com/user-attachments/assets/5cea9518-1e4d-4cf0-b81e-7002eee2ffae)

**Impact**

Improves the accuracy and consistency of exception testing by ensuring that the source document supports the displayed warning. It also demonstrates why human review is necessary when automatic PO matching is unreliable.

### 8.4 AI Prompts and Refinement History

**AI Tool:** ChatGPT

#### 8.4.1 Earlier Wireframe Design Prompt

The following excerpt comes from earlier team design work. Its exact position in the original prompt sequence is unconfirmed.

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

#### 8.4.3 Follow-up review and decisions

An actual follow-up request to ChatGPT during the DO review was:

> i only want to care abt do first, wtv that needs to be fulfiled in ai import, do, is it completed?

The review focused on the Site Staff path. Sections 8.1–8.3 compare the earlier and revised outputs. The design retained manual correction because a plausible positive value such as 8 m can still be wrong. It also kept duplicate approval separate from the request. A reason explains why a shipment may be legitimate, but only an authorised reviewer can clear the flag.

#### 8.4.4 Review of the AI-assisted use case draft

| Earlier AI draft | Revised documentation | Reason for the change |
|---|---|---|
| “The AI OCR service is available.” | UC01-E7 specifies an unavailable-service response as a proposed requirement. | Distinguishes a service failure from an unreadable document. |
| “Enter Justification” in the prototype navigation | Section 5.3 names the actual **Fill demo reason** action. | A preset value cannot demonstrate free-text validation. |
| “Extracts delivery details and suggests PO-1052 as a matching purchase order.” | Section 6.2 separates the initial 8 m extraction from the corrected 80 m comparison. | Makes the human check and the timing of the PO suggestion explicit. |

### 8.5 Review record

The checks below are based on saved prototype connections and frame content. They were AI-assisted and do not establish live application behaviour.

| Check | Evidence and outcome |
|---|---|
| Can Site Staff lose sight of a held DO after returning to the register? | The revised missing PO path retains one record in Needs Review (Section 8.1). |
| Can an override request count as approval? | Submission leaves the flag active and the DO held (Section 8.2). |
| Does correction create a second delivery? | The update example retains DO-2208 and shows 80 m. Persistent storage still requires testing. |
| Does the role match the action? | The Site Staff path exposes import and draft management. The QS and Project Manager DO views hide AI Import. |

**Peer review:** No peer approval is claimed in this document. Record actual feedback, the resulting changes and the review outcome in `PeerReview_PehYee.md` before submission.

## 9. References

1. Tiong Seng Contractors. Project 3B – Automated Delivery Order Verification and Progress Claim Reconciliation. SCCCI Proof-of-Concept Problem Statements.

2. Nanyang Polytechnic. Web Development Project Guidebook (26S2). Project requirements and Week 9 Proposal Presentation assessment rubric.

3. Project 3B Team. [Tiong Seng Contractors – Integrated Figma Prototype](https://www.figma.com/proto/h4OK3DoSxOAJfukowXnRjL/Tiong-Seng-Contractors?node-id=1-2973).

4. OpenAI. ChatGPT. AI-assisted requirements analysis, use case development, wireframe generation, critical evaluation and prototype refinement. December 2026.

