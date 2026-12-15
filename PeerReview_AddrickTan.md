# Peer Review — Progress Claim & Reconciliation Management

**Project:** Project 3B — Tiong Seng Contractors  
**Feature Owner:** Addrick Tan (Member 4)  
**Document Reviewed:** UseCase_AddrickTan.md 
**Review Status:** Peer review completed — implementation validation pending.


## 1. Review Objectives

- Evaluate alignment with the company's business needs.
- Assess the completeness and usability of the proposed workflow.
- Verify integration with other project modules.
- Identify weaknesses and opportunities for improvement.
- Document refinements made in response to peer feedback.


## 2. Peer Review Feedback

### 2.1 Member 1 — Purchase Order Management

**Reviewer Name: Tan Yi Xuan**  
**Review Date: 14 December 2026**  

**Review Focus:** Supplier information, PO references, material details, ordered quantities and units of measurement.

**Feedback:**

I think the progress claim and reconciliation module has a clean and straightforward layout. The separation of claimed quantity, verified quantity and difference makes it easy for Quantity Surveyors to identify discrepancies without having to go through every delivery record manually. This complements my procurement module as the purchase order provides the original ordered quantities for reference. One improvement I would suggest is providing a clear reference to the relevant purchase orders when a supplier's monthly claim involves multiple POs, so that the Quantity Surveyor can trace the claimed materials back to their respective orders more easily.


### 2.2 Member 2 — DO Management & AI Extraction

**Reviewer Name: Ng Peh Yee**  
**Review Date: 14 December 2026**  

**Review Focus:** Delivery record accuracy, extracted information, held delivery references and integration with progress claim reconciliation.

**Feedback:**

I like how the Progress Claim Reconciliation module has a simple and straightforward layout. The comparison between claimed quantities, verified quantities and differences allows users to identify discrepancies at a glance without having to go through multiple records manually. One improvement I would suggest is displaying the relevant held DO references alongside quantity discrepancies, allowing users to trace the possible cause of a mismatch more efficiently.


### 2.3 Member 3 — DO–PO Verification & Discrepancy Management

**Reviewer Name: Lim Li Long**  
**Review Date: 14 December 2026**  

**Review Focus:** Verified delivery quantities, excluded deliveries, discrepancy handling and historical claim accuracy.

**Feedback:**

I like that the module clearly separates claimed quantity, verified quantity and the difference. It also excludes DOs that are still on hold, which helps prevent incorrect claims. One improvement I would suggest is testing what happens when a previously verified DO is corrected after a claim has been finalised, to ensure the original claim history is still preserved.


### 2.4 Member 5 — Authentication & User Management

**Reviewer Name: Bennett Tay**  
**Review Date: 14 December 2026**  

**Review Focus:** User roles, access restrictions, Quantity Surveyor and Project Manager permissions.

**Feedback:**

I find the progress claim comparison easy to follow because I can see how much the supplier claimed, how much the team verified and where the difference comes from. I also like that the Quantity Surveyor can see which deliveries are still on hold. One thing I’d suggest is checking the claim screen using both the Quantity Surveyor and Project Manager accounts. Since I’m handling user access, I’d want to make sure the actions each person sees match the permissions in my module, especially when it comes to who can finalise a claim.


## 3. Response to Peer Feedback

| Reviewer | Feedback Received | Action Taken | Justification | Status |
|---|---|---|---|---|
| Tan Yi Xuan (Member 1) | Improve traceability for claims involving multiple POs. | Retain linked PO references in the supporting delivery records. Further multi-PO testing is required. | Allows the QS to trace claimed materials to their respective purchase orders. | Partially addressed |
| Ng Peh Yee (Member 2) | Display held DO references alongside discrepancies. | The prototype displays excluded held delivery evidence alongside verified delivery records. Displaying a specific held DO reference requires further checking. | Helps the QS identify the source of unsupported quantities. | Partially addressed |
| Lim Li Long (Member 3) | Preserve finalised claim history following subsequent DO corrections. | The prototype specifies a read-only finalised claim snapshot. Historical record protection will be validated during implementation. | Prevents subsequent delivery corrections from silently changing historical reconciliation results. | Addressed in design |
| Bennett Tay (Member 5) | Ensure QS and PM permissions are consistent. | Updated the use case to reflect Version 11, restricting the PM to view and export access while retaining claim management and finalisation for the QS. | Prevents unauthorised claim modification and finalisation. | Addressed in documentation |


## 4. Post-Refinement Validation

| Review Area | Validation Method | Result |
|---|---|---|
| PO traceability | Review the supporting delivery records in the reconciliation screen. | Linked PO references are displayed. Multi-PO claim testing remains required. |
| Held delivery evidence | Review the quantity mismatch scenario. | Held delivery quantities are displayed and excluded. Specific held DO references require further checking. |
| Claim history protection | Review the finalisation confirmation and historical claim screens. | Read-only claim snapshots are specified in the design. Database-level protection requires implementation testing. |
| User permissions | Compare the Version 11 access-control matrix with the updated use case. | The updated use case reflects PM view and export permissions. Role-specific access enforcement requires implementation testing. |


## 5. Personal Reflection

After receiving feedback from my group members, I realised that there are other things I need to consider besides just making sure the claimed and verified quantities match.

Their feedback helped me understand the importance of having clear PO and DO references, preserving past claim records and ensuring that users only have access to the functions they are authorised to use.

I also learnt that my module relies heavily on the other members' modules, so it is important to make sure that our features work well together. Based on their feedback, I have updated my use case and identified areas that require further testing during the development stage.


## 6. Final Review Outcome

After reviewing the feedback from all four of my group members, I believe my module addresses the company's business needs and works well with the other modules.

I have updated my use case based on their feedback, especially regarding user permissions and the preservation of past claim records. There are still areas that require further testing, such as handling claims involving multiple POs and ensuring that historical claim records remain unchanged.

Overall, the peer review helped me identify areas that I had overlooked and better prepare my module for the development stage.
