# Delivery Order Management and AI Import

Examples use synthetic delivery records.

## 1. Feature Overview

| Information | Details |
|---|---|
| Project | Project 3B – Automated Delivery Order Verification and Progress Claim Reconciliation |
| Company | Tiong Seng Contractors |
| Feature Owner | Ng Peh Yee (Member 2) |
| Primary User | Site Staff |

### 1.1 Business Problem

The HQ contract team issues a purchase order (PO). On site, an engineer receives the goods, signs the delivery order (DO) and sends a photograph by WhatsApp or email. A contract officer reads the document and re-enters the details into Excel sheets organised by material and month. Staff then reconcile supplier claims at month-end.

Tiong Seng handles more than 100 DOs per month. The client estimates that discrepancies in roughly 2–3% of **claims** surface only at month-end. Separate PO, DO and claim files make it difficult to trace a disputed quantity. A missed discrepancy can delay certification or cause overpayment or underpayment.

Company POs use a standard selectable-text PDF. Supplier DOs vary in layout and may be scanned PDFs or phone images with handwritten quantities. Member 2 handles the signed DO. Member 1 supplies the PO record used for matching. See references 1 and 5.

### 1.2 Proposed Solution

The system uses AI-assisted Optical Character Recognition (OCR) to extract delivery details from uploaded documents.

Site staff can review and correct extracted information, manage delivery order drafts and submit completed records for verification. The system also suggests matching purchase orders and flags potential discrepancies for review.

### 1.3 Objectives

- Reduce manual data entry.
- Minimise transcription errors through human review.
- Identify duplicate deliveries and PO mismatches early.
- Improve delivery record traceability through status tracking.
- Support accurate verification and progress claim reconciliation.

### 1.4 Scope and success measures

**Member 2 owns intake.** Site Staff capture a signed DO, check the extracted fields against the original, save or manage a draft, and submit a valid record. The system can suggest a PO. Site Staff may request review of a discrepancy. They cannot verify their own delivery, approve an override or finalise a claim.

**Handoff.** A submitted DO appears as **Pending Verification**. Member 3 handles verification outcomes and Quantity Surveyor (QS) investigation. A document that requires a clearer scan stays with Site Staff for re-upload. A business discrepancy stays under **Needs Review** for the QS. Member 4 includes only verified quantities in monthly supplier reconciliation.

**Evidence key.** Sections 3–4 define required behaviour. Section 5 maps the saved prototype paths. Proposed paths and open issues are identified explicitly. The walkthrough in Section 6 uses one delivery at a time.

The Project 3B brief sets three targets relevant to this workflow. The prototype illustrates the process. The following tests are proposed for the implemented application.

| Target from the brief | How to measure it |
|---|---|
| At least 90% OCR field accuracy | Compare extracted values **before manual correction** with independently checked values on anonymised printed and handwritten DOs. Divide correct fields by all expected fields, counting missing values as errors. |
| 70% reduction in data-entry time | Time the same set of DOs manually and with AI Import, including correction time. Divide the time saved by the original manual time. |
| Same-day mismatch flags | Compare each known mismatch's upload date with its first alert date. Count missing alerts as failures. |

## 2. Actors and Responsibilities

### 2.1 Primary Actor

The prototype uses **Site Staff** for the site engineer or storekeeper responsible for recording a signed delivery. In the current process, a contract officer rekeys the document. The proposed workflow moves the first data check to the site. The contract officer and supplier are business stakeholders, with no separate login in this module.

| Actor | Responsibilities |
|---|---|
| Site Staff | Upload signed delivery orders, review and correct extracted information, manage drafts, submit completed records for verification and monitor delivery statuses. |

### 2.2 Supporting Actors

| Actor | Responsibilities |
|---|---|
| AI OCR Service | Extract delivery information from uploaded documents and photographs. |
| Quantity Surveyor | View delivery records, review held discrepancies and duplicate override requests, and verify eligible deliveries against purchase orders in Member 3’s module. |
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
| 2 | Selects **AI Import**. | Offers **Take Photo**, **Choose from Gallery** and **Upload File**. Separate test controls simulate exceptions. |
| 3 | Selects **Upload File** and chooses the signed DO-2208.pdf. | Checks the file type and opens **Confirm Delivery Order document** with the selected file details. |
| 4 | Checks all pages, handwriting and the PO reference, then selects **Confirm and extract**. | Shows **Extracting Delivery Order**. OCR reads the DO number, supplier, date, material, quantity, unit and PO reference. The system starts the preliminary checks in **UC05** using the extracted fields. |
| 5 | Reviews the suggested match on **Review AI Extraction**. | The sample shows Meridian Steel, DO-2208, 18 Nov 2026, T16 reinforcing steel and 80 m. The exact PO reference suggests PO-1052. |
| 6 | Selects **View source DO**, checks the signed document and chooses **Back to extraction review**. | Restores the review screen. The sample shows 80 m against 100 m ordered, leaving 20 m if verified. |
| 7 | Selects **Save as Draft**. | Creates one draft and returns to the register. |
| 8 | Checks the saved row and Draft count. | Shows DO-2208 as **Draft** with the saved quantity of 80 m. |

#### Alternative Flows

- **A1 – Photo input (Step 3).** Take Photo opens a simulated capture preview. Choose from Gallery opens a selected-photo preview. Both show DO-2208.jpg and continue at Step 4.
- **A2 – Replace or cancel (Step 4).** Choose another document, retake the photo or select Cancel. Each returns to AI Import without creating a record.
- **A3 – Correct a reading (Step 6).** If the extracted value differs from the signed DO, correct it and review the match again. The separate Test handwriting scenario demonstrates this with 8 m and 80 m.
- **A4 – Save incomplete information (Step 7).** Save as Draft and resume through UC03-A4. Missing required fields block submission.
- **A5 – Submit directly (Step 7).** Select Submit for verification instead of saving. Apply UC03 Step 6 checks to the current record and continue to Step 7 of UC03 without reopening a draft.
- **A6 – Replace the source (Steps 5–6).** Select Re-upload to return to AI Import and choose the correct document.

- **A7 – Suggested PO without a readable reference (Steps 4–6, simulated).** Compare the available supplier, material, measure and unit, date and address. If one candidate is plausible, display its PO number, the matching fields and any uncertainty. Keep the original reference marked unreadable. Send the suggestion for QS confirmation under Needs Review. If several candidates are plausible or none is reliable, use E3. An exact reference never overrides a conflicting field (E8).

#### Exception Flows

| ID and step | Exception | Response and next action |
|---|---|---|
| E1 · 3 | Unsupported file | Reject the file before processing. Choose a PDF, JPG or PNG and repeat Step 3. |
| E2 · 4 | Blurry or unreadable scan | Show **Needs Review**. Select **Re-upload** and retry with a clearer copy. |
| E3 · 4–6 | No reliable PO match | If the reference is unclear, compare supplier, material, quantity, date and delivery address. If no reliable candidate emerges, hold the DO for Quantity Surveyor (QS) review. Site Staff can inspect the source or return to AI Import for a clearer copy. |
| E4 · 4–6 | Possible duplicate | Compare the existing DO. If this is a separate delivery, provide a reason and submit an override request. The record stays under **Needs Review** while the QS reviews the request. The original DO is not replaced. If this is the same delivery, leave it held without requesting an override. |
| E5 · 4–6 | Cumulative delivery exceeds the PO quantity | Show the excess and hold the delivery for QS review. See the calculation in Section 6.4. |
| E6 · 4–6 | Return or re-delivery | Hold the record until the QS checks the original DO and supporting documents and confirms the adjustment. Do not count a replacement as another receipt automatically. |
| E7 · 4 | OCR service unavailable (proposed) | Report the service failure and offer a retry. Do not submit a record or classify the image as unreadable solely because the service failed. |
| E8 · 5–6 | PO number exists but the material, unit or supplier conflicts (material and supplier simulated separately, unit conflict proposed) | Show both values and flag the conflict on the same day. Correct a transcription error against the source. If the documents disagree, hold the record for the QS. |

#### Postconditions

- Saving creates a **Draft**. Unsupported files and service failures do not produce a submitted DO.
- A directly submitted delivery order receives Pending Verification status. Saving and submitting the same draft must preserve one identity.
- Unresolved exceptions requiring human review remain under Needs Review.
- Unverified delivery records are excluded from progress claim reconciliation.

### 3.2 UC02 – Search and View Delivery Orders

**Primary Actor:** Site Staff

**Goal:** Locate and retrieve existing delivery orders to review delivery information and monitor processing or verification status.

**Trigger:** Site Staff needs to locate or check the status of a delivery order.

#### Preconditions

- Site Staff is authenticated and authorised to access Delivery Orders.
- The Delivery Order Register is accessible. The main path uses a saved draft with a readable source. An empty register is covered by E2.

#### Main Success Flow

| Step | User Action | System Response |
|---|---|---|
| 1 | Opens Delivery Orders. | Displays the Delivery Order Register with existing records and status counts. |
| 2 | Searches by DO number, for example DO-2208. The intended application also supports supplier-name searches. | Retrieves records matching the search criteria. |
| 3 | Reviews the search results. | Displays the DO number, supplier, delivery date, linked PO and current status. |
| 4 | Selects View on the saved draft. | Displays the stored delivery order details. |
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

For a pending override, open **Needs Review → View request**. The read-only view shows the DO, PO, quantity, status and assigned reviewer. **View Source DO** opens the evidence. The justification field refers to the original request without reproducing the submitted reason. See Section 7.4.

#### Postconditions

- The requested delivery order information is displayed when available.
- Existing delivery records and statuses remain unchanged during retrieval.
- Site Staff can proceed to edit or delete eligible drafts.

### 3.3 UC03 – Edit and Submit Delivery Order

**Example setup:** Select **AI Import → Test handwriting → Save as Draft** to reproduce the 8 m draft. The standard upload example already contains 80 m. A correct draft can proceed directly to submission without changing the quantity.

**Primary Actor:** Site Staff

**Goal:** Correct inaccurate or incomplete delivery information and submit a validated delivery order for verification.

**Trigger:** Site Staff resumes a saved draft to complete it, correct it or submit it.

#### Preconditions

- Site Staff is authenticated and authorised to manage delivery orders.
- An existing delivery order with Draft status is available in the assigned project.
- The original delivery document is accessible for comparison.

#### Main Success Flow

| Step | User Action | System Response |
|---|---|---|
| 1 | Opens the Draft tab in the Delivery Order Register. | Displays saved delivery order drafts. |
| 2 | Selects Edit on the required draft. | Displays editable delivery information alongside the original document. |
| 3 | Compares the extracted information against the original DO. | Displays previously saved values for review. |
| 4 | Corrects the quantity from 8 m to 80 m after checking the signed DO. | Updates the displayed quantity while preserving other entered information. |
| 5 | Selects Save Changes. | Updates the existing draft and displays a success notification. |
| 6 | Reopens the corrected draft and selects Submit for Verification. | Validates required fields and repeats **UC05** against the latest PO balance and delivery records. Continue to Step 7 only if the checks pass. |
| 7 | Checks the confirmation and register status. | Changes the record status from Draft to Pending Verification and makes it available to the Quantity Surveyor. |

#### Alternative Flows

- **A1 – Save without submission (Step 5):** Site Staff saves the corrected information and retains Draft status for later submission.
- **A2 – Direct submission (Step 5):** Site Staff selects Submit for Verification immediately after correcting the information. The system applies the Step 6 checks without reopening the draft.
- **A3 – Cancel editing (Step 4):** Site Staff cancels the changes and returns to the previously saved draft.
- **A4 – Complete incomplete draft (Step 4):** Site Staff completes the missing fields and rechecks the source before submission. The prototype uses Fill valid demo details.

#### Exception Flows

| ID | Exception | System Response |
|---|---|---|
| E1 | Missing mandatory information | Prevents submission and highlights the required fields. |
| E2 | Invalid delivery date | Displays a validation message and requires a valid date. |
| E3 | Zero or negative delivery quantity | Prevents submission and requires a quantity greater than zero. |
| E4 | Uncorrected OCR quantity discrepancy | Highlights the discrepancy and prompts the user to correct the quantity while preserving other entered information. |
| E5 | Attempt to edit an already submitted DO | Restricts editing by providing read-only access to the submitted record. |

For E1–E4, correct the affected fields and retry Step 6. If the details cannot be confirmed, retain the draft. If submission exposes an unresolved PO, duplicate or quantity issue, follow UC01-E3 through UC01-E6 or UC01-E8 as applicable. For E5, return to UC02 to view the submitted record.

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

### 3.5 UC05 – Automatically match a DO to a PO and flag discrepancies

**Primary actor:** Site Staff  
**Supporting actor:** Quantity Surveyor (QS), who investigates held records in Member 3’s module  
**Goal:** Identify the correct PO line and catch conflicting or repeated deliveries before they affect the monthly supplier claim.

**Trigger:** The system runs these checks after extraction (UC01, Step 4), whenever Site Staff correct a matching field, and again on submission (UC01-A5 or UC03, Step 6). No separate “Run checks” action is required.

#### Preconditions

- Site Staff have access to the assigned project and an imported DO or saved draft.
- The source document and available extracted fields belong to the same intake record. A missing PO number is allowed.
- Matching uses Member 1’s PO records and the latest delivery history. Missing required input blocks normal submission. An unreadable document follows UC01-E2.

#### Main Success Flow

| Step | System check | What Site Staff see or do |
|---|---|---|
| 1 | Search for the PO reference within the assigned project and identify the relevant material line. | Check that the suggested PO-1052 corresponds to the signed DO-2208. |
| 2 | Compare supplier, material and unit. Check the delivery address and date against available site and schedule information. | Compare Meridian Steel, T16 reinforcing steel, metres and Site Gate 2 with the signed copy. A PO issue date and delivery date need not be identical. |
| 3 | Look for an existing submission using the supplier and DO number across uploaders. Exclude the current intake when rechecking an edited draft. | If a possible duplicate appears, compare the original before requesting a review. Otherwise continue. |
| 4 | Calculate the remaining quantity on the same PO line using previously verified receipts. Compare the incoming quantity in the same unit. | With 100 m ordered and no previous verified receipts, the signed 80 m is a partial delivery. The projected balance is 20 m. |
| 5 | Show the match and any warnings alongside the source. Recheck affected fields after each correction. | Confirm the signed quantity. If OCR read 8 m, use the signed 80 m and review the recalculated balance. |
| 6 | On submission, repeat the checks against current records. If all required fields are valid and no unresolved flags remain, pass the same intake to verification. | Select **Submit for verification** and confirm **Pending Verification** in the register. Saving instead retains a draft. |

#### Alternative Flows

- **A1 – Unreadable reference (Step 1).** Compare supplier, material, weight or tonnage, volume where applicable, date and delivery address. Show supporting fields for a plausible candidate and preserve the original unreadable reference. Keep the candidate under **Needs Review** for QS confirmation. See UC01-A7.
- **A2 – Multiple deliveries (Step 4).** After the first 80 m is verified, a distinct signed 20 m delivery against the same 100 m line can proceed to verification. Only after verification does the outstanding balance become zero.
- **A3 – Transcription error (Step 5).** Correct the extracted field only when the signed source supports the correction. Rerun Steps 1–5. If the source itself conflicts with the PO, follow E2.

#### Exception Flows

| ID and step | Condition | Response and next action |
|---|---|---|
| E1 · 1 | No reliable candidate or several plausible POs | Preserve the source, show the reason and hold for QS review. Site Staff may re-upload a clearer copy. |
| E2 · 2 | A valid PO number conflicts with the signed supplier, material, unit, address or agreed delivery window | Show expected and observed values. Flag the conflict for the QS. Never change a signed T20 delivery to T16 just to match the PO. |
| E3 · 3 | Possible duplicate | Keep the original intact. A separate shipment requires a justified review request under Section 5.5. Pending requests stay excluded from claims. |
| E4 · 4 | Quantity exceeds the remaining balance or an unexplained shortfall exists | Flag the difference without applying a tolerance. With 80 m verified and 30 m incoming, the projected total is 110 m. Hold the new 30 m and show the 10 m excess. |
| E5 · 4 | Return, replacement or incompatible measurement units | Hold for human review. Do not automatically adjust quantities or convert weight to volume. |
| E6 · 6 | The balance changed while the draft was open (proposed) | Recalculate before submission. If the delivery now exceeds the balance, show the revised amounts and follow E4. |

#### Postconditions

- A clean submission is **Pending Verification**. A successful preliminary match never authorises payment or marks a DO verified.
- For an unresolved business discrepancy, display a **same-day in-app alert** with the intake or DO reference, reason and next action. Keep the record visible under **Needs Review** and excluded from claims. Mark it as sent to the QS only once routing is confirmed.
- The source, extracted values, corrections and proposed PO link remain traceable. Member 3 handles verification. Member 4 uses the verified result in the monthly supplier summary.

**Prototype coverage.** Section 5 shows separate examples of a suggested PO, no reliable match, a supplier conflict, a material conflict and an OCR transcription error. A unit-only conflict, live balance recheck and same-day alert timing still require testing.

## 4. Business Rules and Validation

### 4.1 Business Rules

| ID | Business Rule |
|---|---|
| BR01 | Only authorised Site Staff can import, create, edit, delete and submit delivery order drafts. |
| BR02 | AI-extracted information must be reviewed by Site Staff before submission. |
| BR03 | Incomplete delivery orders may be saved as drafts but cannot be submitted for verification. |
| BR04 | Site Staff may edit or delete saved DOs only in Draft status. Re-uploading an unreadable document and requesting a duplicate review are separate recovery actions. |
| BR05 | Check supplier and DO number across records regardless of uploader. A second copy from another staff member must not count as another delivery. The client also described duplicate submissions by a QS and site engineer. In the current prototype only Site Staff can import. Cross-role upload detection is a client requirement for any additional intake channels. |
| BR06 | Site Staff must justify duplicate override requests. The QS reviews each request. Requesting an override neither replaces the original DO nor verifies the new one. |
| BR07 | Try an exact PO reference first. If unclear, compare supplier name, material type, quantity with unit (including weight, tonnage or volume where applicable), delivery date and address. A match on one field alone is insufficient to verify a delivery. If the match remains uncertain, route the record to QS review. |
| BR08 | No tolerance has been agreed. Flag any unexplained quantity difference. Compare each DO with its signed quantity and track cumulative deliveries against the same PO line in consistent units. Show any outstanding balance or excess explicitly. |
| BR09 | Returns and re-deliveries require human review to prevent incorrect quantity adjustments. |
| BR10 | Successfully submitted delivery orders receive Pending Verification status. |
| BR11 | Only verified delivery orders are eligible for progress claim reconciliation. |
| BR12 | The Project Manager and Quantity Surveyor have read-only access within the Delivery Order Management module. |

**Proposed handoff contract for Members 1–4.** Member 1 supplies the relevant PO line, material, ordered quantity, unit and project. Member 2 passes a stable intake ID, project, uploader, source document, DO number when legible, supplier, date, material, quantity, unit, source PO reference, suggested PO line, status and reason. Keep the original value and correction separate. Include the request reason for an override. Member 3 records the verification outcome against the same intake ID. Member 4 counts that verified delivery line once. The intake ID distinguishes two uploads that share a supplier DO number.

**Visibility assumption for team confirmation.** Limit access to assigned projects. Keep unsubmitted drafts out of the QS verification queue. The prototype does not establish whether colleagues can see one another’s drafts. Compare totals only for the same project, time, filter and status scope. For a shared submitted record, the identity, quantities and current status must agree.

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
| Pending Verification | Site Staff can view the submitted record. Member 3 handles verification and exceptions. | No |
| Verified | Downstream outcome in Member 3. Member 4 can include it for the relevant supplier and month. This is not a Site Staff tab. | Yes |

### 4.4 Matching, alerts and data handling

These client requirements guide implementation. The prototype demonstrates selected examples. The rules below distinguish a valid partial delivery from an unexplained discrepancy.

- **One PO can have several DOs.** Exact agreement means no unexplained difference is silently accepted. For a documented partial delivery, compare the signed quantity with the recorded quantity and track the outstanding PO balance. Treat a delivery marked complete with an outstanding balance as a discrepancy. This treatment of partial deliveries is a proposed interpretation for client confirmation.
- **Example for PO-1052.** With 100 m ordered, a signed partial load of 80 m leaves 20 m open once verified. A subsequent verified 20 m closes the line exactly. A proposed 30 m instead would exceed the order by 10 m. Hold the new delivery for review. Never add both alternative examples to the same total.
- **No automatic resolution.** Unclear matches, conflicting units, possible duplicates, returns and re-deliveries require a human decision. Compare like units only. Do not infer a conversion between weight and volume without an agreed conversion rule.
- **Notifications.** Show an in-app alert on the day the mismatch is detected during import. Identify the affected DO, reason and next action. Keep unresolved records visible in Needs Review. Email is optional. SMS is outside scope.
- **Traceability.** Retain the source document and DO identifier. Once verified, link each delivery line to its PO line. Member 4 uses those links to produce the monthly per-supplier summary and trace each included quantity back to the signed delivery. A pending request cannot contribute a verified quantity.
- **Data residency.** The client requires government and public-project data to be stored in Singapore. Private projects allow more flexibility. Confirm storage locations for originals, extracted fields, backups and retained OCR copies before deployment. The Figma prototype cannot establish compliance.
- **Test data.** Use fictional or anonymised DOs, POs, supplier invoices, claims and reconciliation sheets. Include handwritten and printed examples. No live system access is required.

## 5. CRUD Mapping and Wireframe Traceability

### 5.1 CRUD Mapping

| Operation | Use Case | User Action | Expected Outcome |
|---|---|---|---|
| Create | UC01 | Import a delivery order and select Save as Draft. | A new delivery order record is created. |
| Retrieve | UC02 | Search, filter and view delivery orders. | Existing delivery information is displayed. |
| Update | UC03 | Edit extracted information and save changes or submit for verification. | The same delivery record is updated. Submission changes its status. |
| Delete | UC04 | Select Delete and confirm draft deletion. | The selected draft is removed from the register. |

**UC05** runs within Create and Update. It checks existing records and produces a match or warning without creating another delivery.

### 5.2 Wireframe Traceability

The following table maps each use case to its corresponding screens and interactions within the integrated Figma prototype.

| Use Case | Figma Screens and Navigation |
|---|---|
| UC01 – Import Delivery Order | Delivery Orders → AI Import → Upload File → Confirm and extract → Extracting Delivery Order → Review AI Extraction → Save as Draft → Draft (1) |
| UC02 – Search and View Delivery Orders | Delivery Order Register → Search or Filter → View → View Source DO |
| UC03 – Edit and Submit Delivery Order | Test handwriting → Save as Draft → Draft → Edit → Correct quantity to 80 m → Save Changes → Edit → Submit for verification → Pending Verification |
| UC04 – Delete Delivery Order Draft | Draft → Delete → Delete Draft Confirmation → Updated Register |
| UC05 – Automatic matching and flags | Confirm and extract → Processing → Review AI Extraction → PO-1052 and projected balance. Separate demo paths show Missing PO, Duplicate DO and Quantity mismatch. |

**Other entry points.** Take Photo and Choose from Gallery each open their own preview before Confirm and extract. **Import sample DO** is a prototype shortcut directly to the successful review screen. It skips preview and processing.

### 5.3 Exception Flow Traceability

| Exception Scenario | Prototype Response |
|---|---|
| Unsupported file format | AI Import → Try unsupported file → Format warning → Upload File |
| Unreadable document | Try blurry scan → Processing → Needs Review → Re-upload |
| Missing PO reference | Missing PO → PO Match Needs Review → Back to Delivery Orders → Needs Review |
| Duplicate delivery order | Duplicate DO → Review override → Fill demo reason → Submit for Review → Needs Review (Override pending) |
| Excess delivery quantity | Quantity mismatch → Delivery Quantity Mismatch → Submit for QS Review → Needs Review |
| Return or re-delivery | Return or re-delivery → Read-only details → Back to Delivery Orders → Needs Review |
| Incorrect OCR extraction | Test handwriting → Review AI Extraction → Correct quantity to 80 m → Save as Draft or Submit for verification |
| Invalid mandatory fields | Test handwriting → Try invalid details → Submit for verification → Correct information → Submit for verification |

The **AI Import → More test scenarios** menu opens independent examples. Start each route below from this menu. The examples use fictional records and preset actions.

| Scenario | Action and expected result |
|---|---|
| Suggested PO match · UC01-A7 | Select **Suggested PO match**. After processing, compare the evidence for PO-1052. The source reference stays unreadable. Select **Submit for QS Review** to hold the suggestion under Needs Review. |
| Material mismatch · UC01-E8 | Open **Material mismatch**. MAT-001 shows T20 on the signed DO and T16 on PO-1052. Select **Submit for QS Review**. The held record remains excluded from claims. |
| Supplier mismatch · UC01-E8 | Open **Supplier mismatch**. SUP-001 shows Example supplier B against Meridian Steel. Select **Submit for QS Review**. The record stays under Needs Review. |
| OCR material correction · UC01-A3 | Open **OCR material correction**. The source shows T16 and OCR shows T20. Select **Correct to T16 and revalidate** to return to the corrected review before submission. |
| Pending override · UC02 | Open **View override request** to inspect the read-only request and source. Section 5.5 covers the route from submission. |
| Unreadable scan recovery · UC01-E2 | Open **Unreadable scan recovery → Re-upload · IMP-001 → Confirm and Extract**. The replacement preview and processing screen use the same upload reference. |
| Multiple-record register · UC02 | Open **Multiple-record register**. Check the three initial records, one each in Draft, Needs Review and Pending Verification. Filter by status and reset the filters. |

These screens simulate decisions. They do not measure OCR performance or prove that the system saves successive uploads. UC01-E7 remains a proposed service-outage test.

### 5.4 Prototype Reference

[View Integrated Figma Prototype](https://www.figma.com/proto/h4OK3DoSxOAJfukowXnRjL/Tiong-Seng-Contractors?node-id=1-2973)

Choose **Choose demo role → Site Staff → Use demo credentials → Sign in**. Begin at the Delivery Order Register. For a full intake demonstration, use Upload File rather than the Import sample DO shortcut.

### 5.5 Worked exception — request review of a possible duplicate

**Actor and trigger.** Site Staff receive a signed document with the same supplier and DO number as an earlier upload. The original record must remain intact. This expands UC01-E4 and BR05–BR06.

1. Select **Duplicate DO** in the demo. Inspect the supplier and reference. Use **View existing DO** to compare the source.
2. If it is the same delivery, return to the register without requesting an exception. Do not add its quantity to the PO.
3. If it is a separate shipment, select **Review override**. Without a reason, submission is inactive. **Fill demo reason** supplies the example of a supplier reusing a reference.
4. **Cancel** returns to the empty reason screen. **Submit for Review** records a request and returns to **Needs Review** with **Override pending**.
5. Select **View request** and check that **Override pending** is still displayed. Use **View Source DO** to inspect the document. Only the authorised reviewer can resolve the flag. The record remains excluded from claims until verified.

**Expected outcome.** The original and flagged copy remain distinguishable. The current demonstration shows one held record. Simultaneous display of both intake IDs is a proposed enhancement.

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
| 2. Capture and confirm | Selects Take Photo, checks the simulated preview for missing pages and legible handwriting, then selects Confirm and extract. | Shows DO-2208.jpg and offers retake, replacement or cancellation before processing. | A cropped photo can omit the PO reference. | Staff can replace a poor image before OCR begins. |
| 3. Extract details | Waits for the review screen. | Reads 80 m and suggests PO-1052 by exact reference. | Retyping handwritten information is slow. | Staff can check prefilled details. |
| 4. Check the source | Opens View source DO and compares the supplier, date, material, quantity and unit with the signed copy. | Shows Meridian Steel, 18 Nov 2026, T16 reinforcing steel and 80 m. | A plausible OCR value can still be wrong. | The user can confirm this reading against the source. |
| 5. Check the match (UC05) | Returns to extraction review and checks the suggested PO line. | Shows a partial delivery of 80 m against 100 m ordered. The balance would be 20 m after verification. | Partial deliveries complicate balance checks. | The user sees the expected balance before submission. |
| 6. Submit and Track | Selects Submit for Verification and checks the register. | Updates the status to Pending Verification and makes the record available to the Quantity Surveyor. | Difficulty tracking submitted documents. | Status tracking improves visibility and accountability. |

### 6.3 Alternative User Journeys

| Scenario | User Journey | Expected Outcome |
|---|---|---|
| Replace a poor photo | Take Photo → Retake / choose another document → AI Import | Staff can choose another source before extraction. |
| Correct a handwriting error | AI Import → Test handwriting → Compare 8 m with the signed 80 m → Correct quantity to 80 m → Submit for verification | The corrected sample reaches Pending Verification with 80 m. |
| Save an incomplete draft | Import DO → Review information → Save as Draft → Resume editing later | Incomplete information is retained without premature submission. |
| Correct a saved draft | Open Draft → Edit → Correct information → Save Changes | Existing delivery information is updated accurately. |
| Retrieve an existing DO | Open Register → Apply filters → View DO → View Source DO | The user retrieves the required delivery information. |
| Delete an unwanted draft | Open Draft → Delete → Confirm Deletion | The unwanted draft is removed. |
| Cancel deletion | Open Draft → Delete → Cancel | The original draft remains unchanged. |

### 6.4 Exception User Journeys

| Scenario | User Experience | System Response | Recovery or Next Action |
|---|---|---|---|
| Unsupported file | Selects an unsupported file type. | Shows a format warning before OCR. | Choose PDF, JPG or PNG and confirm the preview. |
| Blurry photograph | Site Staff uploads an unreadable image. | Marks the record as Needs Review. | Upload a clearer photograph. |
| Missing PO reference | The PO reference is unreadable. | The fallback checks do not identify a reliable PO in this sample. | Inspect the source, re-upload a clearer copy if available or leave the record for QS review. |
| Duplicate delivery | A previously recorded DO number is detected for the same supplier. | Displays a duplicate warning. | Provide justification and submit an override request if legitimate. |
| Excess delivery | In a later scenario, 80 m is already verified. A further 30 m would bring the total to 110 m against 100 m ordered with zero tolerance. | Flags an excess of 10 m and holds the delivery. | Leave the 30 m on hold for QS review. The previously verified 80 m remains separate. |
| Suggested PO match | A supplier name, material, quantity, address and date suggest PO-1052 despite an unreadable reference. | Shows why the PO is suggested and identifies uncertainty. | Send to QS review. Do not mark verified. |
| Material mismatch | The signed DO says T20 but the referenced PO line says T16. | Highlights both values and holds the record. | Correct a reading error only if the signed source supports it. Otherwise send for QS investigation. |
| Supplier mismatch | Compares Example supplier B on SUP-001 with Meridian Steel on PO-1052. | Shows the supplier conflict and preserves the signed details. | Submit for QS review and confirm the record is held. |
| OCR material correction | Checks the signed DO and sees T16 where OCR read T20. | Offers correction and revalidation. | Correct the extraction to T16. If the signed DO itself says T20, use the material mismatch route instead. |
| OCR outage (proposed) | Confirms an upload when the service is unavailable. | Reports a service failure without submitting the DO. | Retry when available. Check that the retry produces only one intake. |
| Invalid information | Site Staff attempts to submit incomplete or invalid details. | Highlights validation errors and prevents submission. | Correct the information and resubmit. |
| Return or re-delivery | A delivery requires a quantity adjustment. | Flags the record for manual review. | The QS checks the original DO and confirms the adjustment before verification. |

### 6.5 Expected Business Value

- Reduced repetitive data entry through AI-assisted extraction.
- Improved delivery record accuracy through human validation.
- Earlier identification of potential delivery discrepancies.
- Greater traceability through centralised records and status tracking.
- Reduced risk of unsupported quantities entering progress claim reconciliation.

### 6.6 Structured prompt for reproducing the user journey

This is a revised prompt for a future design iteration. The earlier design prompt is recorded in Section 8.4.1.

> **Task.** Create a clickable Site Staff workflow for Tiong Seng Contractors in the existing Figma design. Keep the shared sidebar, status names and role permissions. Limit edits to Delivery Order Management and AI Import.
>
> **Starting state.** An authenticated Site Staff user opens Delivery Orders for the assigned project. Show the register, counts, search, date and supplier filters, and the Draft, Processing, Needs Review and Pending Verification tabs.
>
> **Happy path.** Use DO-2208 from Meridian Steel, dated 18 Nov 2026, for 80 m of T16 reinforcing steel against PO-1052 for 100 m. Let the user take a photo, select a gallery image or upload a PDF, JPG or PNG. Preview the selected source and offer replacement or cancellation. After confirmation, simulate extraction and show the source beside the fields. Show the suggested PO, partial delivery and 20 m remaining if verified. Allow Save as Draft or Submit for Verification.
>
> **Branches.** Use UC01–UC05. Run UC05 after extraction, after relevant corrections and before submission. Show the original value, proposed match, projected balance and any same-day mismatch alert. Demonstrate the separate 8 m handwriting error, correction to 80 m, saving, retrieving and editing the same draft. Include delete confirmation and cancellation. Offer a clearer upload for a blurry scan. Show a reason and recovery action for each held case in Section 6.4. Require a reason for duplicate review. Keep the request pending until the QS decides. Label proposed UC01-A7, E7 and E8 scenarios separately from current screens.
>
> **Acceptance checks.** After returning to the register, preserve the record, quantity, status and counts. Do not give Site Staff verification privileges. A held DO must stay visible and contribute nothing to claims. A submitted DO must display Pending Verification with no edit or delete action. Apply the matching rules in Section 4.4 and never silently accept an unexplained difference.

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

#### Document confirmation before OCR

The previous upload controls shared a processing screen. The updated prototype separates the three source previews and lets Site Staff replace the document before extraction. The normal test now checks a correctly read 80 m delivery. A separate handwriting test checks whether an incorrect 8 m reading can be corrected before submission.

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

### 7.4 Prototype limitations and acceptance checks

The table separates changes visible in the latest saved Figma screens from checks that still require a walkthrough or implementation test.

| Priority and case | Current evidence | Proposed correction and pass condition |
|---|---|---|
| UC01-E3 · Date filter updated | The register shows 18 Nov 2026. The matching date filter returns DO-2208 as 1 of 1 with no confirmed PO. | Reset the filter and reopen the record. The missing PO must remain unresolved. |
| High · UC01-E2 | The blurry-scan register shows Meridian Steel and 18 Nov, yet the detail marks both unavailable. | Show the filename and unknown fields consistently until confirmed. If values come from upload metadata, label their source. |
| High · UC01-E5 | **Submit for QS Review** now leads to Needs Review with a 10 m excess. **Back to Delivery Orders** reaches the same screen. | Confirm with Member 3 whether returning also routes the case. Test that an explicit submission creates exactly one QS review item. |
| High · UC01-E5/E6 | The quantity exception and return example both show “Unassigned” as the DO number. | Keep unconfirmed source numbers unknown and give each intake a distinct reference that follows it into review. |
| High · UC01/UC02 handoff | The Site Staff missing-PO example is DO-2208 for 80 m. The QS missing-PO example is a separate synthetic 20 m case. DO-2208 appears pending in one register and verified in the verification view. | Label separate scenarios or use one shared intake with matching values and explicit before/after timestamps. A state change must be traceable to a verification outcome. |
| Medium · UC02 | **View request** opens the pending request and links to its source. The reason is a placeholder and the submission date is unconfirmed. | Show the exact submitted justification and confirmed submission details. Keep the view read-only while pending. |
| UC01-A7/E8 · Separate examples added | The prototype shows suggested PO-1052, supplier and material conflicts, and an OCR material correction. | Check that a genuine conflict stays held and only a source-supported reading error is corrected. Add a unit-only conflict test. |
| Medium · UC03/UC04 | The three-record demo uses preset data. Persistence across successive imports remains unverified. | Save draft A, import B and delete A. B must remain unchanged. Verify the status counts after each action. |

**Simulation boundary.** Camera, gallery and file previews use samples. Text entry, search, filtering and correction use preset values. The export cannot demonstrate live OCR performance, mobile responsiveness, service availability, storage location, access enforcement or database persistence. The verification queue is a separate prototype scenario. The files do not establish live synchronisation between roles.

## 8. Supporting Evidence

Sections 8.1–8.3 document earlier iterations. Labels may differ in the current prototype. The images below are local renders of saved Figma frames from *ConstructFlow · Project 3B Base Prototype.fig* and *Tiong Seng Contractors (3).fig*. Each comparison describes the navigation used to reach the recorded state.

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

Improves accountability by requiring documented justification and prevents Site Staff from independently approving potentially duplicate deliveries. Flagged deliveries remain excluded from reconciliation until the delivery is verified.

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

#### 8.4.3 Follow-up evaluation and refinement prompt

Review Member 2’s Delivery Order Management and AI Import workflow against the Project 3B requirements and assessment rubric. Follow the Site Staff journey from uploading a DO to checking extracted fields against the original document, correcting errors and submitting the record for verification.

Check whether staff can create, view, edit and delete drafts. Test how the workflow handles failed extraction, missing PO references, duplicate DOs and discrepancies in supplier, material or quantity. For each scenario, identify what the user sees, what action they can take and where the record appears afterwards. Check that mismatches trigger same-day in-app alerts and that requesting a duplicate override leaves the record pending authorised review.

Classify each requirement as complete, partial, missing or unverified. Cite the relevant screen or interaction, explain the impact of each gap and recommend a specific correction. Keep final DO–PO verification with Member 3 and preserve the other modules.

The review focused on the Site Staff path. Sections 8.1–8.3 compare the earlier and revised outputs. The design retained manual correction because a plausible positive value such as 8 m can still be wrong. It also kept duplicate approval separate from the request. A reason explains why a shipment may be legitimate, but only an authorised reviewer can clear the flag.

#### 8.4.4 Review of the AI-assisted use case draft

| Earlier AI draft | Revised documentation | Reason for the change |
|---|---|---|
| “The AI OCR service is available.” | UC01-E7 specifies an unavailable-service response as a proposed requirement. | Distinguishes a service failure from an unreadable document. |
| “Enter Justification” in the prototype navigation | Section 5.3 names the actual **Fill demo reason** action. | A preset value cannot demonstrate free-text validation. |
| “Extracts delivery details and suggests PO-1052 as a matching purchase order.” | Sections 6.2–6.3 distinguish the normal 80 m result from the 8 m handwriting test. | Makes the human check and the timing of the PO suggestion explicit. |

#### 8.4.5 Update following the wireframe review

The previous use case sent uploads straight to processing and treated an 8 m reading as the main journey. ChatGPT assisted with comparing the updated frame links against the earlier document. UC01 now includes the preview decision. UC03 uses a separate test draft to demonstrate correction. The PO matching rules now explain what happens when the reference is unclear.

### 8.5 Review record

The earlier comparison of references 6 and 7 covered 123 reachable frames and 14 selected routes. A subsequent AI-assisted review of the saved text and navigation in `Tiong Seng Contractors (2)(1).fig` informed Sections 5.3 and 7.4. These structural checks do not confirm clickable hit areas, visual alignment, user understanding or live application behaviour.

| Check | Evidence and outcome |
|---|---|
| Do all three upload methods require confirmation? | The camera, gallery and file previews all lead to processing through Confirm and extract. Cancel returns to AI Import. |
| Can the normal example be submitted without a correction? | Yes. The review shows 80 m and links to Pending Verification. Test handwriting opens the 8 m case separately. |
| Can Site Staff lose sight of a held DO after returning to the register? | The revised missing PO path retains one record in Needs Review (Section 8.1). |
| Can an override request count as approval? | Submission leaves the flag active and the DO held (Section 8.2). |
| Does correction create a second delivery? | The update example retains DO-2208 and shows 80 m. Persistent storage still requires testing. |
| Does the role match the action? | The Site Staff path exposes import and draft management. The QS and Project Manager DO views hide AI Import. |

**Review of the matching requirement.** The earlier draft described matching across the import flow, business rules and journey. The revised draft uses UC05 to connect those checks to one decision and show what happens when a PO reference matches but the material does not. ChatGPT assisted with this revision.

### 8.6 User validation plan

The following tasks are proposed for a teammate walkthrough. The expected results are acceptance criteria. No user-test result or peer approval is claimed.

| User need | Task without coaching | Evidence of success |
|---|---|---|
| Avoid retyping a correct DO | Upload the 80 m sample, check the signed source and submit. | The tester finds DO-2208 once under Pending Verification and explains why 20 m remains open. |
| Catch a plausible OCR error | Use Test handwriting and compare the value with the signed DO. | The tester changes 8 m to 80 m, saves and retrieves the corrected draft. |
| Prevent double counting | Request a duplicate review and return to the register. | The tester finds the held DO, identifies the QS as reviewer and explains why it is excluded. |
| Protect a draft | Start deletion, cancel, then repeat and confirm. | The draft survives cancellation and disappears after confirmation. The count updates correctly. |
| Distinguish a partial delivery from an excess | Compare 80 m against a 100 m order, then open the separate quantity mismatch example with 80 m already verified and 30 m incoming. | The tester explains the 20 m projected balance in the first case and the 10 m excess in the second. The additional 30 m stays held. |
| Trace an unresolved delivery | Find the missing-PO example using 18 Nov 2026 and compare it with the source. | The tester retrieves the correct row and explains why it is held. The saved filter now returns 1 of 1. Confirm this in presentation mode. |
| Demonstrate the handoff | Follow the same intake into the QS view with Member 3. | Both users identify the same source, quantity and event history. Confirm the held quantity remains excluded from claims. |

Record the reviewer, date, observed result, issue, action and retest outcome in `PeerReview_PehYee.md`. Keep the review open if a task fails or feedback is still outstanding.

## 9. References

1. Tiong Seng Contractors. Project 3B – Automated Delivery Order Verification and Progress Claim Reconciliation. SCCCI Proof-of-Concept Problem Statements.

2. Nanyang Polytechnic. Web Development Project Guidebook (26S2). Project requirements and Week 9 Proposal Presentation assessment rubric.

3. Project 3B Team. [Tiong Seng Contractors – Integrated Figma Prototype](https://www.figma.com/proto/h4OK3DoSxOAJfukowXnRjL/Tiong-Seng-Contractors?node-id=1-2973).

4. OpenAI. ChatGPT. AI-assisted requirements analysis, use case development, wireframe generation, critical evaluation and prototype refinement.

5. Tiong Seng Contractors. Client briefing excerpt, “3B — Automated delivery-order (DO) verification & progress-claim reconciliation”. Current process, formats, matching, quantity rules, notifications and storage requirements.

6. Project 3B Team. *Tiong Seng Contractors(2).fig*. Earlier version used for comparison.

7. Project 3B Team. *Tiong Seng Contractors (10).fig*. Site Staff navigation and downstream QS examples.
