Day 21: Fix the Gaps (Notes + Business Scenarios)

Roadmap topic (Days 20 to 30): Admin mini-project. Day 21 is the first fix day: finish the flows, test them, and remove blockers before the demo.

Part 1: Notes
The business problem (Sunrise Industrial Supplies)

The demo is coming. Anything half-built or untested can fail in front of the manager. Today's job is to make sure the high-priority items work.

Gaps closed today
#	Gap	Result
1	Day 13 screen flow was only a Start element	Built the full flow and added it to the Opportunity page
2	Day 14 record-triggered flow was untested	Tested: creates one Task for a Prospecting deal, no second Task on edit
3	Account Phone validation rule could block the demo	Deactivated it (not deleted)
4	Possible extra "Test Industries" account	Checked: only one exists, nothing to delete
Part 2: What I did on Day 21
1. Deactivated the Account Phone rule

Setup, Object Manager, Account, Validation Rules, Phone_Number_Required, Edit, untick Active, Save. Deactivating keeps the rule for reference without blocking accounts.

2. Tested the Day 14 flow
Test	Expected	What I saw
A: new Prospecting deal	1 Task	Task "Follow up with customer" created
C: edit Amount on that deal	No second Task	Still one Task
B and D: other stages, stage change	Skipped as optional	Not tested
3. Found a second flow

Setup, Flows showed two flows on the Opportunity side:

Auto Populate Opportunity Next Step: record-triggered, before-save (Fast Field Updates), runs when a record is created, has an Assignment "Set Next Step" and no entry condition. Every new deal gets Next Step = "Schedule customer follow-up".
Create Follow-Up: the screen flow.

That is why a Qualification deal also had Next Step filled. It is by design, not a bug.

4. Finished the Day 13 screen flow (Create Follow-Up)

Resources recordId and typeChoices. Elements: Screen (Name, Date, Type, Notes), Create Records (Manually set fields, Opportunity = recordId), confirmation Screen. Saved, activated, added as an Opportunity action and put on the page layout. Tested from the Kapoor deal: a Follow-Up "Call Meera again" was created on that deal.

Lessons
Read the Start element of a flow first to know when it runs.
One flow per purpose is easier to maintain.
To change an active flow, Save As New Version and Activate.
Deactivate a blocking validation rule, do not delete it.
Part 3: Business scenario questions with answers

Answer pattern: Problem, Solution, Business benefit.

1. A field is being filled automatically and nobody knows why. How do you find it? Setup, Flows, and check active record-triggered flows on that object. Open the Start element to see when it runs. I found a before-save flow that sets Next Step on every new deal.

2. Before-save vs after-save flow. Which one sets Next Step? Before-save. It changes the same record with no extra save, so it is fast. The Task flow is after-save because it creates a different record.

3. A validation rule blocks the demo. What do you do? Deactivate it temporarily, do the demo, and switch it back on if needed. Do not delete it, so the rule is kept.

4. How do you make sure a flow does not create duplicate Tasks? Use entry conditions and the setting "only when a record is updated to meet the condition requirements". I tested it: editing Amount did not create a second Task.

5. A flow button is missing on the deal page. What do you check? The flow is active, the action exists, and the action is on the page layout.

6. Why do you test flows from the real page and not only in Debug? The real page passes recordId and real user access. Debug may not show layout, permission or button problems.

7. Tell me what you did on Day 21. "I fixed the gaps before my demo. I finished my screen flow, tested the record-triggered flow, found a second flow that sets Next Step and understood why, and deactivated a validation rule that could have blocked the demo."

Part 4: Self-check
[ ] I can find which flow changed a field
[ ] I can explain before-save vs after-save with my own flows
[ ] I can explain why I deactivated instead of deleted the rule
[ ] I can answer scenarios 1 to 7 aloud in my own words
