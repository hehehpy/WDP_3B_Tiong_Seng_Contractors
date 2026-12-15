# Employee authentication and access management

## 1 Feature overview

| Information | Details |
|---|---|
| Project | 3B · Automated Delivery Order Verification and Progress Claim Reconciliation |
| Client | Tiong Seng Contractors |
| Feature owner | Bennett Tay · Member 5 · Week 9 proposal |
| Primary actors | Administrator. Employees sign in. The Administrator manages accounts and assignments. |
| Business roles | Procurement, Site Staff, Quantity Surveyor and Project Manager |
| Supporting services | Authentication, access control and activity history |
| Objective | Give employees the access their current duties require while keeping earlier work traceable. |
| Prototype | [Open the Administrator flow](https://www.figma.com/proto/h4OK3DoSxOAJfukowXnRjL/Tiong-Seng-Contractors?node-id=219-11149&starting-point-node-id=219%3A11149) |

### Business need

At Tiong Seng Contractors, Procurement issues purchase orders (POs), Site Staff submit delivery orders (DOs), and Quantity Surveyors (QSs) investigate discrepancies and reconcile claims. If a Site Staff employee becomes a QS but keeps delivery submission rights, the same person could submit and verify a delivery. An outdated project assignment could also expose another project’s records.

The Administrator needs to see which rights will change before saving an assignment. When someone leaves, the team must still be able to identify who submitted a delivery or approved a decision.

**User story** — As the Administrator, I want to check what an employee will gain and lose before I change their role, so their access matches their current project duties and their earlier records remain traceable.

**Reading guide**

| Part | Sections |
|---|---|
| Scope | [2. Actors and responsibilities](#2-actors-and-responsibilities) · [3. Use case catalogue](#3-use-case-catalogue) |
| Behaviour | [4. Detailed use cases](#4-detailed-use-cases) · [5. Business rules and validation](#5-business-rules-and-validation) · [6. CRUD and prototype traceability](#6-crud-and-prototype-traceability) · [7. Administrator journey](#7-administrator-journey) |
| Evidence | [8. AI evaluation and refinement](#8-ai-evaluation-and-refinement) · [9. Prompt and testing record](#9-prompt-and-testing-record) · [10. Self-check and peer review](#10-self-check-and-peer-review) · [11. Supporting evidence and references](#11-supporting-evidence-and-references) |

## 2 Actors and responsibilities

| Participant | Role in the workflow | Responsibility |
|---|---|---|
| Employee | Primary actor in UC-01 | Sign in and open the workspace assigned to the account. |
| Administrator | Primary actor in UC-02 to UC-08 | Review identities, manage assignments and inspect account history. |
| Authentication service | Supporting component | Check credentials and active status before granting access. |
| Access control service | Supporting component | Apply role and project restrictions to each requested operation. |

### Demonstration personas

| Employee | ID | Purpose |
|---|---|---|
| Ryan Koh | EMP-1005 | Administrator responsible for employee access. |
| Aaron Tan | EMP-1009 | Joins Project A as Site Staff, then moves to quantity surveying. |
| Marcus Lee | EMP-1003 | Existing Site Staff employee used for search. |
| Chloe Lim | EMP-1010 | Unused login created in error in a separate scenario. |
| Chloe Wong | EMP-1006 | Existing employee whose similar name makes the ID check important. |

The scenario assumes Ryan has received an authorised staffing instruction. The decision to change duties takes place outside the application. The names and project are demonstration data. Each change below is a separate event over time.

### Role permissions

| Function | Administrator | Procurement | Site Staff | Quantity Surveyor (QS) | Project Manager (PM) |
|---|---|---|---|---|---|
| Sign in | Yes | Yes | Yes | Yes | Yes |
| Employee Management | Manage | — | — | — | — |
| User Access | View rules | — | — | — | — |
| Purchase Orders | — | Manage | — | — | View proposed |
| Delivery Orders | — | — | Manage, AI import and submit | View | View |
| DO–PO Verification | — | — | — | Investigate and resolve | Monitor and decide critical requests |
| Progress Claims | — | — | — | Manage and finalise | View and export preview |

A dash means no direct module access is specified here. A QS may inspect linked PO evidence during verification. The PM can approve or reject a critical referral with a reason, without editing the original delivery. Direct PM access to Purchase Orders still needs team confirmation.

Business access is limited to the assigned project. Ryan administers accounts across the organisation. The permissions table describes the proposed design. The prototype displays the rules, while the coded application must enforce them.

#### Sign-in by role

All five roles initiate sign-in. An active employee enters their ID and password. The application should use the saved role and project assignment to determine access. The Figma demo selector (1:3039) lets a presenter simulate each identity. It is not an employee permission control.

| Employee | First screen after valid sign-in | Export frame |
|---|---|---|
| Project Manager | Project Overview | 1:3256 |
| Procurement | Purchase Orders | 1:3789 |
| Site Staff | Delivery Orders | 1:4492 |
| Quantity Surveyor | DO–PO Verification | 1:5210 |
| Administrator | Employee Management | 219:6627 |

Only the Administrator continues to account management. The business roles carry out their own project work outside this use case.

### How access affects the five modules

| Owner | Module | What the assignment controls |
|---|---|---|
| Member 1 | Purchase orders | Procurement can create and update POs for the assigned project. |
| Member 2 | Delivery orders | Site Staff can import, correct and submit DOs. A shared role alone should never grant access to a colleague’s private draft. |
| Member 3 | Verification | QSs investigate discrepancies. Project Managers (PMs) decide critical referrals without editing the source DO. |
| Member 4 | Progress claims | QSs prepare and finalise claims. PMs can review claims and preview exports. |
| Member 5 | Employee access | The Administrator assigns roles and projects. Managing access does not grant the business permissions being assigned. |

## 3 Use case catalogue

| ID | Use case | Primary actor | Purpose |
|---|---|---|---|
| [UC-01](#uc-01) | Employee sign-in | Employee | Authenticate |
| [UC-02](#uc-02) | Employee search | Administrator | Read |
| [UC-03](#uc-03) | Account creation | Administrator | Create |
| [UC-04](#uc-04) | Role and project assignment | Administrator | Update |
| [UC-05](#uc-05) | Account deactivation | Administrator | Update |
| [UC-06](#uc-06) | Account reactivation | Administrator | Update |
| [UC-07](#uc-07) | Eligible account deletion | Administrator | Delete |
| [UC-08](#uc-08) | Activity history | Administrator | Read |

## 4 Detailed use cases

AF identifies an alternative flow. EF identifies an exception that requires correction or stops the operation.

The main journey follows Ryan and Aaron. UC-07 resets the register to its original eight employees for Chloe’s independent example. System responses describe intended behaviour. [Section 10](#10-self-check-and-peer-review) identifies what the saved prototype demonstrates.

### UC-01

**Employee sign-in**

| Attribute | Details |
|---|---|
| Primary actor | Employee, demonstrated by Ryan Koh as Administrator. |
| Goal | Reach the workspace appropriate to the saved role and project. |
| Trigger | An employee needs access. Ryan has received an onboarding request for Aaron. |
| Preconditions | The employee has an active account and the sign-in screen is available. |

| Step | User action | Expected system response |
|---|---|---|
| 1 | Enter an employee ID and password and select **Sign in**. | Check the credentials and active status, then open the assigned workspace. |
| 2 | As Ryan, open **User Access** from Employee Management. | Show the predefined permissions for each role. Ryan’s initial register contains eight employees. |
| 3 | Compare Site Staff with QS and return to the register. | Show that Site Staff can submit deliveries. Keep all eight records unchanged. |

**Exceptions** — Empty fields produce individual required-field messages. Incorrect credentials produce “Invalid employee ID or password.” Neither route opens the register. Ryan corrects the credentials and retries step 1.

**Access exceptions for the coded application** — If an account is inactive, deny sign-in and provide a route to contact the Administrator. If a signed-in employee requests a restricted module or an unassigned project, return them to their permitted workspace without displaying the restricted record. These are proposed behaviours. The export demonstrates credential errors and role-specific destinations.

**Postcondition** — The employee reaches the authorised workspace. Ryan identifies the appropriate role for Aaron. No employee record has changed.

### UC-02

**Employee search**

| Attribute | Details |
|---|---|
| Primary actor | Ryan Koh, Administrator.   |
| Goal | Confirm the employee’s identity, role and project before making changes.   |
| Trigger | Ryan needs to check whether an account already exists or confirm its current assignment.   |
| Preconditions | Ryan is signed in and can access the register. |

| Step | User action | Expected system response |
|---|---|---|
| 1 | Search for Marcus Lee by name or ID. | Display matching employees. |
| 2 | Check EMP-1003 and select **View**. | Show Site Staff, project, status and accessible modules. |
| 3 | Close the details. | Return to the register without changing access. |

**Alternative** — Filter by Site Staff, Project A or Inactive, then reset the filters. If the intended employee already exists, inspect that record before choosing an update or reactivation. If no account exists, continue to UC-03.

**Exception** — If the ID belongs to someone else, stop and verify the request. Do not overwrite the existing employee.

**Postcondition** — Ryan has identified the appropriate record or established that a new account is needed. Viewing records changes no access.

### UC-03

**Account creation**

| Attribute | Details |
|---|---|
| Primary actor | Ryan Koh, Administrator.   |
| Goal | Give Aaron a unique Site Staff login for Project A.   |
| Trigger | Aaron joins Project A and needs to submit deliveries.   |
| Preconditions | Ryan is authenticated. Aaron has no existing account and his employee ID is available. |

| Step | User action | Expected system response |
|---|---|---|
| 1 | Select **+ Add Employee**. | Display the employee information and access fields. |
| 2 | Enter EMP-1009, Aaron Tan and aaron@example.com. | Display the entered identity details. |
| 3 | Select Site Staff and Project A. | Preview Delivery Orders with Manage, AI Import and Submit access. |
| 4 | Compare the preview with Aaron’s duties and select **Create Account**. | Validate the form, add one active employee and return to the register. |
| 5 | Open Aaron’s row using **View**. | Show EMP-1009, Site Staff, Project A and Active. |

| ID | Condition | Response | Safe outcome |
|---|---|---|---|
| AF-03.1 | Ryan cancels. | Return to the register. | No account created. |
| EF-03.1 | Required detail, role or project missing. | Highlight missing fields and allow correction. | No partial account. |
| EF-03.2 | EMP-1001 belongs to Daniel Tan. | Reject the duplicate. Check Aaron’s ID and retry with EMP-1009. | Daniel’s account remains unchanged. |
| EF-03.3 | Email entered as `aaron@`. | Request a valid address. | Creation stays blocked until corrected. |

**Postcondition** — The register contains nine employees, eight active and one inactive. The account is active. Initial password setup is a separate employee task.

### UC-04

**Role and project assignment**

| Attribute | Details |
|---|---|
| Primary actor | Ryan Koh, Administrator.   |
| Goal | Grant verification duties and remove delivery submission rights in one change.   |
| Trigger | Aaron changes duties on Project A.   |
| Preconditions | EMP-1009 is active as Site Staff. Ryan has confirmation of the new assignment. |

| Step | User action | Expected system response |
|---|---|---|
| 1 | Open EMP-1009 and select **Edit Employee**. | Retain the read-only ID and Project A. |
| 2 | Change Site Staff to Quantity Surveyor. | Replace DO submission with view-only access. Add verification, discrepancy resolution and claim management including finalisation. |
| 3 | Check the permissions gained and lost. Select **Save Changes**. | Save the replacement role on the existing account. |
| 4 | Reopen EMP-1009. | Show QS and Project A together. |

**Alternative assignment** — If Aaron changes projects without changing duties, Ryan should check the approved project, retain the role, replace the assignment and reopen the record to confirm it. If a required project is missing, keep the previous assignment and request a valid project. The export shows Project A and a role change. It does not demonstrate a second project.

**Alternative** — If the preview is wrong, select **Cancel**. Aaron remains Site Staff. No changes are committed.

**Postcondition** — The employee ID, project and record count are unchanged. The QS role replaces the Site Staff role. Ryan can review the new assignment in Employee Details.

**Control to validate during development** — A former Site Staff member could still encounter a DO they submitted before changing roles. Preventing self-verification of that earlier DO requires a separate record-level check. The role change alone cannot establish this.

### UC-05

**Account deactivation**

| Attribute | Details |
|---|---|
| Primary actor | Ryan Koh, Administrator.   |
| Goal | Block sign-in while retaining the employee’s work and assignments.   |
| Trigger | Aaron temporarily stops working across all assigned projects.   |
| Preconditions | The correct account is active and Ryan has authority to suspend it. |

| Step | User action | Expected system response |
|---|---|---|
| 1 | Find EMP-1009 and select **Deactivate**. | Show employee identity, role and project. |
| 2 | Check Aaron’s QS assignment and choose **Temporary leave**. | Display the reason and consequences for all assignments. |
| 3 | Confirm **Deactivate Account**. | Mark the account inactive and show a reason receipt. |
| 4 | Filter Employee Management by Inactive. | Show Aaron and Ethan. Nine accounts remain, seven active and two inactive. |

| ID | Condition | Response | Safe outcome |
|---|---|---|---|
| AF-05.1 | Employment ends. | Select **Employment ended** and confirm. | Access suspended and work retained. |
| AF-05.2 | Only one assignment ends. | Review the project assignment separately. | Other authorised projects remain available. |
| AF-05.3 | Ryan cancels or sees the wrong role. | Stop and verify the record. | Account remains active. |
| EF-05.1 | Reason missing or Other unexplained. | Request the missing information. | No status change. |

**Postcondition** — Sign-in should be blocked and prior work retained. The wireframe demonstrates an inactive account. Backend enforcement remains to be implemented.

### UC-06

**Account reactivation**

| Attribute | Details |
|---|---|
| Primary actor | Ryan Koh, Administrator.   |
| Goal | Restore authorised access without reviving obsolete permissions.   |
| Trigger | Aaron returns under an authorised assignment.   |
| Preconditions | Ryan has verified the request and identified the inactive EMP-1009. A historical enquiry alone does not authorise access. |

| Step | User action | Expected system response |
|---|---|---|
| 1 | Open **Reactivate** for inactive EMP-1009. | Show the previous reason, project and role. |
| 2 | Choose **Return from temporary leave** and compare permissions with the approved assignment. | Show QS access with view-only Delivery Orders. |
| 3 | Acknowledge the access review and confirm. | Display the receipt and restore Active status. |
| 4 | Reopen EMP-1009, check history and sign out. | Show QS on Project A and both reasons, then return to sign-in. |

| ID | Condition | Response | Safe outcome |
|---|---|---|---|
| AF-06.1 | Employee formally returns after employment ended. | Choose **Re-employment** and review the approved assignment. | Access restored only after confirmation. |
| EF-06.1 | Reason missing or review unchecked. | Request the missing input. | Account stays inactive. |
| EF-06.2 | Duties have changed. | Cancel and select **Review or correct assigned access**. Correct the assignment and review again. | Editing alone cannot restore access. |

**Postcondition** — Eight active, one inactive, nine total. A returning Site Staff account retains delivery submission. A returning QS should have view-only Delivery Orders, verification and claims access.

**Site Staff alternative** — From 219:7079, suspend Aaron before changing duties. Use Employment ended and later Re-employment. The saved path includes 219:9883, 658:19765, 220:2006, 220:3385, 658:20536, 220:2507 and 220:3681. This branch preserves Site Staff throughout.

### UC-07

**Eligible account deletion**

| Attribute | Details |
|---|---|
| Primary actor | Ryan Koh, Administrator.   |
| Goal | Remove only an unused login and retain evidence of the decision.   |
| Trigger | Ryan discovers that Chloe Lim’s account was created by mistake.   |
| Preconditions | Ryan is signed in as Administrator. This independent demo starts with the original eight accounts. Step 1 recreates the mistake for testing.   |
| Deletion conditions | Before step 4, the account must be inactive, with no prior sign-in or linked business records. Ryan cannot delete his own account or remove the last active Administrator. |

| Step | User action | Expected system response |
|---|---|---|
| 1 | From the initial register, choose **Unused account demo** and create EMP-1010. | Register shows nine accounts, eight active. |
| 2 | View Chloe Lim, select Deactivate Account and confirm the preset reason Account created by mistake. | Nine accounts remain. Two are inactive. |
| 3 | Reopen Chloe Lim and check identity, last sign-in and linked records. | The eligible account offers Delete Account. |
| 4 | Read the irreversible deletion warning, tick the acknowledgement and confirm. | The system should recheck eligibility immediately before deletion. The success branch removes the login and displays confirmation. |
| 5 | Search EMP-1010, reset the search and open View Activity History. | No matching account remains. The creation, deactivation and deletion events remain attributable to Ryan. |

| ID | Condition | Response | Safe outcome |
|---|---|---|---|
| AF-07.1 | Ryan cancels. | Return to inactive details. | No deletion event. |
| AF-07.2 | Chloe is needed again before deletion. | Review Site Staff access through UC-06. | No permanent deletion. |
| EF-07.1 | Acknowledgement missing. | Show the warning and allow correction. | No account removed. |
| EF-07.2 | A linked record appears before confirmation. | Block deletion. Select **Return to inactive employee**. | Nine accounts remain. Chloe is inactive with one linked record and no deletion event. |
| EF-07.3 | Account is active or has prior use. | Explain why deletion is unavailable. | Preserve identity, status and work. |

**Postcondition** — Eight accounts remain, seven active and one inactive. Chloe Wong remains. Chloe Lim has no login, permission assignment or reactivation route. Administrative events retain an independent snapshot. The example demonstrates the intended result with preset frames.

### UC-08

**Activity history**

| Attribute | Details |
|---|---|
| Primary actor | Ryan Koh, Administrator.   |
| Goal | Identify who changed access and verify the outcome without altering records.   |
| Trigger | Ryan receives a request to explain an account change.   |
| Preconditions | Ryan is signed in as Administrator. A relevant administrative event exists, even if its target login has since been deleted. |

| Step | User action | Expected system response |
|---|---|---|
| 1 | Open **View Activity History** from the register or open an existing employee’s activity. | Show the available administrative events. |
| 2 | Compare the employee ID, actor, time and previous and resulting values with the receipt. | Show both reasons in the paired QS examples. Other examples may refer to a separate receipt. |
| 3 | Return to the originating screen. | Preserve the register state. A deleted login remains absent. |

**Exception** — If the reason cannot be retrieved later, record that evidence gap. The intended application must store the actual reason with the event. History is read-only and must not contain credentials.

**Postcondition** — The review changes no accounts. A proposed audit table in the same database retains the event independently of the deleted login.

## 5 Business rules and validation

| Rule | Required behaviour | Use case |
|---|---|---|
| BR-01 | Only active accounts with valid credentials can sign in. | 01 |
| BR-02 | Each employee ID identifies one account. | 03 |
| BR-03 | Only Administrators can manage employee accounts and inspect administrative history. | 02–08 |
| BR-04 | Business access follows both role and assigned project. | 01, 04 |
| BR-05 | A replacement role removes obsolete rights. | 04 |
| BR-06 | Deactivation blocks access across projects and preserves prior contributions. | 05 |
| BR-07 | Restoration requires a fresh review of duties and project access. | 06 |
| BR-08 | At deletion, recheck inactive status, no prior sign-in and no linked business records. | 07 |
| BR-09 | Protect the acting Administrator and the last active Administrator from deletion. | 07 |
| BR-10 | Keep activity history independent of the login so earlier decisions remain attributable. | 08 |

### Validation and recovery

| Check | Failure | Expected response |
|---|---|---|
| Credentials | Blank field or incorrect credentials | Identify blank fields or give a generic sign-in error. Allow retry without displaying records. |
| Employee ID | EMP-1001 already belongs to Daniel | Reject the duplicate and preserve Daniel’s record. |
| Email | Incomplete address such as `aaron@` | Request a valid address before creation. |
| Assignment | Missing role or required project | Keep the previous assignment until corrected. |
| Deactivation | Missing reason or unexplained Other | Request the missing information before confirmation. |
| Reactivation | Missing reason or unchecked review | Keep the account inactive until both are supplied. |
| Deletion | Missing acknowledgement or newly linked work | Request acknowledgement or block deletion and return to protected details. |

### Account lifecycle

| Starting state | Action | Result | History |
|---|---|---|---|
| No account | Create | Active | Record creation |
| Active | Replace role | Active with revised rights | Retain previous and new values |
| Active | Deactivate | Inactive | Keep work and record the reason |
| Inactive | Review and reactivate | Active with approved rights | Record the return reason |
| Inactive and eligible | Confirm permanent deletion | Login removed | Retain event snapshots |
| Inactive with linked work | Attempt deletion | Still inactive | Keep linked work and show no successful deletion |

## 6 CRUD and prototype traceability

### CRUD coverage

| Operation | Demonstration |
|---|---|
| Create | UC-03 adds an employee after validating identity. |
| Retrieve | UC-02 finds the employee. UC-08 retrieves historical actions. |
| Update | UC-04 changes duties. UC-05 and UC-06 change account status. |
| Delete | UC-07 permanently removes an eligible unused login. Suspension alone is an update. |

### Acceptance checks and evidence

These are expected results. The links lead to design evidence or saved frame IDs. A screenshot alone cannot verify server-side enforcement.

| Check | Journey and use case | Decision to check | Observable result | Evidence |
|---|---|---|---|---|
| TC-01 | 1 · UC-01  | Try an invalid password, then valid Administrator credentials.  |  The error screen exposes no records. A successful retry opens Employee Management. | [Login errors](#login-errors) |
| TC-02 | 2 · UC-02  | Inspect Marcus Lee, then return to the register.  |  EMP-1003 is Site Staff. Eight records remain. | [Prototype evidence and scope](#prototype-evidence-and-scope) |
| TC-03 | 3–4 · UC-03  | Try EMP-1001 before correcting to EMP-1009.  |  Daniel retains EMP-1001. Aaron appears once after successful creation. | [Duplicate ID](#duplicate-id) |
| TC-04 | 5 · UC-04  | Cancel the edited role, then repeat and save.  |  Cancel preserves Site Staff. Saving changes DO access to view-only and adds verification and claims. | [Role replacement](#role-replacement) |
| TC-05 | 6 · UC-05  | Cancel suspension first, then confirm and inspect the register.  |  Cancel retains eight active accounts. Confirmation leaves seven active. Aaron and Ethan both show Inactive. | [Final review](#final-review) |
| TC-06 | 7 · UC-06  | Restore Aaron, visit User Access, return and sign out.  |  EMP-1009 remains active as QS on Project A. Sign-out returns to sign-in. | [Final review](#final-review) |
| TC-07 | Chloe · UC-07  | Compare deletion with zero linked records and a retry where one record appears before confirmation.  |  Success leaves eight accounts. A blocked attempt leaves nine and returns Ryan to the protected inactive account. | [Deletion evidence](#deletion-evidence) |
| TC-08 | History · UC-08  | Inspect Aaron’s two reason pairs and Chloe’s deletion history in their separate demos.  |  Reasons agree with the receipts. Only successful deletion creates a deletion event. Viewing history changes no accounts. | [Final review](#final-review) |

### Prototype evidence and scope

[Open the Administrator flow](https://www.figma.com/proto/h4OK3DoSxOAJfukowXnRjL/Tiong-Seng-Contractors?node-id=219-11149&starting-point-node-id=219%3A11149)

The frame IDs identify checkpoints in the final export. Intermediate choices and receipts appear between them.

| Scenario | Main frames | Recovery or alternate frames |
|---|---|---|
| UC-01 | 219:11149 → 219:11167 → 219:6627 → 219:7047 | 219:11187 required, 219:11207 invalid |
| UC-02 | 219:6747 → 219:9289 | 219:6804 role, 219:6879 project, 219:6990 inactive |
| UC-03 | 219:9005 → 219:9046 → 219:7079 → 219:9765 | 219:9091 required, 219:9137 duplicate, 219:9179 email |
| UC-04 | 219:9801 → 219:9842 → 219:7567 → 219:10179 | Cancel to 219:7079 before saving |
| UC-05 | Temporary leave → 658:20038 → 675:2555 | Cancel to 219:7567 |
| UC-06 | 675:3269 → 675:3304 → 675:3375 → 675:2691 | Cancel to 675:2555 |
| UC-07 | 657:16105 → 657:16351 → 657:16474 → 657:15859 | 657:16597 unchecked, 657:16720 blocked |
| UC-08 | 657:15859 → 657:18438 | 675:3123 or 675:4049 Aaron history |

#### Design evaluation

The earlier Project Manager permission overview allowed role lookup but could not show employee account changes. The revised Administrator flow makes account creation, permission replacement and suspension visible. The distinction between managing and viewing DOs addresses the concern raised during design about excessive Project Manager responsibilities. The prototype still uses preset inputs, including **Change role to QS**. A general role selector and a second project would allow broader testing.

**AI assistance** — ChatGPT drafted the scenarios, rules and traceability table from the supplied export and Week 9 brief. The frame text and stored links were checked against the export. Sections 8 and 9 document design evaluation and recovered prompts. No peer sign-off or live user testing is claimed.

## 7 Administrator User journey

### The person and the decision

Ryan Koh (EMP-1005) manages staff access. Aaron Tan joins Project A to record deliveries. Later he moves to quantity surveying, temporarily leaves work and returns. Ryan needs to keep one employee history across all four events.

**Ryan’s goal** — “I need to see exactly what Aaron can do before I save a change. When he returns, I need to know whether his old access is still appropriate.”

This is a constructed persona statement. The concerns and emotions below are design hypotheses for testing. The employee names, IDs and screens come from the exported prototype.

**What success looks like** — Aaron can submit a delivery while working as Site Staff. When he becomes a Quantity Surveyor (QS), delivery submission disappears from his permission preview. Verification and progress claims become available. His identity and project stay the same.

### User Journey map

Read down the table in time order. Each stage connects to a use case in section 4.

| Stage | What Ryan does | What Ryan is thinking and feeling | Friction and design response | Evidence of progress |
|---|---|---|---|---|
| 1 · Check access · UC-01 | Signs in and opens User Access. | **Cautious.** Which role can submit deliveries? | Both roles mention Delivery Orders. Showing the permitted actions lets Ryan distinguish submission from viewing. | Ryan selects Site Staff for Aaron’s first assignment. |
| 2 · Check identity · UC-02 | Reviews the register and compares employee IDs. | **Focused.** Could Aaron already have an account? | Similar names make the wrong record easy to select. View shows the ID, role, project and status together. | Ryan has a verified identity before opening Add Employee. |
| 3 · Recover from an error · UC-03 | Encounters a duplicate ID and checks the original request. | **Concerned.** Am I about to overwrite another employee? | EMP-1001 belongs to Daniel Tan. The inline error keeps the form open so Ryan can correct the ID. | The new ID is EMP-1009. No employee has been added yet. |
| 4 · Grant initial access · UC-03 | Reviews Site Staff permissions for Project A and creates the account. | **Reassured.** Can Aaron now record deliveries? | A success banner alone would be easy to miss. The new row and employee details provide a second check. | Aaron appears once as Active. The register rises from eight to nine. |
| 5 · Change responsibilities · UC-04 | Opens Aaron’s record, previews QS access and saves the change. | **Alert.** Will Aaron still be able to submit a delivery he can verify? | A role name alone does not answer this. Ryan checks that Delivery Orders becomes view-only before saving. | The same employee ID shows QS, Project A, verification and claims. |
| 6 · Suspend access · UC-05 | Checks the account in the confirmation and deactivates it. | **Hesitant.** Will the project lose the history of Aaron’s work? | The confirmation explains that history is retained. Cancel lets Ryan back out if the wrong record is shown. | Aaron appears under Inactive alongside Ethan Goh. The total stays at nine. |
| 7 · Restore and close · UC-06 | Checks the current assignment, reactivates Aaron, verifies the record and signs out. | **Confident once verified.** Did I restore the correct duties? | Restoring an outdated role could grant excess access. Ryan checks QS and Project A before confirming. | EMP-1009 is Active again. The sign-in screen returns after sign-out. |

### Chloe’s independent journey

| Stage | Ryan’s concern | Action and evidence |
|---|---|---|
| Identify | Could I remove the wrong Chloe? | Compare Lim, EMP-1010, with Wong, EMP-1006. |
| Suspend | Could the mistaken account still be used? | Deactivate the login and check Inactive. |
| Decide | Could deletion damage earlier work? | Check Never signed in and no linked records. Stop if either changes. |
| Confirm | Can I reverse this later? | Read the warning and acknowledge permanence or cancel. |
| Verify | Can I explain the missing account? | Search returns no login. Activity history retains the actor and decision. |

### Reusable prompt for the Administrator journey

The following prompt is reusable for refinement. It was written after inspecting the export and is not the original creation prompt.

> **Task** — Refine the existing desktop Administrator journey for Tiong Seng Contractors. Preserve the other four workspaces and the shared visual style. Keep Employee Management, User Access and Sign out in the Administrator sidebar.
>
> **Actor and goal** — Ryan Koh must manage Aaron Tan’s Project A account without creating duplicates or retaining obsolete permissions. Start with eight employees, seven active and one inactive.
>
> **Sequence** — Use stages 1–7 and the register states above. Show a duplicate EMP-1001 error, recover with EMP-1009, create Aaron as Site Staff, then replace the role with QS. Preserve the ID and project. Include cancellation, deactivation, filtered retrieval, reactivation and sign-out.
>
> **Return scenarios** — Run the QS journey twice from the initial state. Pair Temporary leave with Return from temporary leave, then Employment ended with Re-employment. Keep both reasons in each history and preserve QS permissions. Keep sign-in blocked until access is approved.
>
> **Independent deletion scenario** — Reset to the original eight accounts. Create Chloe Lim (EMP-1010) in error and deactivate her. Protect Chloe Wong (EMP-1006). Require acknowledgement and recheck eligibility. Show cancellation, successful deletion with retained audit history, and a blocked attempt when a linked record appears. Provide a route back to inactive details.
>
> **Refinement** — Replace the scripted “Change role to QS” shortcut with a role selector. Show permissions gained and lost before saving. Keep account status visible in text. Display the employee ID, role and project on consequential confirmations. Leave data unchanged on validation errors or cancellation.
>
> **Acceptance checks** — Preserve the saved state after visiting User Access and returning. Check every count against the table. Confirm that the QS preview no longer offers submission. Test the missing-credentials, invalid-login, duplicate-ID and invalid-email recovery paths. Report any untested paths.

**AI assistance** — ChatGPT drafted the journey map, role comparison, rehearsal steps, review questions and refinement prompt. The exported frames and navigation targets informed the sequence. The persona’s feelings remain assumptions until evaluated with users.

## 8 AI evaluation and refinement

The first prototype allowed sign-in but left the Administrator unable to complete account tasks. The later design review followed one employee ID through each change. This exposed a permissions error that the final register alone had hidden.

### First build and interaction test

The early sign-in frame established the entry point. During testing, the repair tool reported an invalid User Access destination. Its current screen had been selected as its own destination. The next repair excluded that target.

| Early sign-in design | Original testing evidence |
|---|---|
| ![Early AC-01 sign-in from the archived design](<img width="2160" height="1350" alt="01_figure002" src="https://github.com/user-attachments/assets/bdf46ca5-15eb-432b-abab-d23e1581f99a" />) | ![Figma error during the second repair attempt](<img width="990" height="195" alt="02_figure006" src="https://github.com/user-attachments/assets/bac01bbc-bb58-496d-939a-0d750a474b4d" />) |

### Login errors

The early prototype offered a separate error preview. The revised flow lets employees retry from the sign-in screen. Empty fields get individual messages. Incorrect credentials produce a general error without opening the employee register.

![Invalid credentials and retry on the employee sign-in screen](<img width="1920" height="1170" alt="03_figure015" src="https://github.com/user-attachments/assets/4b094b19-165a-4a3d-b4f6-8fbef802a4f3" />)

### Duplicate ID

When Ryan enters EMP-1001 for Aaron, the system must protect Daniel Tan’s existing record. The duplicate warning at frame 219:9137 lets Ryan correct the ID to EMP-1009. The register at 219:7079 then shows one new employee.

![Duplicate employee ID rejected before creation](<img width="1920" height="1170" alt="04_figure018" src="https://github.com/user-attachments/assets/408fbd00-ee19-460e-ba07-c3d1f27c920f" />)

### Role replacement

A role name alone does not show what changes. The revised preview shows that Aaron loses delivery submission and gains verification and claims duties. Compare Site Staff at 219:9801 with QS at 219:9842. Cancelling must preserve the original role.

| Before reassignment | Proposed permissions |
|---|---|
| ![Site Staff can submit deliveries](<img width="1920" height="1170" alt="05_figure020" src="https://github.com/user-attachments/assets/fd8908ef-e299-4cfb-823e-dd86c5bb83ff" />) | ![QS can review deliveries but cannot submit them](<img width="1920" height="1170" alt="06_figure021" src="https://github.com/user-attachments/assets/2e07e513-698b-4352-96b5-d8c3270b4e7e" />) |

### Deletion evidence

Deactivation preserves earlier contributions. Permanent deletion is reserved for an unused, inactive account. The first implementation added a final eligibility check. A newly linked record correctly stopped deletion, but Ryan had no clear route back to inspect it.

| Version 11 | First revision |
|---|---|
| ![Earlier suspension confirmation](<img width="2560" height="1560" alt="07_figure029" src="https://github.com/user-attachments/assets/691cd5ea-a0b5-4c3c-beab-fee3249d96dc" />) | ![Added reason field with an incorrect Site Staff label](<img width="1792" height="1092" alt="08_figure030" src="https://github.com/user-attachments/assets/5bc5e26f-775e-461a-9892-b283d0fbc059" />) |

Adding a reason improved the audit trail, but the revised dialog showed Site Staff for a QS. That error prompted a second check across the entire return journey.

### Final review

These comparisons use reconstructed views of saved Figma layers from Final and Final2. The examples use fictional employee records.

| Before | After |
|---|---|
| ![Reactivation incorrectly offers Site Staff permissions](<img width="1792" height="1092" alt="09_figure034" src="https://github.com/user-attachments/assets/4be6bd3a-ea4d-4e03-a447-4a91833ab4d3" />) | ![Repaired review shows QS permissions](<img width="2048" height="1248" alt="10_figure051" src="https://github.com/user-attachments/assets/b1513b91-d792-4193-9c30-b3d3dbea0da8" />) |
| Ryan could confirm submission rights for a QS. | Delivery Orders are view-only. The same QS role appears in the review, receipt and reopened account. |
| ![Failed eligibility check without a clear return route](<img width="1792" height="1092" alt="11_figure047" src="https://github.com/user-attachments/assets/9885de32-d366-44c2-aeee-f207cc451097" />) | ![Return to inactive employee after failed deletion](<img width="2048" height="1248" alt="12_figure053" src="https://github.com/user-attachments/assets/4dd370cb-ca2d-415e-b4a5-aa211df87889" />) |
| The blocked deletion left Ryan unable to inspect Chloe’s account. | Ryan can return to the inactive account. One linked record prevents deletion and the history contains no deletion event. |

**Why the history changed.** A reference to a receipt made it hard to explain a return later. The two revised QS examples display both reasons in the activity history. The exact pairs appear in section 10.

## 9 Prompt and testing record

**2 December · Original access request**

> Reference from all the chats in Projects: WDP (Review Project 3B Requirements) and (Design Project 3B Wireframes). My part is Member 5 (Authentication, Authorization and system wide security) Can you explain why is the difficulty 4/5, What would be all the new things I would need to add to the wireframe (CREATE the new pages I have to add to the current wireframe AND show me how to open it in Figma). Then explain what I need to know about the new parts because I need to know how to answer questions on my part.

**12 December · Follow-up on sign-in consistency**

> can u make both of the login part the same? why only admin so special

The separate Administrator design suggested a different sign-in process. The revised design uses employee credentials across roles. The saved assignment determines the destination. The full role selector remains a proposed improvement for the Administrator’s employee editor.

### Testing decisions

| Stage | Request or observation | Decision and verification |
|---|---|---|
| 2 December · First walkthrough | “I don't think it works, there is only sign in and preview sign-in error, try again and followed by success and sign out.” | Check the actions after sign-in. A repair error later identified a User Access link pointing to its own screen. Exclude that destination and check the remaining routes. |
| Integration | Keep the four business workspaces intact while adding Administrator access. | Use a shared sign-in layout and a separate Administrator workspace. The demo selector simulates identities. Employees cannot grant themselves a role. |
| Account lifecycle | Preserve past contributions while allowing removal of an unused account. | Reject automatic deletion after a fixed period. Check actual prior use and linked records before deleting. |
| Final repair | Preserve QS permissions and both reasons. Provide a way back when deletion fails. | Reopen the employee after each change and compare the review, receipt and history. Check cancellation as well as success. |

The reusable prompt in section 7 is a retrospective specification. The first table row quotes the original testing observation. The other rows summarise design requests and decisions.

## 10 Self-check and peer review

The export review compared saved screens and navigation targets. All 308 Administrator frames were reachable in the saved graph. All 41 previously flagged states showed QS on Project A after repair.

| Check | Saved evidence |
|---|---|
| Temporary leave | History 675:3123 pairs Temporary leave with Return from temporary leave. |
| Employment ended | History 675:4049 pairs Employment ended with Re-employment. |
| Cancel or skip review | Cancel returns to the inactive register. An unchecked review displays a warning at 675:3339 or 675:4265. |
| Blocked deletion | 675:4514 retains Chloe’s inactive account. 675:4543 shows no deletion event. |
| Successful deletion | EMP-1010 is absent from search at 657:16843. Activity history at 657:18438 retains the event. Eight accounts remain. |

The prototype uses preset states. Live authentication, saved permissions and database behaviour still require implementation testing. Direct PM access to Purchase Orders awaits team confirmation.

### Peer feedback

**Peer annotation** — In *PeerReview_PehYee(1).md*, Ng Peh Yee highlighted the benefit of sign-in without a role selector and suggested testing direct access to another Site Staff member’s private draft. Her document identifies AI drafting assistance. This is a written suggestion, not a completed test.

**Proposed response** — Add a two-user test. Staff A saves a private draft. Staff B on the same project opens its direct link. Expect no private content or edit access. Once A submits it, check visibility under the agreed project rules. Repeat outside the project. This is an implementation test, pending team confirmation. It complements role checks because two users can share a role but own different drafts.

[Feedback for Members 1–4](PeerReview_BennettTay.md)

**AI disclosure** — ChatGPT assisted with drafting, comparing team documents, reconstructing Figma views, checking exported routes and summarising the refinement evidence. Peer approval remains unconfirmed.

## 11 Supporting evidence and references

**Sources** — 26S2 Project Guidebook DIT_CIP, sections 2.3, 2.4 and 2.8 and the Week 9 rubric. Figma exports *Tiong Seng Contractors version 11.fig(2).zip*, *Tiong_Seng_Contractors_Final.zip* and *Tiong_Seng_Contractors_Final2.zip*. Repair instructions and plugin readback, checkpoint 2433189799952732801.
