
# Member 1 — Purchase Order Management

## 1. Project Information

- **Student Name:** [Tan Yi Xuan]
- **Project:** 3B — Automated Delivery Order Verification and Progress Claim Reconciliation
- **Company:** Tiong Seng Contractors Pte Ltd
- **Application:** ConstructFlow
- **Core Feature:** Purchase Order Management
- **Additional Feature:** Real-Time Search and Advanced Filtering
- **Assessment:** Week 9 Proposal Presentation

---

## 2. Business Problem

Purchase order (PO), delivery order (DO) and progress claim records are currently maintained across separate documents and files. This makes it difficult for employees to retrieve accurate purchase order information, monitor delivered quantities and identify discrepancies efficiently.

The absence of a centralised purchase order register increases the risk of inconsistent records, duplicate entries and errors during delivery verification and monthly progress claim reconciliation.

The Purchase Order Management module addresses this problem by providing a centralised and structured source of purchase order information for subsequent delivery verification and reconciliation.

---

## 3. Proposed Solution

The Purchase Order Management module allows authorised users to:

- Register purchase orders through manual data entry.
- Attach original purchase order PDF documents for reference.
- Record multiple ordered material line items.
- Automatically calculate material amounts and purchase order totals.
- Save incomplete purchase orders as drafts.
- View registered purchase order information.
- Update eligible purchase order records.
- Delete unlinked draft purchase orders.
- Monitor verified and remaining delivery quantities.
- Search, filter and sort purchase order records.
- Provide structured purchase order information to the DO–PO Verification module.

PDF documents are retained as supporting evidence rather than automatically extracted in the proposed simplified implementation.

---

## 4. Actors

| Actor | Role and Responsibility |
|---|---|
| Authorised Quantity Surveyor / Contract Officer | Registers, views, updates and manages purchase order records within their assigned access permissions. |
| Project Manager | Views purchase order information and monitors delivery progress within authorised projects. |
| DO–PO Verification Module | Retrieves eligible purchase order information for comparison against delivery order records. |
| System | Validates inputs, calculates amounts, prevents duplicates, manages record statuses and enforces record protection rules. |

---

## 5. Use Case Summary

| Use Case ID | Use Case | Operation |
|---|---|---|
| UC-PO-01 | Register Purchase Order | Create |
| UC-PO-02 | View Purchase Order | Read |
| UC-PO-03 | Update Purchase Order | Update |
| UC-PO-04 | Delete Draft Purchase Order | Delete |
| UC-PO-05 | Save and Resume Draft | Create / Update |
| UC-PO-06 | Attach Supporting Document | Create / Read |
| UC-PO-07 | Search and Filter Purchase Orders | Additional Feature |
| UC-PO-08 | Monitor Delivery Progress | Read |

---

## 6. Detailed Use Cases

### UC-PO-01 — Register Purchase Order

**Primary Actor:** Authorised Quantity Surveyor / Contract Officer

**Trigger:** The user receives a purchase order that needs to be registered in the system.

**Preconditions:**

- The user is authenticated.
- The user has permission to register purchase orders.
- The purchase order information is available.

**Main Success Flow:**

1. The user opens the Purchase Orders register.
2. The system displays existing purchase order records.
3. The user selects Add Purchase Order.
4. The user selects the manual registration method.
5. The system displays the purchase order registration form.
6. The user enters the PO number, supplier, project, order date and other relevant information.
7. The user enters the material description, ordered quantity, unit and applicable unit price.
8. The user adds additional material rows where necessary.
9. The system calculates material amounts and the total purchase order value where pricing is available.
10. The user optionally attaches the original PDF document.
11. The user selects Create PO.
12. The system validates the submitted information.
13. The system checks whether the PO number already exists.
14. The system saves the valid purchase order with Open status.
15. The system displays a success notification and the updated purchase order register.

**Alternative Flows:**

- A1: The user saves incomplete information as a draft.
- A2: The user adds or removes material line items before registration.
- A3: The user cancels registration and returns to the register.

**Exception Flows:**

- E1: Missing mandatory information — the system displays field-specific validation messages.
- E2: Duplicate PO number — the system rejects the registration and requests a unique PO number.
- E3: Invalid quantity or price — the system prevents submission and identifies the invalid field.
- E4: Unsupported attachment — the system rejects the file and requests a supported document.
- E5: Saving fails — the system displays an error and does not falsely confirm registration.

**Postconditions:**

- A valid purchase order is stored with Open status.
- The purchase order register and summary counts are updated.
- The record becomes available for eligible DO–PO verification.
- Invalid submissions do not create purchase order records.

---

### UC-PO-02 — View Purchase Order

**Primary Actor:** Authorised Quantity Surveyor / Contract Officer or Project Manager

**Trigger:** The user needs to inspect an existing purchase order.

**Preconditions:**

- The user is authenticated.
- The purchase order exists.
- The user has permission to view the record.

**Main Success Flow:**

1. The user opens the Purchase Orders register.
2. The user selects a PO number or its View action.
3. The system retrieves the corresponding purchase order.
4. The system displays order details, material line items, pricing and record status.
5. The system displays verified and remaining delivery quantities.
6. The system displays associated delivery orders and supporting documents, where available.
7. The user reviews the information.
8. The user returns to the purchase order register.

**Alternative Flows:**

- A1: If no delivery orders are linked, the system displays an appropriate empty state.
- A2: If no supporting document exists, the system indicates that no attachment is available.

**Exception Flows:**

- E1: The record no longer exists — the system displays a record-not-found message.
- E2: The user lacks access permission — the system denies access.

**Postconditions:**

- The user obtains the purchase order information.
- No purchase order data is modified.

---

### UC-PO-03 — Update Purchase Order

**Primary Actor:** Authorised Quantity Surveyor / Contract Officer

**Trigger:** Existing purchase order information requires correction or amendment.

**Preconditions:**

- The user has update permission.
- The purchase order exists.
- The record is eligible for modification under the record protection rules.

**Main Success Flow:**

1. The user opens the purchase order details page.
2. The user selects Edit PO.
3. The system displays the existing information in an editable form.
4. The user modifies permitted fields.
5. The system recalculates affected material amounts and totals.
6. The user selects Save Changes.
7. The system validates the amended information.
8. The system updates the existing purchase order.
9. The system displays a success notification.
10. The updated information appears in the purchase order details and register.

**Alternative Flows:**

- A1: The user cancels editing without saving changes.
- A2: The user completes an existing draft and registers it as an Open purchase order.

**Exception Flows:**

- E1: Invalid values — the system rejects the changes and displays validation messages.
- E2: Protected linked record — the system prevents unauthorised modifications that could affect delivery verification history.
- E3: Attempt to modify a protected PO identifier — the system prevents the change.
- E4: Update failure — the previously saved record remains unchanged.

**Postconditions:**

- Valid modifications are saved to the existing record.
- No duplicate purchase order is created.
- Calculated values are updated consistently.
- Existing delivery verification records remain protected.

---

### UC-PO-04 — Delete Draft Purchase Order

**Primary Actor:** Authorised Quantity Surveyor / Contract Officer

**Trigger:** An unnecessary or incorrectly created draft must be removed.

**Preconditions:**

- The user has deletion permission.
- The purchase order exists.
- The purchase order has Draft status.
- No dependent delivery or claim records are linked.

**Main Success Flow:**

1. The user identifies the draft purchase order.
2. The user selects the Delete action.
3. The system checks whether the record is eligible for deletion.
4. The system displays a confirmation dialog.
5. The user confirms deletion.
6. The system removes the eligible draft record.
7. The system updates the register and summary counts.
8. The system displays a deletion success notification.

**Alternative Flow:**

- A1: The user cancels the confirmation dialog and the record remains unchanged.

**Exception Flows:**

- E1: The purchase order has linked records — deletion is blocked.
- E2: The purchase order is not an eligible draft — deletion is blocked.
- E3: The user lacks permission — the system denies the operation.
- E4: Deletion fails — the system retains the record and displays an error.

**Postconditions:**

- The eligible draft is removed after confirmation.
- Protected records and their associated history remain unchanged.

---

### UC-PO-05 — Save and Resume Draft

**Primary Actor:** Authorised Quantity Surveyor / Contract Officer

**Trigger:** The user has incomplete purchase order information.

**Preconditions:**

- The user has permission to register purchase orders.
- The minimum information required for draft storage is provided.

**Main Success Flow:**

1. The user opens the registration form.
2. The user enters the available purchase order information.
3. The user selects Save as Draft.
4. The system validates the minimum draft requirements.
5. The system saves the record with Draft status.
6. The system displays a success notification.
7. The user later retrieves the draft.
8. The user completes the missing information.
9. The user registers the completed purchase order.
10. The system changes its status from Draft to Open after successful validation.

**Exception Flows:**

- E1: The minimum draft information is missing — the system requests the required information.
- E2: The PO number is duplicated — the system prevents creation of a duplicate record.
- E3: The completed draft fails registration validation — the record remains a draft.

**Postconditions:**

- Incomplete information can be retained for later completion.
- Draft records are excluded from DO–PO verification until successfully registered.

---

### UC-PO-06 — Attach Supporting Document

**Primary Actor:** Authorised Quantity Surveyor / Contract Officer

**Trigger:** The user wants to retain the original purchase order document.

**Preconditions:**

- The user has permission to manage purchase order information.
- A supporting PDF document is available.

**Main Success Flow:**

1. The user opens the purchase order registration or eligible editing form.
2. The user selects the attachment option.
3. The user selects a PDF document.
4. The system validates the file type and size.
5. The system displays the selected file information.
6. The user saves the purchase order.
7. The system associates the document with the purchase order.
8. Authorised users can subsequently access the document for reference.

**Alternative Flows:**

- A1: The user registers the purchase order without an attachment.
- A2: The user removes or replaces the selected document before saving.

**Exception Flows:**

- E1: Unsupported file type — the upload is rejected.
- E2: File exceeds the permitted size — the system requests a smaller document.
- E3: Upload fails — the system displays an error and allows the user to retry.

**Postconditions:**

- The supporting document is associated with the correct purchase order.
- The original document remains available for reference.
- Purchase order information is entered and validated independently of the PDF.

---

### UC-PO-07 — Real-Time Search and Advanced Filtering

**Primary Actor:** Authorised Quantity Surveyor / Contract Officer or Project Manager

**Trigger:** The user needs to locate specific purchase order records efficiently.

**Preconditions:**

- The user is authenticated.
- The user has access to the Purchase Orders register.

**Main Success Flow:**

1. The user opens the Purchase Orders register.
2. The user enters a PO number or supplier name in the search field.
3. The system updates the matching records.
4. The user optionally filters records by supplier, project, status or date range.
5. The user optionally changes the sorting order.
6. The system displays records matching the selected criteria.
7. The system updates the displayed result count.
8. The user selects the required record.

**Alternative Flows:**

- A1: The user combines multiple filters.
- A2: The user selects Reset Filters to restore the default register.
- A3: The user sorts purchase orders in ascending or descending order.

**Exception Flows:**

- E1: No records match — the system displays a no-results state.
- E2: Invalid date range — the system requests a valid date range.
- E3: Unauthorised records are excluded from the displayed results.

**Postconditions:**

- Matching purchase orders are displayed.
- The user can locate relevant information without manually reviewing every record.
- No underlying purchase order data is modified.

---

### UC-PO-08 — Monitor Delivery Progress

**Primary Actor:** Authorised Quantity Surveyor / Contract Officer or Project Manager

**Secondary Actor:** DO–PO Verification Module

**Trigger:** The user needs to monitor outstanding material quantities.

**Preconditions:**

- An eligible purchase order exists.
- Delivery verification information is available where applicable.

**Main Success Flow:**

1. The user opens a purchase order details page.
2. The system retrieves the original ordered material quantities.
3. The system retrieves associated verified delivery quantities.
4. The system calculates the remaining quantity for each material line.
5. The system displays ordered, verified and remaining quantities.
6. The system displays delivery progress.
7. The user reviews linked delivery order information.

**Alternative Flows:**

- A1: No verified deliveries exist — verified quantity and progress are displayed as zero.
- A2: Multiple material lines exist — progress is displayed separately for each material line.

**Exception Flows:**

- E1: A quantity discrepancy exists — the system does not silently alter the original purchase order and refers the issue to the verification or discrepancy management workflow.
- E2: Delivery information cannot be retrieved — the system indicates that progress information is unavailable.

**Postconditions:**

- The user can identify outstanding material quantities.
- Delivery progress remains consistent with verified delivery records.
- Purchase order users cannot directly modify verified quantities.

---

## 7. Business Rules and Data Validation

| Rule ID | Business Rule |
|---|---|
| BR-01 | Purchase order numbers must be unique. |
| BR-02 | Mandatory fields must be completed before registration. |
| BR-03 | Registered material quantities must be greater than zero. |
| BR-04 | Unit prices, when supplied, must not be negative. |
| BR-05 | Material amount equals ordered quantity multiplied by unit price. |
| BR-06 | Purchase order total equals the sum of material line amounts when pricing is complete. |
| BR-07 | Draft purchase orders are excluded from delivery verification. |
| BR-08 | Only eligible unlinked drafts can be deleted. |
| BR-09 | Linked records must retain their verification and reconciliation history. |
| BR-10 | Verified delivery quantities are calculated from associated verified delivery records. |
| BR-11 | Material quantities with incompatible units must not be added together. |
| BR-12 | Purchase order identifiers are protected after registration. |
| BR-13 | Users may only access records and actions permitted by their assigned roles and projects. |
| BR-14 | Supporting documents must satisfy file validation requirements. |
| BR-15 | Remaining quantity is calculated per material line using ordered quantity minus verified quantity. Discrepancies must not be silently hidden. |

---

## 8. User Journey

**Persona:** Quantity Surveyor / Contract Officer

**Goal:** Maintain accurate purchase order records so that delivery orders can be verified efficiently and progress claims can be reconciled reliably.

| Stage | User Action | Pain Point | System Response | Expected Emotion |
|---|---|---|---|---|
| 1. Access | Opens the Purchase Orders register | Information is scattered across documents | Displays a centralised register and summary counts | Relieved |
| 2. Register | Selects Add Purchase Order | Repeated manual record preparation | Provides a structured registration form | Focused |
| 3. Enter information | Enters order and material details | Manual calculation and typing errors | Calculates amounts and validates inputs | Supported |
| 4. Resolve errors | Corrects missing or invalid fields | Concern about incorrect records | Displays specific validation messages | Reassured |
| 5. Save | Registers the PO or saves it as a draft | Incomplete information may delay work | Supports draft storage and successful registration | Confident |
| 6. Retrieve | Searches and filters records | Difficulty finding a specific PO | Displays matching records immediately | Satisfied |
| 7. Review | Opens purchase order details | Delivery information is difficult to consolidate | Displays order details and linked delivery progress | Informed |
| 8. Maintain | Updates eligible records or deletes unnecessary drafts | Risk of damaging historical information | Enforces permission and record protection rules | Secure |
| 9. Verification | Reviews outstanding material quantities | Risk of delivery discrepancies | Displays verified and remaining quantities from linked records | Confident |

The expected emotions are proposed design assumptions rather than findings from conducted user interviews.

---

## 9. Integration with Other Modules

| Module | Integration |
|---|---|
| Delivery Order Management | Delivery orders can reference registered purchase orders. |
| DO–PO Verification | Retrieves PO numbers, suppliers, material descriptions, quantities and units for comparison. |
| Discrepancy Management | Receives discrepancies identified during delivery verification. |
| Progress Claim Reconciliation | Uses purchase order references and eligible verified delivery information to support reconciliation. |
| Authentication and Access Management | Controls which users can view, create, update or delete purchase order records. |

The Purchase Order Management module provides the reference information. Delivery verification and progress claim reconciliation remain the responsibilities of their respective modules.

---

## 10. Wireframe Traceability

| Use Case | Corresponding Wireframe |
|---|---|
| UC-PO-01 | Purchase Order Register, Add PO, Manual Entry, Validation Error, Create Success |
| UC-PO-02 | Purchase Order Details |
| UC-PO-03 | Edit Purchase Order, Update Success |
| UC-PO-04 | Delete Confirmation, Protected Record State |
| UC-PO-05 | Manual Entry Draft, Draft Saved, Resume Draft |
| UC-PO-06 | Supporting Document Attachment |
| UC-PO-07 | Search and Filter, Filtered Results, No Results |
| UC-PO-08 | Delivery Progress, Linked Delivery Orders |

**Shared Figma Prototype:** [View Integrated Figma Prototype](https://www.figma.com/proto/h4OK3DoSxOAJfukowXnRjL/ConstructFlow-%C2%B7-Project-3B-Base-Prototype?node-id=1-3256&p=f&t=2wkuqc0F0t9A6tJ4-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=1%3A2973)
**Individual Prototype Section:** Member 1 — Purchase Order Management

---

## 11. AI Collaboration Record

### AI Tools Used

- ChatGPT — use case drafting, wireframe suggestions, workflow evaluation and refinement guidance.
- Figma — manual wireframe development and prototype integration.

### AI-Assisted Sections

- Proposed use case structure.
- User journey and exception flow suggestions.
- Purchase order screen layouts.
- Data validation and record protection suggestions.
- Prototype navigation recommendations.

### Structured Wireframe Prompt

Generate a medium-fidelity desktop wireframe for the Purchase Order Management module of ConstructFlow, designed for Tiong Seng Contractors.

Use the actors, use cases, main flows, alternative flows, exception flows and business rules defined in this document.

Include complete CRUD functionality, manual registration, multiple material line items, automatic calculations, validation, draft management, purchase order details, editing, deletion confirmation, delivery progress and real-time search and filtering.

Use the shared navy blue design system and retain consistency with the integrated team prototype.

Ensure that draft and linked-record protection rules are represented clearly. Do not allow purchase order users to manually modify verified delivery quantities.

The proposed implementation must be feasible within the Flask and Python development scope.

### AI Draft Evaluation and Refinement

The following table records refinements discussed during the design process. Final implementation status must be verified against the submitted Figma prototype.

| Initial AI Suggestion / Limitation | Refinement | Reason |
|---|---|---|
| Combined viewing and editing on one page | Separated read-only PO details from the editing form | Improves usability and prevents accidental modification |
| Limited order information | Expanded order details and material line items | Provides structured reference information for verification |
| Insufficient validation feedback | Added field-specific validation error states | Helps users identify and correct invalid information |
| Registration without visible feedback | Added success notification and updated register | Confirms that the operation succeeded |
| Inconsistent record counts | Updated summary and table counts after registration | Maintains data consistency |
| Newly registered record placed first | Placed the record according to the selected sorting order | Ensures consistency between sorting controls and displayed records |
| Success banner dismissal returned to the original listing | Proposed a separate dismissed state retaining the new record | Prevents the registered record from appearing to disappear |
| Editable PO identifier | Proposed a protected PO number field after registration | Reduces the risk of breaking record references |
| Complex automated PDF extraction | Proposed manual registration with optional PDF attachment | Reduces technical complexity while retaining original documents |
| Generic delivery progress | Displayed ordered, verified and remaining quantities per material line | Improves traceability and avoids combining incompatible units |
| Unrestricted deletion | Proposed deletion confirmation and linked-record protection | Preserves delivery verification and reconciliation history |

### Evidence of Refinement

- Initial wireframe version: [Insert screenshot or repository link]
- Annotated evaluation: [Insert screenshot or repository link]
- Refined wireframe version: [Insert screenshot or repository link]
- Actual AI conversation or prompt record: [Insert link or repository path]
- Final integrated prototype: [View Final Figma Prototype](https://www.figma.com/proto/h4OK3DoSxOAJfukowXnRjL/ConstructFlow-%C2%B7-Project-3B-Base-Prototype?node-id=1-3256&p=f&t=2wkuqc0F0t9A6tJ4-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=1%3A2973)

---

## 12. Self-Check

Complete this checklist after testing the final prototype.

- [ ] All actors and access permissions are consistent with the team design.
- [ ] Create, Read, Update and Delete operations are demonstrated.
- [ ] Main, alternative and exception flows are represented.
- [ ] Required field validation is demonstrated.
- [ ] Duplicate purchase order prevention is represented.
- [ ] Draft records are excluded from verification.
- [ ] Successful operations update the displayed records consistently.
- [ ] Protected records cannot be incorrectly deleted or modified.
- [ ] Search and filtering behaviour is demonstrated.
- [ ] Delivery progress is consistent with the verification module.
- [ ] Supporting document behaviour matches the final agreed scope.
- [ ] Prototype navigation has been tested.
- [ ] AI-generated suggestions have been critically evaluated.
- [ ] Final wireframe is integrated into the shared team Figma file.

---

## 13. Peer Review and Annotations

### Peer Reviewer 1

- Name:
- Review Date:
- Issues Identified:
- Recommendations:
- Changes Made:
- Review Status:

### Peer Reviewer 2

- Name:
- Review Date:
- Issues Identified:
- Recommendations:
- Changes Made:
- Review Status:

---

## 14. Assumptions and Outstanding Clarifications

- Exact role permissions must follow the final team-approved access matrix.
- Minimum information required for draft storage must be confirmed.
- Purchase order pricing requirements must be confirmed.
- Editing restrictions for purchase orders with linked deliveries must be confirmed.
- PDF attachment is proposed as an alternative to automated PO extraction and requires agreement.
- File size restrictions must be determined before implementation.
- All demonstration records are synthetic and do not represent actual confidential company transactions.
- Wireframe interactions represent proposed system behaviour rather than completed backend functionality.

---

## 15. Conclusion

The Purchase Order Management module provides a centralised and structured source of purchase order information for Tiong Seng Contractors.

Through CRUD functionality, data validation, draft management, record protection, delivery progress monitoring and advanced search and filtering, the module aims to improve record accuracy, reduce information retrieval time and support reliable delivery verification and progress claim reconciliation.

The proposed workflow prioritises usability, data consistency and practical implementation within the project scope.
