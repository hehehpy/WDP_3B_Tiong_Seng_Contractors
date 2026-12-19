# Member 3 — Verify Delivery Orders and Manage Discrepancies

| Item | Description |
|---|---|
| Project | Project 3B — Automated Delivery Order (DO) Verification and Progress Claim Reconciliation |
| Client | Tiong Seng Contractors |
| Feature owner | Lim Li Long, Member 3 |
| Primary actor | Quantity Surveyor (QS) |
| Secondary actor | Project Manager (PM), for critical approval only |
| Supporting system | Automated DO–PO verification and discrepancy management service |
| Prototype | Version 11 — [Tiong Seng Contractors Figma](https://www.figma.com/design/h4OK3DoSxOAJfukowXnRjL/Tiong-Seng-Contractors?node-id=0-1) |
| Goal | Identify mismatches early, resolve supported discrepancies and release only eligible verified quantities for progress claim reconciliation. |

**Evidence boundary:** The figures below are screenshots of the clickable Figma wireframe, not real source DOs or evidence of deployed functionality. Client statements are referenced in Section 13. The workflow, approval permission model, screen states and sample records below are proposed team designs. Version 11 is a clickable wireframe using independent synthetic examples. It does not execute live OCR, store persistent decisions or enforce production permissions.

## 1. Business need and user problem

Tiong Seng's QS currently checks DOs received as paper documents or phone photographs against PO records maintained in separate files. At month-end, manually matching the deliveries with supplier progress claims can reveal discrepancies late. The PS 3b brief estimates discrepancies in approximately 2–3% of claims, risking incorrect payment or delayed certification. The client also reports more than 100 DOs per month and wants duplicated deliveries flagged and missing PO references referred to a human when matching is unreliable.

The proposed verification module addresses this by conducting automatic checks after submission, presenting flagged deliveries with a clear reason, allowing authorised QS investigation and retaining the original evidence and decision history. This supports the project-wide target of same-day mismatch detection and reduces the need for repetitive manual checking. The broader client targets of at least 90% OCR accuracy and a 70% reduction in data-entry time belong to the integrated solution and have not been measured by this prototype.

**User story:** As a Quantity Surveyor, I want reviewed delivery orders to be automatically checked against their purchase orders and exceptions to be clearly flagged, so that I can investigate the relevant evidence quickly and prevent incorrect or duplicated quantities from entering supplier progress claims.

## 2. Actors and role boundaries

This use case covers Member 3 only. The QS and PM are the direct human actors. The automated verification service is an internal system participant.

| Actor / participant | Responsibility in Member 3 |
|---|---|
| **Quantity Surveyor (QS) — primary actor** | Reviews verified and flagged DOs, investigates discrepancies, compares DO/PO evidence, manages unsubmitted drafts, requests clarification, records supported routine decisions and submits critical approval requests. |
| **Project Manager (PM) — secondary actor** | Reviews assigned critical requests, evidence and QS recommendations, then approves or rejects with a reason. Can monitor verification results. Cannot directly edit source DO/PO records, manually alter verified quantities or bypass verification. |
| **System — automated verification service** | Verifies submitted DOs against PO lines, flags discrepancies, re-runs checks after supported decisions, prevents duplicate counting and records audit history. |

**Cross-module handoffs:** Member 1 supplies PO / supplier records; Member 2 supplies reviewed DOs and evidence; Member 4 retrieves eligible verified quantities; Member 5 provides role and project access. Supplier or PO clarification is obtained through manual follow-up. These are external dependencies and information sources for Member 3.

The PM critical approval authority is a proposed team permission. The client described contract managers and project managers signing off orders in the current monthly process, but exact future approval thresholds, authorised PO amendments, correction authority and return-credit rules require confirmation. Member 3 must not assume that PM approval alone permits an overdelivery or payment.

## 3. Trigger, inputs and preconditions

**Primary trigger:** A reviewed DO is submitted and becomes available to the Member 3 verification service. A supported association or correction can later trigger re-verification. The QS opens an exception when the system flags a discrepancy.

**Inputs:** DO number and original source reference; delivery date; project; supplier; material or PO line; quantity and unit; submitted/extracted values where available; PO number or matching candidates; ordered and previously verified line quantities; duplicate evidence; investigation notes and decisions.

**Preconditions**

1. A submitted DO record exists. Source evidence is retained if supplied. Required fields are reviewed by the DO submission process, and unreadable or unknown data is identified.
2. The system can access relevant PO/supplier records and accepted delivery quantities for the authorised project. The correct PO reference may initially be unknown.
3. The DO has not been counted as a new eligible delivery previously; retries and concurrent submissions must avoid repeat acceptance.
4. Any QS or PM interaction requires an active authenticated account, appropriate role and access to the assigned project.
5. The original source record, extracted fields, submitted values and existing audit history are preserved. A proposed working value is kept separately.

## 4. Main success flow — automatic verification

| Step | Actor | Action and system response |
|---|---|---|
| V1 | System | Receives the submitted, reviewed DO data and available source evidence from Member 2 and starts automatic verification. |
| V2 | System | Locates a reliable PO within the authorised project using the DO reference and, where necessary, matching identifiers. Confirms the supplier. Missing or unreliable association follows A1. |
| V3 | System | Locates the correct PO material line and checks material and unit consistency. Supplier, material or unit problems follow A4. |
| V4 | System | Calculates cumulative delivery quantity: previously verified eligible quantity plus incoming quantity. Compares with authorised ordered quantity for that line; an excess follows A3. Partial deliveries within the balance are valid. |
| V5 | System | Checks whether the same physical delivery or document has already been recorded. A potential duplicate follows A2; a reported return/re-delivery follows A5. |
| V6 | System | If all six checks pass (PO association, supplier, material, unit, quantity, duplicate), records verification and marks the DO Verified. No routine second manual QS approval is required. |
| V7 | QS | Opens **DO–PO Verification**, views All Records / Verified and can inspect the verification summary, relevant quantities and history. |
| V8 | System | Makes the accepted quantity eligible for retrieval by the Member 4 reconciliation module. Records the system verification event. |

**Success postconditions:** DO is Verified, accepted quantity is counted once on the relevant PO line, decision/verification history is recorded, and the record becomes eligible for downstream reconciliation subject to its eligibility rules.

**Example:** DO-2208, PO-1052, Meridian Steel, T16 reinforcing steel, 80 m of 100 m ordered, 0 m previously verified. If all checks pass, accepted quantity = 80 m and remaining PO balance = 20 m.

**Version 11 prototype screenshots — Automatic verification**

<img width="1280" height="720" alt="01-verified-register" src="https://github.com/user-attachments/assets/cb937676-f9a9-439e-bc5e-d7b0c605b579" />

*Figure 1: The Verified tab illustrates a DO that has passed verification; it does not demonstrate live data processing.*


## 5. Alternative and recovery flows

All numerical examples below are separate synthetic demonstration branches unless explicitly described as the same-record continuation.

### A1 — Missing, unreadable or conflicting PO reference

**Branch:** V2 cannot establish a reliable association.

| Step | Actor | Action and system response |
|---|---|---|
| A1.1 | System | System flags the DO as On Hold, creates or reuses an Open discrepancy case and displays the reason in Needs Review. |
| A1.2 | QS | QS selects the record, reviews the submitted evidence and uses **Find Matching PO**. |
| A1.3 | QS | QS searches authorised PO records and compares the supplier, material, unit, PO line and balance. A supported candidate can be selected; the original DO reference remains intact. |
| A1.4 | QS / System | If the source is unclear or no candidate can be supported, QS records **Request PO Clarification**. The system records the request for manual follow-up and keeps the case Awaiting Evidence / DO On Hold. No automatic email is claimed. |
| A1.5 | QS / System | If the suggested PO is rejected, the system records **Candidate rejected / PO association unconfirmed**, retains the original reference and offers another search or clarification. No re-verification or acceptance occurs merely because of rejection. |
| A1.6 | QS | If supporting evidence establishes the association, QS uses **Confirm PO & re-run verification** and confirms the dialog. |
| A1.7 | System | System re-runs all six checks. When successful, marks the case Resolved and DO Verified. If any check fails, follows E4. |

**Expected outcome:** only a supported association can enter verification. Example: 80 m previously verified + 20 m supported incoming = 100 m ordered, 0 m remaining. The earlier missing-reference event stays in the history.

**Version 11 prototype screenshots — PO matching and candidate rejection**

<img width="1280" height="720" alt="02-po-search-results" src="https://github.com/user-attachments/assets/fc44ccff-e4ff-4868-9948-64b26d3581e7" />

*Figure 2: Read-only PO-1052 candidate with the ordered, verified and remaining quantities.*

<img width="1280" height="720" alt="03-po-comparison" src="https://github.com/user-attachments/assets/effd86aa-2e7e-4a6c-a072-03f23f6154f3" />

*Figure 3: The original DO reference is retained while the QS reviews the selected PO line.*

<img width="1280" height="720" alt="04-po-candidate-rejected" src="https://github.com/user-attachments/assets/1475d718-34b3-451c-8294-9a7f65b21d50" />

*Figure 4: A rejected candidate does not trigger automatic verification or accepted quantity.*

### A2 — Suspected duplicate or replacement submission

**Branch:** V5 identifies a possibly repeated physical delivery.

| Step | Actor | Action and system response |
|---|---|---|
| A2.1 | System | System places the flagged submission On Hold while preserving the previously verified original. |
| A2.2 | QS | QS opens **Possible Duplicate Delivery Order**, compares reference, supplier, material, quantities, available documents and any replacement request. |
| A2.3 | QS / System | If evidence is insufficient, QS records **Request Duplicate Evidence**; no additional quantity is accepted. |
| A2.4 | QS / System | If evidence establishes the same physical delivery (Scenario A), QS confirms duplicate. System marks the duplicate case Resolved and the excess copy Excluded; additional accepted quantity = 0 m. |
| A2.5 | QS / System | If evidence establishes a separate physical delivery (Scenario B), QS confirms separate delivery. System resolves the duplicate issue and checks the remaining verification conditions. A quantity excess proceeds to A3 using the same DO. |
| A2.6 | QS / System | If a clearer document replaces the same delivery with unchanged business information, QS records a routine replacement, retains original document/version history and counts no new quantity. |
| A2.7 | QS | If the replacement proposes a material change to an already verified DO, QS reviews the proposed evidence and escalates to A6. |

**Expected outcomes:** original DO is preserved and a physical delivery cannot be counted twice. In Scenario B, 80 m previously verified + 80 m separate delivery = 160 m, exceeding 100 m ordered by 60 m; the DO remains On Hold and no additional quantity is accepted.

**Version 11 prototype screenshots — Duplicate comparison and cumulative quantity**

<img width="1280" height="720" alt="05-duplicate-comparison" src="https://github.com/user-attachments/assets/0c45453e-0b72-4dd3-8a68-d0a91d5fb892" />

*Figure 5: The two independent synthetic evidence outcomes are alternatives, not simultaneous facts.*

<img width="1280" height="720" alt="06-separate-delivery-excess" src="https://github.com/user-attachments/assets/998d4279-8ac7-490d-8656-7bcff82fb2e4" />

*Figure 6: Recognising a distinct delivery does not override the PO quantity check.*


### A3 — Quantity mismatch or genuine overdelivery

**Branch:** V4 fails, or A2 confirms a separate delivery that exceeds the balance.

| Step | Actor | Action and system response |
|---|---|---|
| A3.1 | System | System displays ordered, previously verified, incoming, projected, remaining and excess quantities for the matching PO line. |
| A3.2 | QS | QS opens **Delivery Quantity Mismatch**, reviews submitted data and the original-source availability, and records investigation notes. |
| A3.3 | QS | QS can request quantity clarification, save a draft or review correction evidence. |
| A3.4 | QS | If a signed DO or receiving confirmation genuinely supports a transcription/recording correction, QS records the proposed working value, reason and evidence. Original source and previously extracted/submitted values remain unchanged. |
| A3.5 | QS / System | If sufficient evidence is unavailable, QS records evidence pending. System keeps the case Awaiting Evidence / DO On Hold and accepts no additional quantity. |
| A3.6 | QS | If the physical delivery genuinely exceeds the available balance, QS submits a critical approval request (A6); the original reported quantity is retained. |
| A3.7 | System | Where an authorised and evidence-supported correction or exception has been established, the system re-runs all six checks. Only if the full verification conditions pass may it mark the DO Verified; otherwise E4 applies. |

**Version 11 example:** 100 m ordered, 80 m previously verified and 30 m reported incoming implies 110 m projected and 10 m excess. A proposed 20 m correction is unsupported because the signed source and original AI value are unavailable. The 30 m remains reported, proposed 20 m is not accepted and the DO stays On Hold. No fabricated OCR correction is demonstrated.

**Version 11 prototype screenshots — Quantity-correction evidence**

<img width="1280" height="720" alt="07-quantity-correction-review" src="https://github.com/user-attachments/assets/5a012ee5-15b5-46cb-a2da-ba24fbaa13ea" />

*Figure 7: The original reported quantity is preserved; a proposed correction is not accepted without evidence.*

<img width="1280" height="720" alt="08-quantity-evidence-pending" src="https://github.com/user-attachments/assets/5ab0c4fd-22e4-4804-9536-7632a22c792d" />

*Figure 8: The unresolved quantity remains On Hold and is not released for claims.*


### A4 — Supplier, material or unit mismatch

**Branch:** V2/V3 fails.

| Step | Actor | Action and system response |
|---|---|---|
| A4.1 | System | System records the mismatching field and holds the DO. |
| A4.2 | QS | QS reviews the PO line and relevant source evidence; requests clarification or supported correction. |
| A4.3 | System | The system does not apply a quantity against an incorrect material line or unit. |
| A4.4 | System | After a supported change, all applicable checks run again; unresolved cases remain On Hold. |

Version 11 represents these conditions through the failed-check demonstration and evidence review. Dedicated supplier/material/unit recovery screens are a proposed implementation requirement; do not claim that each has a live separate prototype flow.

### A5 — Return or re-delivery

**Branch:** The submission is flagged as a return, replacement or re-delivery.

| Step | Actor | Action and system response |
|---|---|---|
| A5.1 | QS | QS opens **Return or Re-delivery Needs Review** and reviews the original DO reference, PO line, supplier, previous acceptance, quantities, dates and supporting evidence where available. |
| A5.2 | QS / System | If evidence is insufficient, QS records evidence pending or requests clarification. Case remains Awaiting Evidence / DO On Hold; no quantity adjustment or claim eligibility is created. |
| A5.3 | QS | If evidence supports a classification, QS distinguishes return, replacement, duplicate or separate physical delivery. A replacement or duplicate adds no extra quantity for the same delivery. |
| A5.4 | System | A return affects the PO balance only under the applicable authorised return/credit rule, which is unconfirmed. |
| A5.5 | System | For a distinct re-delivery, system re-runs the six applicable checks. It cannot mark the DO Verified solely because the delivery is distinct. |

**Version 11 hypothetical example:** 100 m ordered; 80 m previously verified; 10 m distinct incoming gives 90 m projected and 10 m remaining if accepted. Additional accepted quantity remains 0 m until the checks pass. The signed evidence is assumed only for illustration and not supplied; the example is a read-only proposed classification, not verified client evidence or a completed live update.

**Version 11 prototype screenshots — Return and re-delivery**

<img width="1280" height="780" alt="09-return-evidence-review" src="https://github.com/user-attachments/assets/faf20c22-abf0-4839-92cd-3caf38eb5edd" />

*Figure 9: The current scenario lacks source records, so the QS must determine whether to request supporting evidence.*

<img width="1280" height="780" alt="10-return-hypothetical" src="https://github.com/user-attachments/assets/d527e939-1873-4aec-9b01-7b27a161f97b" />

*Figure 10: This is expressly hypothetical; the additional 10 m is not accepted before re-verification.*


### A6 — Critical PM approval (overdelivery or material verified-record change)

**Branch:** A2, A3 or A5 identifies a material correction or exception beyond routine QS authority.

| Step | Actor | Action and system response |
|---|---|---|
| A6.1 | QS | QS prepares the request with record identifiers, original and proposed values, evidence, quantity impact and recommendation. |
| A6.2 | QS / System | QS submits the request. System records approval status **Pending** and retains the DO status / original verified quantity. Unverified additional quantities remain held. QS cannot approve the request. |
| A6.3 | PM | PM signs in through the authorised PM workspace and opens **Critical Approval Requests** for assigned projects. |
| A6.4 | PM | PM reviews the source evidence, QS recommendation and quantity impact and enters a required decision reason. |
| A6.5 | PM / System | PM chooses Approve or Reject. The system records the decision, reason, authorised user and action timestamp; audit history is appended. |
| A6.6 | QS / System | If approved, controlled correction or exception review may continue subject to evidence, contract/PO authorisation, re-verification and any affected reconciliation review. Approval alone does not mark a DO Verified. |
| A6.7 | System | If rejected, the proposed change does not apply; the original DO/PO and previously verified values remain unchanged. Any unresolved proposed additional quantity stays On Hold. |
| A6.8 | QS | QS retrieves the recorded decision through the authorised read-only outcome view and resumes investigation as permitted. |

Prototype cases: 10 m overdelivery, 60 m overdelivery, 80→90 m material replacement and 80→75 m verified correction. Each is independent. The V11 test hub simulates role transitions and the QS status examples are fixed, labelled demonstrations; they do not dynamically change the pending register.

**Version 11 prototype screenshots — Critical PM approvals**

<img width="1280" height="720" alt="11-qs-pm-request" src="https://github.com/user-attachments/assets/a848af55-4b76-4d6f-89bf-300df074640a" />

*Figure 11: A submitted critical request seeks a decision but does not alter source DO/PO values.*

<img width="1280" height="720" alt="12-pm-reject-reason" src="https://github.com/user-attachments/assets/3ddf535a-7365-4292-8f43-478d235c8cf8" />

*Figure 12: The PM records a reason; rejection leaves proposed changes unapplied.*

<img width="1280" height="720" alt="13-qs-pm-rejection" src="https://github.com/user-attachments/assets/962149db-2a34-4f95-ac75-e0244d6aa810" />

*Figure 13: A read-only QS outcome illustrates separation of approval authority and investigation.*


### A7 — Manual discrepancy flag

| Step | Actor | Action and system response |
|---|---|---|
| A7.1 | QS / System | QS records a genuine manual concern about a delivery; the system retains any previous audit result. |
| A7.2 | QS | QS investigates, records notes and chooses request supporting evidence or keep on hold. |
| A7.3 | System | System holds unresolved evidence-dependent cases and records the decision. |
| A7.4 | QS / System | Any later change to existing accepted quantities follows appropriate authority, A6 where material, and re-verification. Exact reversal authority remains a client rule to confirm. |

### A8 — Investigation draft lifecycle

| Step | Actor | Action and system response |
|---|---|---|
| A8.1 | QS / System | QS enters investigation notes in the case and selects Save Draft. The system stores only the draft and marks it Saved Draft while the DO remains On Hold. |
| A8.2 | QS | QS returns to the case and resumes the saved draft. Notes, relevant search/evidence/escalation actions and audit history access remain available. |
| A8.3 | QS / System | QS edits notes and saves again, or completes a supported case action. |
| A8.4 | QS / System | QS selects Delete Draft and confirms. The system deletes only unsubmitted draft notes. The original discrepancy, DO, PO, previous records and audit history remain. Cancel leaves the draft intact. |

Version 11 represents fixed saved/updated notes and explicit resume examples in Prototype Tests; dynamic persistence and arbitrary input are implementation requirements.

**Version 11 prototype screenshots — Investigation drafts**

<img width="1280" height="720" alt="14-saved-po-draft" src="https://github.com/user-attachments/assets/4edf93e5-a443-4889-b231-a39c73bb967c" />

*Figure 14: The PO search and clarification actions remain available in the Saved Draft state.*

<img width="1280" height="720" alt="15-delete-draft" src="https://github.com/user-attachments/assets/22aae824-c64d-40eb-acbe-63eee88175e8" />

*Figure 15: Deleting an unsent draft does not delete the underlying DO, PO, case or audit history.*


## 6. Exception flows

| ID | Trigger | System response and safe postcondition |
|---|---|---|
| E1 | Source unreadable, missing or OCR uncertainty | Flag missing evidence; use the DO-management handoff for re-upload/clarification. No fabricated source or accepted value. |
| E2 | Required reason absent | Display field-level validation; block decision, retain inputs and unchanged status. |
| E3 | Proposed correction invalid or exceeds authorised balance | Show affected values and remaining balance; block unsupported acceptance; permit evidence/escalation path. |
| E4 | Verification or re-verification fails | Show failed checks, retain case and notes; record failed attempt; DO stays On Hold. |
| E5 | PM reason absent or request already decided | Block incomplete or repeated decision; display current status, preserve audit. PM outcome flow uses prefilled synthetic reason confirmation in prototype. |
| E6 | User cancels or navigates Back | Return to appropriate case/queue without submitting an unconfirmed decision. |
| E7 | Draft deletion cancelled or protected record selected | Preserve draft on cancellation; prohibit deletion of original DO/PO, decisions and final audit records. |
| E8 | Role or project access unauthorised | Reject access server-side and show appropriate access-denied state; no record mutation. |
| E9 | Duplicate submission, retry or concurrent acceptance | Re-evaluate current line balance atomically and avoid repeated accepted quantity. |
| E10 | Verification/storage service unavailable | Show failure or retry message, retain data, never mark Verified merely because the service cannot check. |

E2–E4 have demonstration states in Prototype Tests. E5, E8, E9 and E10 describe required runtime behaviour. A static Figma interaction does not establish backend authorization, true validation or persistence.

## 7. Business rules and postconditions

| Rule | Invariant |
|---|---|
| BR1 | Verify the six checks at the correct PO line, not just a PO number. Only reliable associations are accepted. |
| BR2 | One PO may have multiple DOs; partial deliveries are legitimate. Cumulative eligible quantity cannot exceed the authorised PO line quantity through routine verification; no assumed numerical tolerance. |
| BR3 | A repeated upload/replacement contributes no additional quantity unless evidence establishes a distinct delivery that meets all checks. |
| BR4 | Original DO/PO records, original extracted/submitted values and evidence remain traceable; working corrections and accepted values are separate. |
| BR5 | Case, DO verification, draft and approval statuses are separate. Resolving a duplicate investigation or approving a request does not automatically verify the DO. |
| BR6 | Clarification requests record manual follow-up; no external email is claimed without an integration. |
| BR7 | Only assigned PM critical approvals are permitted; neither PM nor QS can bypass source integrity, contractual authorisation or verification requirements. |
| BR8 | No assumed return credit, PO amendment or verified quantity reversal rule. Confirm authority with the client. |
| BR9 | Only eligible verified deliveries are available for Member 4 reconciliation. Pending, On Hold and Excluded quantities are not eligible additions. |
| BR10 | Record previous/new status, reason, evidence reference, responsible user, timestamp, DO and PO identifiers for decisions. Preserve finalised records. |

| Event | Case | DO / quantity outcome |
|---|---|---|
| All initial checks pass | No discrepancy | Verified; eligible quantity accepted once |
| Discrepancy found | Open / Investigating | On Hold; no new eligible quantity |
| Draft saved | Existing case remains open/investigating | On Hold; draft status Saved Draft |
| Evidence requested or unsupported | Awaiting Evidence | On Hold; no additional quantity |
| Candidate rejected | Investigating | On Hold; no verification attempt |
| Duplicate confirmed | Resolved | Excluded additional copy; +0 |
| Duplicate ruled out, quantity fails | Duplicate case resolved, quantity case open | On Hold; +0 |
| Critical request submitted | Open / Investigating or held | Pending approval; original accepted values preserved |
| PM approves/rejects | Decision recorded | No automatic new verification; rejection leaves proposed change unapplied |
| Supported correction and all rechecks pass | Resolved | Verified; eligible accepted quantity counted once |

**Minimum guarantee on failure:** original records and previous accepted values are retained, no unsupported quantity is released for claims, and any action already recorded remains traceable.

## 8. CRUD coverage (Member 3)

| Operation | User action / system behaviour |
|---|---|
| Create | System creates linked discrepancy case; QS creates draft, clarification request and critical approval request records. |
| Retrieve | Read verification register, PO/DO comparison, source availability, cases, approval status and audit history. |
| Update | Update unsubmitted notes; record supported association, investigation progress, approved working correction, decisions and verification outcomes. |
| Delete | Delete an unsubmitted investigation draft with confirmation; preserve discrepancy case, DO, PO and submitted audit records. |

## 9. User journey — Quantity Surveyor

| Stage | User goal / action | Pain point and proposed emotion | System response and design improvement | V11 trace |
|---|---|---|---|---|
| 1. View outcomes | Open verification register; see automatically checked DOs | Overwhelmed by manually comparing documents | Clear counts, statuses and reasons; All Records / Needs Review / Verified | DO–PO Verification, PDF p.189 |
| 2. Identify issue | Choose a flagged delivery | Concerned about discrepancies and payment exposure | Case heading, source/PO information and status distinguish the problem | Needs Review investigation, pp. 235, 315 |
| 3. Investigate | Compare candidate PO, duplicate evidence or quantity balance | Uncertain when source data is missing | Search, comparison, original-source availability and evidence warnings clarify next actions | PO search/results pp.26–27; duplicate comparison p.435; quantity review p.459 |
| 4. Save / follow up | Record notes, save draft, request clarification when needed | Frustrated by incomplete evidence or repeated work | Retains relevant actions and unsubmitted notes; clear pending state and manual follow-up | Saved drafts pp.235,315; deletion confirmation p.246 |
| 5. Make supported decision | Confirm PO, classify duplicate/re-delivery, or escalate critical exception | Wants confidence that the decision will not overcount quantities | Explicit arithmetic, evidence conditions and controlled PM sign-off; unsupported values held | Candidate rejection p.434; return review pp.20–21,25; approval submission p.73 |
| 6. Observe result | Check outcome and audit history; PM decides where authorised | Concerned about accountability | Distinct case/DO/approval statuses, recorded reason, preserved original data and allowed next steps | PM reason pp.19,46; request outcomes pp.75–76; Awaiting Evidence p.460 |
| 7. Hand off | Review eligible verified records for reconciliation | Relieved to reduce month-end reconciliation uncertainty | Eligible quantities counted once; held/excluded quantities remain protected | Verified delivery details p.190; register p.189 |

**Alternate journeys:** A1–A8 provide the detailed routes from each stage, including failed checks and cancellation. The table's emotions are proposed UX hypotheses, rather than measured user-research findings.

## 10. Structured AI design specification

Use the actors, steps, rules and exceptions above as the structured requirements for the prototype. For each case screen, show the record identity, reason, distinct status labels, relevant source/PO evidence, the next authorised action and a return path. Use the approved Tiong Seng branding and shared role-based navigation. Render warnings and errors with readable text and colour; preserve consistent spacing and aligned related actions.

- QS register: All Records, Needs Review and Verified with counts, PO reference, supplier/quantity, status, reason and View/Review actions.
- Investigation screens: case overview, audit history, source availability, comparison, notes, evidence/clarification, appropriate primary action, draft controls and confirmation for deletion.
- Decision results: preserve original data, explain the outcome, show status and next permitted action.
- PM request screens: request register, read-only evidence, QS recommendation, reason confirmation and approve/reject outcome; no source editing.
- Prototype tests: separate labelled synthetic exceptional states, role transitions and saved-draft resume examples from ordinary workflow screens.

Build examples with clearly labelled independent synthetic data. Avoid inventing a signed source, client approval threshold, quantity tolerance, dynamic claim update or automatic messaging. Wire actions to their corresponding states and keep legitimate alternative outcomes.

## 11. Acceptance and traceability checks

| ID | Scenario | Expected result | V11 evidence |
|---|---|---|---|
| T1 | Valid partial delivery | 80 m verified once, 20 m remaining | p.190, DO-2208 |
| T2 | Missing PO, search and reject candidate | On Hold, no verification on rejection; search or clarification available | pp.26–27, 432,434 |
| T3 | Suspected duplicate | Same delivery excluded; separate delivery continues checks | p.435 |
| T4 | Distinct 80 m incoming, 80 m already verified | 160 m projected, 60 m excess held | p.435 |
| T5 | Reported 30 m, proposed unsupported 20 m | Remains On Hold, no accepted change | pp.459–460 |
| T6 | Return record missing evidence | Awaiting Evidence; no extra quantity | pp.20–21,320 |
| T7 | Hypothetical supported separate delivery | 90 m projected; 0 additional accepted pending checks | p.25 |
| T8 | QS submits critical request, PM approves/rejects | Pending → reasoned decision; approval alone does not verify | pp.73–76,19,46 |
| T9 | QS saves / resumes / deletes draft | Draft only deleted; source and history intact | pp.45,235,246,315 |
| T10 | Missing reason / invalid correction / failed checks | Block unsupported acceptance and keep recovery accessible | Prototype Tests p.45 |
| T11 | Permission check | PM limited to authorised critical decisions; QS cannot directly approve | User Access p.35; PM reason page p.46; demo separation pp.22–23 |
| T12 | Review audit history | User sees correct status transition and reason | Candidate rejection history p.18; outcome p.434 |

**Evidence and testing status:** The embedded images and cited PDF pages show represented prototype states, not user acceptance test results or proof of production features. The Version 11 read-only audit contains 122 scoped frames, 873 connected layers, zero missing destination IDs and three intentionally archived histories. The audit filter excludes some return/re-delivery and prototype-test frames. Separate native patch reports confirmed their added reaction readbacks. Native Present-mode end-to-end playback and real runtime tests have not been independently demonstrated here; the student must rehearse the click paths and record results.

## 12. AI collaboration, refinement, self-check

### 12.1 Tools used and boundaries of AI assistance

| Tool or source | How it was used | My evaluation and responsibility |
|---|---|---|
| **ChatGPT (AI assistant)** | Helped draft and organise the use case and user journey; reviewed business logic; suggested screen flows, button labels, prototype patch prompts and test cases. | I compared suggestions against the Tiong Seng project brief, client notes and Figma screens. I did not accept suggestions that silently changed original quantities, treated candidate rejection as completed verification or removed necessary draft actions. |
| **Figma (design/prototype tool)** | Hosted the editable Member 3 frames and the clickable QS/PM workflows. | I reviewed the rendered frames, requested specific revisions and examined exported prototype-connection audits. This does not establish working production software. |
| **PDF exports and Figma connection JSON (review evidence)** | Used to compare screens and inspect intended prototype navigation and state transitions. | Read-only audit results cannot prove every live click path or backend rule; native Present-mode testing is still a separate check. |

**AI-assisted sections:** The workflow descriptions, alternative/exception flows, user journey, structured design specification and prototype critiques were drafted or reviewed with ChatGPT. The business decisions and corrections below reflect questions and objections raised during the design-review process. Client requirements are based on the referenced project materials, not inferred from ChatGPT.

### 12.2 Earlier AI-assisted draft compared with the student-refined version

| Design topic | Earlier AI-assisted iteration / problem found | My evaluation and requested change | Refined Version 11 result |
|---|---|---|---|
| **Rejecting a suggested PO** | Reject Candidate led to a **Re-verification Failed** state, implying that verification had been performed. | Rejection only means the proposed PO association was not accepted; it must not imply the six checks ran. | A separate **Candidate Rejected** outcome retains **On Hold** status and offers another search or clarification. See Figure 4. |
| **Investigation draft** | On the PO and duplicate screens, relevant actions (for example Find Matching PO or review actions) disappeared after **Save Draft**; the separate Edit Notes control added unnecessary steps. | A draft must preserve ongoing investigation actions; editing notes should be straightforward. | Saved/updated variants preserve contextual actions and expose appropriate draft controls. See Figure 14 and the draft lifecycle A8. |
| **Quantity correction evidence** | A synthetic supplier statement was used to change an original **30 m** to **20 m** and mark the DO Verified. | A statement alone does not establish that the signed delivery quantity was wrong. Preserve source values and do not correct figures merely to fit the PO. | The proposed correction remains **Awaiting Evidence / On Hold** rather than becoming an accepted quantity. See Figures 7–8. |
| **Possible duplicate vs separate delivery** | Alternative evidence and decisions were shown too closely together, risking the impression that both described one delivery. | Clearly distinguish the two cases and continue checking cumulative quantity after clearing a duplicate warning. | Duplicate exclusion adds **0 m**. A separate 80 m delivery after 80 m previously verified against a 100 m PO creates **60 m excess** and stays On Hold. See Figures 5–6. |
| **Critical approval** | PM initially appeared read-only, then proposed override options were ambiguous about what an approval changed. | Restrict PM to critical approval/rejection with a reason, and do not give PM authority to edit source DO/PO data or bypass verification. | QS submits a controlled request; PM records a reasoned decision; unresolved verification stays On Hold. See Figures 11–13. |
| **Source document visibility** | Some synthetic evidence screens could not display the actual signed uploaded photograph. | Do not request a second document where the original image is available, but also do not invent a signed image for a synthetic case. | Source-unavailable cases are labelled honestly; original/extracted/proposed/accepted values remain distinct. See Figures 7–9. |

#### Comparison 1 — Rejecting a suggested PO should not be called failed verification

| **BEFORE — Version 7 | **AFTER — Version 11 |
|---|---|
| ![Before: candidate rejection labelled Re-verification failed]<img width="1920" height="1080" alt="before-v7-po-candidate-rejection" src="https://github.com/user-attachments/assets/ff180c68-644b-4419-ab70-480d3f1ecfe5" />
 | ![After: Candidate rejected and On Hold, no re-verification performed]<img width="1920" height="1080" alt="after-v11-po-candidate-rejection" src="https://github.com/user-attachments/assets/b2285b79-801a-4be4-84c1-930b019a6883" />
 |

**My evaluation:** The earlier screen combined *candidate rejection* with *re-verification failure*. Rejecting a proposed PO does not mean the system has completed six verification checks. **My refinement:** The final screen records that PO-1052 was rejected, preserves the original DO reference, explicitly says *no re-verification performed*, and keeps the DO On Hold for further search or clarification.

#### Comparison 2 — Save Draft must not hide investigation actions

| **BEFORE — Version 7 | **AFTER — Version 11 |
|---|---|
| ![Before: saved PO draft with Find Matching PO missing]<img width="1920" height="1080" alt="before-v7-saved-po-investigation" src="https://github.com/user-attachments/assets/5d231f94-ea69-4e04-9fac-717de409a5e7" />
 | ![After: saved PO draft retaining Find Matching PO and clarification]<img width="1920" height="1080" alt="after-v11-saved-po-investigation" src="https://github.com/user-attachments/assets/1a4f2169-277a-45c1-9f80-de06341729de" />
 |

**My evaluation:** In the earlier saved-draft screen, the **Find Matching PO** action available in the original Open case disappeared. That made resuming the investigation harder. **My refinement:** The final Saved Draft state retains **Find Matching PO** and **Request PO Clarification** while keeping the saved status, notes and relevant draft controls. Draft status changes should not remove valid investigation functions.

#### Comparison 3 — Unsupported quantity correction must not become Verified

| **BEFORE — Version 7 | **AFTER — Version 11 |
|---|---|
| ![Before: 30 m changed to accepted 20 m and DO Verified]<img width="1920" height="1080" alt="before-v7-quantity-correction" src="https://github.com/user-attachments/assets/fda19ca7-20db-409c-b6c8-fa55ada6260c" />
 | ![After: 30 m retained, 20 m only proposed, Awaiting Evidence and On Hold]<img width="1920" height="1080" alt="after-v11-quantity-correction" src="https://github.com/user-attachments/assets/f51c1e8d-3d1f-4c41-9323-d07cec47117e" />
 |

**My evaluation:** An earlier demo accepted a 20 m correction to a reported 30 m based on a synthetic supplier explanation without a supporting signed source. This could disguise a genuine overdelivery. **My refinement:** Version 11 retains 30 m as the reported value, marks 20 m as **proposed only**, and keeps the record **Awaiting Evidence / On Hold**. No further quantity is accepted until sufficient evidence is available. This comparison concerns *prototype logic*, not verified real-world evidence.

#### Comparison 4 — Distinguish duplicate evidence from separate-delivery evidence

| **BEFORE — Version 7 | **AFTER — Version 11 |
|---|---|
| ![Before: Evidence A and B listed without clearly separating alternative decisions]<img width="1920" height="1080" alt="before-v7-duplicate-evidence" src="https://github.com/user-attachments/assets/17e6000f-e7d4-430c-bcc6-89b3b2b0a5e3" />
 | ![After: Scenario A duplicate and Scenario B separate delivery explicitly labelled]<img width="1920" height="1080" alt="after-v11-duplicate-evidence" src="https://github.com/user-attachments/assets/78424144-7136-4dbb-8bce-41e39e8ddf98" />
 |

**My evaluation:** The earlier comparison listed supporting documents A and B together, making the two incompatible conclusions easy to confuse. **My refinement:** The final screen explicitly labels **Scenario A: Same physical delivery** and **Scenario B: Separate physical delivery**, identifies the independent replacement scenario, and shows that a separate incoming 80 m after 80 m previously verified against a 100 m PO produces **60 m excess**. Resolving duplicate detection does not automatically verify quantity.

**Visual-evidence boundary:** These screenshots show how specific Figma screens changed across the exported iterations. They do **not** demonstrate that a database, OCR engine, live approval service or real receiving documents were implemented and tested.

### 12.3 Original prompts used and refinement records

This section uses actual text. The text in each quoted block below is transcribed **verbatim**. Where a prompt was longer, the block is clearly labelled **verbatim excerpt** rather than falsely presented as the complete prompt. The complete preserved **V8.1 targeted patch prompt** is reproduced in **Appendix A** within this same Markdown document.

#### 12.3.1 Recorded stage — Strengthening the DO–PO verification rules

**Original prompt source:**, *FINAL MEMBER 3 REFINEMENT — IMPLEMENT ALL 13 CHANGES ACROSS EVERY AFFECTED FRAME*.

**Original prompt used (verbatim excerpt):**

```text
## CHANGE 2 — EXPAND AUTOMATIC DO–PO VERIFICATION

Implement the following verification logic conceptually in the Member 3 prototype:

**PO Reference → Supplier → PO Line-item Material → Unit → Cumulative Quantity → Duplicate Detection**

### Requirements

1. Identify the correct PO using the reference or supported fallback information.
2. Confirm supplier consistency.
3. Match materials against the appropriate PO line item.
4. Check measurement units.
5. Calculate previously verified + incoming quantity against the matching PO line's ordered quantity.
6. Detect potential duplicate submissions.

Support:

- One PO containing multiple materials.
- One PO receiving multiple legitimate partial deliveries.
- Missing or unreliable PO numbers.
- Materials that differ despite a matching PO number.
- Quantity exceeding the remaining balance.
- Multiple simultaneous failed checks.
- Duplicate submissions requiring human judgment.

A matching PO number alone must never automatically count as successful verification.

The order above describes the check sequence, but the system should report all applicable failures rather than hiding later checks after the first mismatch.

When no matching PO line item exists, do not use an unrelated PO line's quantity as the basis for approval.

Reuse the existing discrepancy-handling workflow wherever practical.
```

**My evaluation:** A matching PO number does not establish that the supplier, material, unit, cumulative quantity and duplicate checks also pass. Automatically approving a match without checking the other fields could cause an incorrect verified quantity.

**Refinement/result:** The Member 3 Use Case formalises all six checks and the Version 11 wireframe separates PO association from final verification. When a genuinely separate delivery is recognised, cumulative quantity is still checked. See Figures 2–6 and the before/after **Comparison 4** in Section 12.2.

**Decision:** Accepted the six-check workflow and modified the investigation logic to retain multiple independent error states.

#### 12.3.2 Recorded stage — Removing unnecessary approval steps

**Original prompt source:** 13-change prompt.

**Original prompt used (verbatim excerpt):**

```text
## CHANGE 5 — REMOVE THE SECOND MANUAL VERIFICATION APPROVAL

The current workflow can require:

QS confirms PO → System re-verifies → Re-verification Result → QS clicks Confirm Verification again → Discrepancy Resolved.

This is unnecessarily repetitive.

### Replace it with:

QS confirms evidence-supported PO association → System automatically re-runs verification.

If all checks pass:

- Mark the DO Verified.
- Mark the discrepancy case Resolved when appropriate.
- Record the results and transition.
- Navigate directly to Discrepancy Resolved.
```

**My evaluation:** The earlier extra QS confirmation step made routine verification repetitive and confused the boundary between a QS investigation decision and the system's re-verification process.

**Refinement/result:** The QS confirms supported association or evidence; the system is represented as re-running the remaining checks. A rejected candidate is kept On Hold rather than being treated as a verification failure. See **Comparison 1** and the PO investigation figures.

**Decision:** Removed an unnecessary second approval concept while preserving controlled critical PM approvals.

#### 12.3.3 Recorded stage — Fixing prototype navigation and obsolete screens

**Original prompt source:**, *MEMBER 3 — FINAL WIREFRAME REFINEMENT, PROTOTYPE ANIMATIONS & LEGACY SCREEN REPLACEMENT*.

**Original prompt used (verbatim excerpt):**

```text
### Main objective

Make Member 3's wireframe complete and suitable for a distinction-level Week 9 submission by:

1. Completing the discrepancy-resolution workflow.
2. Correcting role and status inconsistencies.
3. Checking all CRUD interactions.
4. Adding appropriate Figma prototype animations.
5. Fixing broken or missing navigation connections.
6. Removing superseded Member 3 frames so only the current version of each intended screen exists.
7. Preserving the shared design system and the other four members' work.

Do not unnecessarily redesign the existing interface.
```

**Additional original prompt used (verbatim excerpt, same source):**

```text
### Important animation rules

1. Preserve all functional prototype links.
2. Use Smart Animate only where corresponding layers are compatible.
3. Do not create unnecessary duplicate frames just to show a small animation.
4. Use overlays for simple confirmations and messages.
5. The Back and Cancel actions must return to the correct state.
6. Do not automatically navigate away from important errors before the user reads them.
7. Do not create fake live-loading percentages or misleading real-time data.
8. Avoid animation that makes users wait unnecessarily.
9. Prefer clarity, consistency and accessibility over visual effects.
```

**My evaluation:** Having all the necessary screens is insufficient when actions lead to obsolete frames, when a user cannot return from a confirmation, or when the same state is duplicated without a distinct purpose.

**Refinement/result:** Later versions used clearer primary actions, preserved draft context and separated demonstration routes from ordinary QS controls. The prompt specifically requires checking existing prototype interactions before removing any frames. **Comparison 2** demonstrates a saved-draft action preserved from Version 7 to Version 11.

**Decision:** Accepted the navigation and consistency improvements. **Limit:** The exported images show screen states; a full native Figma Present-mode test still needs to be performed by the team.

#### 12.3.4 Recorded stage — Correcting contradictory resolved statuses

**Original prompt source:**, *MEMBER 3 — FINAL SIX CORRECTIONS & STRICT FIGMA VERIFICATION*.

**Original prompt used (verbatim excerpt):**

```text
# FIX 1 — PO MATCH RESOLVED STILL SHOWS AN UNCONFIRMED PO

### Primary affected frame

`Quantity Surveyor · PO Match · Discrepancy Resolved`

### Existing contradiction

The screen displays:

Case Status: Resolved

DO Verification Status: Verified

But the Case Overview or supporting evidence still says:

PO: Not confirmed

Missing or unreliable PO reference

This is incorrect for the current resolved state.
```

**My evaluation:** A resolved and Verified record cannot still show *PO not confirmed* as its current association status. Historical records can retain the original problem, but the current state must clearly show the confirmed association.

**Refinement/result:** The later PO comparison and result screens distinguish original DO references, proposed candidates, confirmed associations, rejected candidates, and the re-verification outcome. See Figures 2–4 and **Comparison 1**.

**Decision:** Accepted the correction of inconsistent status language and kept original evidence separately for audit purposes.

#### 12.3.5 Recorded stage — Removing redundant Keep on Hold decisions

**Original prompt source:**, *MEMBER 3 — FINAL UX REFINEMENT, REQUEST WORKFLOWS, CONSISTENT SPACING & PROTOTYPE QA*.

**Original prompt used (verbatim excerpt):**

```text
## CHANGE 1 — Remove redundant Keep on Hold decision branches

The system already places discrepant DOs On Hold automatically.

A normal QS investigation should not require a separate Keep on Hold decision merely to maintain the same status.

Inspect all Missing PO, Possible Duplicate and Quantity Mismatch investigations.

Where Keep on Hold does not create a meaningful additional business outcome:

- Remove the redundant decision-selection option.
- Remove its unnecessary Submit Decision path.
- Remove any standalone Recorded Decision screens that exist only for this redundant action.
- Keep Save Draft for unfinished investigations.
- Preserve the automatic On Hold status.
- Preserve legitimate audit records and historical scenarios.
- Maintain the ability to return to Needs Review and resume investigation.

Do not remove a formal hold approval if it is explicitly required by an established business rule.
```

**My evaluation:** A separate action whose only effect is to retain an already-On-Hold case makes the QS process longer without providing a useful decision.

**Refinement/result:** The updated design preserves the original On Hold reason and uses Save Draft / clarification when investigation is not complete, rather than requiring a redundant hold decision. Compare the original and saved PO investigation screens in **Comparison 2**.

**Decision:** Removed the redundant interaction concept while preserving genuine unresolved or manually flagged cases.

#### 12.3.6 Recorded stage — Correcting candidate rejection, drafts and unsupported quantity changes

**Original prompt source:** reproduced **in full in Appendix A** below.

**Direct original excerpts:**

```text
### FIX 2 — Candidate rejection is not failed re-verification (P0)

**Source:** `Quantity Surveyor · PO Match · Confirm Candidate PO` (`354:2043`). The visible `Reject candidate` button currently leads directly to `Quantity Surveyor · PO Match · Re-verification Failed` (`354:2202`). No re-verification occurs merely because QS rejects a candidate.
```

```text
### FIX 3 — Original-DO evidence and the 30 m → 20 m correction (P0)

**Sources:** `Quantity Surveyor · Delivery Quantity Mismatch` (`28:2050`), `Quantity Surveyor · Investigation Draft · Quantity Mismatch` (`326:3184`), `Quantity Surveyor · Investigation Notes Updated · Quantity Mismatch` (`326:3239`), `Quantity Surveyor · Quantity Mismatch · Review Corrected Evidence` (`354:2414`), and `Quantity Surveyor · Quantity Mismatch · Re-verification Result` (`354:2467`). PDF pages 299 and 467–468 show a 30 m submitted quantity, a 20 m claimed correction based on synthetic supplier clarification, and a Verified result even though the sample source file is unavailable.
```

**My evaluation:** These are substantive business-rule defects, not merely stylistic weaknesses. A candidate rejection isn't a completed verification run, and an explanation without corroborating receiving evidence isn't sufficient to reduce the delivered quantity.

**Refinement/result:** Version 11 displays **Candidate Rejected / On Hold** (Comparison 1), preserves **Find Matching PO** on saved drafts (Comparison 2), and retains the original reported **30 m** while a proposed **20 m** remains unaccepted without evidence (Comparison 3). Duplicate evidence is clearly separated into alternatives (Comparison 4).

**Decision:** Accepted corrected navigation and candidate-status logic; rejected the earlier unsupported 30 m → 20 m acceptance.

#### 12.3.7 Direct traceability: prompt → earlier output → revision

| Prompt evidence | Earlier rendered output | Final refined output  | Student evaluation and decision |
|---|---|---|---|
| V8.1 **FIX 2** — distinguish candidate rejection from failed verification | **Comparison 1:** p.408, `<img width="1920" height="1080" alt="before-v7-po-candidate-rejection" src="https://github.com/user-attachments/assets/faaa8eea-f712-4805-ba9c-c752ea6c30d0" />
` | p.434, `<img width="1920" height="1080" alt="after-v11-po-candidate-rejection" src="https://github.com/user-attachments/assets/c1181406-ae28-45ee-8281-4cc927c2fe74" />
` | Rejection remains On Hold, no verification falsely recorded. **Accepted** |
| V8.1 review of draft actions;  navigation objectives | **Comparison 2:** p.216, `<img width="1920" height="1080" alt="before-v7-saved-po-investigation" src="https://github.com/user-attachments/assets/451cecbe-8906-42ee-af91-9e3db8a30d59" />
` | p.235, `<img width="1920" height="1080" alt="after-v11-saved-po-investigation" src="https://github.com/user-attachments/assets/421584c0-a1a0-4bff-b405-0dd10108e28e" />
` | PO search and clarification actions remain available. **Accepted** |
| V8.1 **FIX 3** — original DO evidence and proposed quantity correction | **Comparison 3:** p.432, `<img width="1920" height="1080" alt="before-v7-quantity-correction" src="https://github.com/user-attachments/assets/3e2f0348-0aaa-48bd-9feb-8db0b67e3713" />
` | p.460, `<img width="1920" height="1080" alt="after-v11-quantity-correction" src="https://github.com/user-attachments/assets/bb9bf372-ed45-43f9-aa90-29bb0129353c" />
` | Retain original 30 m, require evidence, remain On Hold. **Rejected earlier acceptance** |
| 13-change prompt's six checks and context-sensitive duplicate evidence | **Comparison 4:** p.409, `<img width="1920" height="1080" alt="before-v7-duplicate-evidence" src="https://github.com/user-attachments/assets/42a57c35-9750-4786-aa79-43f53d9221da" />
` | p.435, `<img width="1920" height="1080" alt="after-v11-duplicate-evidence" src="https://github.com/user-attachments/assets/531990a5-2c49-440b-9f55-7b198422e342" />
` | Separate evidence alternatives; check 60 m excess. **Modified** |

The actual **image pairs appear directly above in Section 12.2**. Links in this table use their exact screenshot basenames for traceability;

#### 12.3.8 What I accepted, modified and rejected

- **Accepted:** Structured six-field verification logic, clearer QS case states, saved-draft continuity, navigation quality checks and role-restricted critical approvals.
- **Modified:** PO association and duplicate flows so that resolving a single warning does not bypass another failed check. Made buttons depend on the actual investigation state.
- **Rejected:** The earlier unsupported quantity correction, misleading re-verification failure after a candidate rejection, redundant Keep on Hold decisions and double-counting a repeated DO.
- **How I validated design changes:** Compared exact Version 7/Version 11 exported screenshots and inspected a scoped JSON reaction audit. I did not present synthetic examples as genuine receiving documents or claim production verification.

**Record limitation:** Full original prompts preserved in the historic `Pasted text` files were longer than the excerpts reproduced here. The excerpts are original wording, with filename and heading recorded. **Appendix A contains the complete preserved V8.1 targeted patch prompt.** The exact first-generation prompt and first generated Figma output remain unverified.


### 12.4 Self-check of the refined design

| Check | Findings in the Version 11 wireframe | Status |
|---|---|---|
| Actors and permissions | QS investigates; PM makes narrowly scoped critical decisions; source DO/PO records cannot be edited by PM through this flow. | **Represented** |
| Automatic checks | PO association, supplier, material, unit, cumulative quantity and duplicate detection are defined. | **Represented in use case / screens** |
| Missing or wrong PO | Search, candidate comparison, confirmation/rejection and On Hold recovery included. | **Represented** |
| Duplicate vs separate delivery | Duplicate excluded; separate delivery rechecked for 60 m excess. | **Represented** |
| Unverified correction | Unsupported 30 m → 20 m does not become Verified. | **Represented** |
| Draft CRUD and audit history | Create/read/update investigation drafts, delete only unsent drafts with confirmation and preserve history. | **Represented** |
| PM approval reasoning | PM provides a reason; rejection preserves original source and On Hold status. | **Represented** |
| Source-image availability | Some synthetic demonstrations have no corresponding signed source image. | **Limited by sample evidence** |
| Live Figma clicks, animation and backend | Screenshots and a scoped connection audit exist; complete native Present-mode playback and production processing are not proven here. | **Represented** |

**Self-check conclusion:** The final use case and wireframe describe the same proposed QS responsibilities and critical exceptions. The documented screens support the intended logic, but this is a **clickable prototype**, not evidence of deployed OCR, real database updates or live approval enforcement.

## 13. References

1. **Nanyang Polytechnic.** (2026). *Web Development Project — Project Guidebook AY2026 S2 (v2.4)* (`26S2 Project Guidebook DIT_CIP.pdf`). Project scope, individual use-case and user-journey requirements, CRUD and submission guidance.
2. **SCCCI.** *SCCCI_PoC_Problem_Statements (1).docx*, Problem Statement 3b. Business problem, DO and claim discrepancies, and proposed performance targets.
3. **Tiong Seng Contractors project brief.** *03_Tiong_Seng_Contractors (1).pdf*. Client background and project context.
4. **Tiong Seng Contractors kickstart summary.** *SCCCI_TiongSeng_Kickstart_Summary (1).pdf*. Client discussion notes on matching DOs with POs and handling exceptions.
5. **Client meeting Q&A.** *QNA during client meeting (1).docx*, PS 3B section. Client clarifications on multiple DOs per PO, missing references, duplicate deliveries, returns and review practices.
6. **Figma.** *Tiong Seng Contractors — Version 11* (`Tiong Seng Contractors version 11(1).fig`; `Tiong Seng Contractors 3(1).pdf`). Interactive wireframe, screen states and screenshots. [View Figma project](https://www.figma.com/design/h4OK3DoSxOAJfukowXnRjL/Tiong-Seng-Contractors?node-id=0-1).
7. **Figma prototype audit.** *Member3_V8_Actual_Figma_Audit version 4(1).json*. Read-only prototype reaction and destination inventory. This audit covers a scoped set of frames, not the complete integrated prototype.
8. **OpenAI.** (2026). *ChatGPT*. https://chatgpt.com/. Used as an AI-assisted drafting and critical-review tool for use-case writing and prototype refinement; not a primary source for client requirements.


## Appendix A — Full original V8.1 Figma refinement prompt

**Source:** `Member3_V8_1_Targeted_Figma_Patch.md` — recovered original file, included here in full as an archival source. It is a later refinement prompt, not the original first-generation input.

````markdown
# Tiong Seng Contractors — Member 3 V8.1 Targeted Figma Patch

## Mandate
Apply a **minimal, safe patch** to the existing Version 8 native Figma design, grounded in `Member3_V8_Actual_Figma_Audit version 2.json` and `Tiong Seng Contractors version 1.pdf` (655 pages). **Do not rebuild, restyle or reorganise the entire integrated file.** Inspect current native Figma node IDs, visibility, interactions and frame content *before* making any change. Create a saved V8 checkpoint.

**Authorised editing scope:** Quantity Surveyor / Member 3 verification and investigation frames, plus **only** the Member 3 critical-approval sections of Project Manager frames. You may inspect but **must not edit** Member 1 PO Management, Member 2 Site Staff/AI Extraction, Member 4 Claims, Member 5 Authentication/User Access, or unrelated Project Manager sections. Do not alter shared components globally. If an update requires another member's screen, report the handoff and leave it untouched.

## Phase 1 — Read-only preflight and route inventory

1. Compare this JSON audit to **the actual current native Figma file**. The audit represents 111 inspected frames, 779 connected layers, 188 *potential* unlinked controls, **zero missing destination IDs**, and **three frames without incoming links or a flow start**. The 188 potential controls are **not automatically 188 defects**: distinguish active controls from active tabs, labels, disabled controls and hidden demo actions.
2. For each frame to be patched, record the exact full layer name and node ID, inbound links, visible buttons, button destinations, transitions, notes, and any saved-draft/resumed variants. Test the QS user path before editing.
3. Do not delete a frame because it looks similar to another frame. `Open`, `Investigating`, `Saved Draft`, `Awaiting Evidence`, `Approved`, `Rejected` and `Resolved` may be distinct legitimate states.
4. Maintain the existing working PO search and selection, duplicate decisions, routine replacement, draft CRUD, PM approval paths, audit history and original-source preservation.

## Phase 2 — Required targeted repairs

### FIX 1 — Incorrect original-document destination (P0)

**Source:** `Project Manager · Delivery Quantity Mismatch` (node `28:543`). The visible `View original document` action currently navigates to `Project Manager · Verified Delivery` (`1:4961`). That is semantically wrong for an On Hold quantity discrepancy.

- Change only this action's destination to the **appropriate same-role, read-only original DO document view**, following the pattern already used by `Project Manager · PO Match Needs Review` and `Project Manager · Possible Duplicate Delivery Order` (both navigate to `Project Manager · Sample Delivery Order`). Verify that the destination truly corresponds to the relevant source/document sample; if not, provide a correctly labelled, synthetic document placeholder inside the authorised Member 3-related PM area.
- Preserve the existing status `On Hold`; do not navigate to Verified or imply acceptance.
- Verify the document view's Back/Close path returns to the correct quantity investigation. Avoid introducing source-edit permissions.

### FIX 2 — Candidate rejection is not failed re-verification (P0)

**Source:** `Quantity Surveyor · PO Match · Confirm Candidate PO` (`354:2043`). The visible `Reject candidate` button currently leads directly to `Quantity Surveyor · PO Match · Re-verification Failed` (`354:2202`). No re-verification occurs merely because QS rejects a candidate.

- For the reject action, create or repurpose a **Candidate Rejected — On Hold** result showing the rejected PO, QS reason, original DO reference unchanged, no quantity accepted, and next actions (`Search another PO`, `Request Clarification`, `Return to Needs Review`). Only create a new frame if the existing one is needed for a *real* failed verification path.
- Retain the actual failed-check demo in `Member 3 · Prototype Tests`, without misleadingly exposing it as the outcome of a candidate rejection.
- Align the relevant audit-history event with **Candidate rejected / PO association unconfirmed**, not `Re-verification failed` or `clarification requested` unless those actions actually occurred.

### FIX 3 — Original-DO evidence and the 30 m → 20 m correction (P0)

**Sources:** `Quantity Surveyor · Delivery Quantity Mismatch` (`28:2050`), `Quantity Surveyor · Investigation Draft · Quantity Mismatch` (`326:3184`), `Quantity Surveyor · Investigation Notes Updated · Quantity Mismatch` (`326:3239`), `Quantity Surveyor · Quantity Mismatch · Review Corrected Evidence` (`354:2414`), and `Quantity Surveyor · Quantity Mismatch · Re-verification Result` (`354:2467`). PDF pages 299 and 467–468 show a 30 m submitted quantity, a 20 m claimed correction based on synthetic supplier clarification, and a Verified result even though the sample source file is unavailable.

- Where a supplied signed DO sample **actually exists**, show a visible read-only source-image preview or thumbnail next to the submitted/extracted value, with an Open/Zoom action; reuse the correct source sample. Do not invent that a source image is available when it is not.
- When no source image exists in the supplied demonstration, show a clear `Synthetic sample / Original image not supplied` placeholder. Do not silently claim the photo proves a correction.
- Separate **(A)** an OCR/transcription correction where the signed DO itself visibly supports the corrected value, from **(B)** a genuine 30 m physical delivery against a 20 m PO balance.
- In case A, show `original source value`, `AI extracted value`, `corrected working value`, `QS reason`, `evidence`, and successful re-verification only if the evidence actually supports the value. Keep an audit trail.
- In case B, keep 30 m as the physical delivery and the 10 m excess On Hold. A phone call or unsupported supplier statement alone must not turn 30 m into 20 m. Route a genuine exception through the existing PM-approval/authorised PO amendment process.
- Preserve an **independent synthetic resolved demo** only if the evidence is explicitly described as a simulated corrected signed DO or receiving confirmation that really supports 20 m. If the sample has no such evidence, modify the outcome to `Awaiting Evidence / On Hold` instead of Verified. Do not falsify supplied documents or silently change record facts.
- Apply a consistent evidence-preview pattern in **PO Match** and **Possible Duplicate** only where a corresponding original source actually exists. Preserve notes, tabs and draft actions.

### FIX 4 — Three unlinked legacy audit-history frames (P1)

The JSON reports zero incoming links and no flow start for:

1. `Member 3 · Discrepancy Audit History · PO Match · Keep on hold` (`326:2569`)
2. `Member 3 · Discrepancy Audit History · Duplicate · Keep on hold` (`326:3070`)
3. `Member 3 · Discrepancy Audit History · Quantity Mismatch · Keep on hold` (`326:3571`)

- Check their actual contents and outgoing links against the current `Open`, `Awaiting Evidence`, `On Hold`, `Resolved` and request-recorded history views.
- If they are superseded by current automatic On Hold statuses, **report them as recommended archive candidates by full name and ID**, and keep them out of the active demo area. **Do not permanently delete without user approval.**
- If they contain a unique needed history event, wire a contextually correct incoming path instead; do not add random links merely to reduce the orphan count.

### FIX 5 — PM approval reason and limited permissions (P1)

**Source:** `Project Manager · Critical Approval · Overdelivery Details` (`559:3200`) and corresponding `Duplicate Override Details`, `Verified DO Correction Details` and `Overdelivery · 60 m Details` frames. PDF page 57 currently displays both an example approve reason and an example reject reason together as static text.

- On each PM approval detail view, show **one clearly labelled decision-reason input** or a credible clickable prototype sequence representing entering an actual reason. Require a reason for both Approve and Reject; demonstrate an empty-reason validation state where practical.
- Only enable the authorised Approve/Reject outcome after reason validation. Preserve the record, QS recommendation, PM identity, decision, time and audit history.
- PM approval must not edit DO/PO fields or automatically mark an overdelivery as Verified. Keep remaining PO/contract conditions On Hold when applicable.
- **Do not edit Member 5's `User Access` frames.** Instead report the specific integration dependency: its PM role wording currently says View/View & Export, but Member 3 critical-approval actions require a narrow `Approve/Reject assigned critical DO–PO requests` permission.

### FIX 6 — Small but important screen-state consistency (P1)

- Verify the `Find Matching PO` and `Request PO Clarification` actions remain available on `Quantity Surveyor · PO Match Needs Review`, `Quantity Surveyor · Investigation Draft · PO Match` and `Quantity Surveyor · Investigation Notes Updated · PO Match`.
- Verify `Compare available evidence` and the secondary evidence-request action remain available on Open, Saved Draft and Notes Updated duplicate states.
- Verify `Review supported correction`, `Request Quantity Clarification` and `Request PM Approval · genuine overdelivery` remain available on Open, Saved Draft and Notes Updated quantity states.
- **Do not recreate existing working buttons.** Repair only a proven inconsistent/missing variant. Preserve the separate Delete Draft confirmation.
- Hidden demo actions and hidden `Edit notes` layers need not be connected visibly. If cleanup helps, leave them hidden or move authorised demo shortcuts to `Member 3 · Prototype Tests`, preserving working test paths.

### OPTIONAL (P2) — Return/re-delivery clarity without scope creep

PDF page 304 contains `Return or Re-delivery Needs Review` with little evidence for QS. If this is an intended Member 3 workflow, add a concise case detail or link showing original DO, return/redelivery reference, net accepted quantity and evidence, and retain On Hold until resolved. If this page belongs to Member 2, **do not edit it**: list the minimum QS handoff requirement instead. Do not create multiple unnecessary frames.

## Phase 3 — Visual spacing and usability checks

- Preserve the Tiong Seng navy sidebar, blue primary buttons, type hierarchy and existing dimensions.
- Use consistent main-content left/right margins across affected frames. Align page heading, summary/status card, evidence cards, notes, and action row.
- Apply an 8/16/24/32 px spacing system: ~8 px label-value, 16 px sibling controls, 24 px inner groups, 32 px major sections as appropriate. **Equal hierarchy = equal X/Y gaps**; not every unrelated gap must be numerically identical.
- Prefer a single primary action per state; secondary clarification, draft and navigation controls should not visually compete. No overflow, clipping, misaligned cards or off-frame buttons.
- For each changed frame, measure X/Y positions, horizontal margins and representative vertical gaps. Maintain equivalent spacing in Saved Draft/Updated Notes/Resolved variants.

## Phase 4 — Rewire, animate and actually test

- Before editing any relevant source or destination, capture its original node ID, inbound/outbound edges, action type, trigger, and transition. Preserve node IDs where possible.
- Add Figma prototype interactions for every newly introduced active button, modal, back arrow and result state. Use the existing animation convention (currently many main-content transitions use ~180–220 ms dissolve); preserve any Back/Close behaviour.
- Do not claim all 188 potential unlinked controls are defects. Do not claim zero missing destinations means zero wrong destinations.
- Test the **actual native prototype** from a QS entry point for: PO suggestion → search → compare → confirm; candidate rejection → On Hold (without fake rerun); PO clarification; quantity signed-source cross-check; true overdelivery → PM request → PM Approve/Reject → QS sees result; duplicate → confirm, separate delivery, routine replacement or critical correction; save/edit/reopen/delete draft; audit history; PM document view.
- Confirm no changed button points to a wrong role's view, a Verified screen for an unresolved DO, an obsolete frame or a missing destination. Check proper status and quantity outcomes and preserved original source data.
- Record PASS, FAIL or BLOCKED for each test; a static PDF screenshot is not a prototype interaction test.

## Phase 5 — Required patch report and stop rules

Return:

1. **Exact edited frames** — full native Figma layer name, node ID, what changed, why, prototype destination and transition.
2. **Exact new frames** — only if necessary, with entry/exit links and reason they cannot be consolidated.
3. **Orphan/obsolete frames** — full names, IDs, Keep/Archive/Remove recommendation, and whether user approval is still required. Do not permanently delete without approval.
4. **Scope proof** — confirm Members 1, 2, 4, 5 and unrelated PM features unchanged; document the separate Member 5 permissions handoff.
5. **Measured layout audit** — alignment/margins/vertical gaps for each modified state.
6. **Native prototype test matrix** — scenario, start frame, action, destination, expected status, actual status, animation and PASS/FAIL/BLOCKED.
7. **Outstanding issues** — especially when a source document is unavailable or a decision requires an unconfirmed business rule.

**Stop and ask the user** before any destructive deletion, any change outside authorised scope, any change to verified business quantities without supporting evidence, or when an existing connection/frame purpose cannot be established. Otherwise implement only the grounded, scoped repairs above. Do not declare V8.1 complete until the native prototype has been checked.
````
