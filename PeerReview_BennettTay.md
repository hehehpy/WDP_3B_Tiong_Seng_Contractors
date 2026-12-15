# Project 3B – Peer evaluations by Bennett Tay (Member 5)

## Member 1 – Tan Yi Xuan

I like how the purchase order module gives Procurement the option to enter an order manually or import a PDF. The manual option is especially useful when the system can’t read a scanned document. I also like that users can see why they can’t delete an order linked to a delivery. One thing I’d clarify is what happens if Procurement has already sent an order to a supplier but nothing has arrived yet. I’d suggest giving users the option to cancel it and keep a record of the order.

## Member 2 – Ng Peh Yee

I think the handwritten delivery order example shows why it’s important for Site Staff to check what the AI has extracted. Reading 80 m as 8 m is an easy mistake to miss since both quantities look reasonable. I like that staff can compare the details with the signed copy and correct them before submitting. The revised date filter also shows the 18 November delivery even when its PO is missing. I’d suggest trying the same search with two deliveries from that supplier on the same day to see whether Site Staff can quickly tell which one still needs attention.

## Member 3 – Lim Li Long

I like that the Project Manager has to give a reason when approving or rejecting a critical request. The overdelivery example makes it clear why approval alone shouldn’t count as verification. If there’s only 20 m left on the order and another 30 m arrives, someone still needs to account for the extra 10 m. I’d suggest checking that the Quantity Surveyor can see the manager’s reason and the next action when they reopen the case.

## Member 4 – Addrick Tan

I find it easy to see why 20 m of the supplier’s claim is unsupported when the screen shows 100 m claimed and 80 m verified. Showing the held 30 m separately also helps explain why it doesn’t count. Since I’m handling user access, I’d test the same claim with both roles. The Project Manager should be able to view and export it, while only the Quantity Surveyor should be able to finalise it. Approving a delivery exception shouldn’t give the manager permission to finalise a claim.

## Feedback on my module

Ng Peh Yee suggested checking whether another Site Staff member can open a private draft through a direct link. I’d keep that test because two people can have the same role and still be responsible for different drafts. The proposed two-user test and its status are in [the use case, section 10](UseCase_BennettTay.md#10-self-check-and-peer-review).

*ChatGPT assisted with drafting and revising these comments using team documents and the saved prototype. Suggested tests are not reports of completed live testing.*
