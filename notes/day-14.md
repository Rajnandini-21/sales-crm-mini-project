Day 14: Record-Triggered Flow (Notes + Business Scenarios)

Roadmap topic (Day 14): Build a record-triggered flow that updates a field or creates a related task. Test entry conditions and avoid recursion.

Part 1: Notes
The business problem (Sunrise Industrial Supplies)

When a rep creates a new deal, nothing reminds them to contact the customer, so deals sit untouched. The manager wants a follow-up created automatically the moment a deal is in Prospecting, assigned to the deal's owner.

What a record-triggered flow is

A flow that starts by itself when a record is created, updated or deleted, and meets the entry conditions. Nobody clicks anything.

Flow design I used
Setting	Value
Object	Opportunity
Trigger	A record is created or updated
Condition requirements	All conditions are met (AND): Stage equals Prospecting
When to run for updated records	Only when a record is updated to meet the condition requirements
Optimize the flow for	Actions and Related Records (an after-save flow)
Action: Create Records (Task)
Task field	Value
Subject	Follow up with customer
Assigned To (OwnerId)	{!$Record.OwnerId} (the deal owner)
Related To (WhatId)	{!$Record.Id} (the deal)
Status	Not Started
Priority	Normal
Before-save vs after-save
	Before-save (Fast Field Updates)	After-save (Actions and Related Records)
Use it to	Update fields on the same record	Create or update other records, send emails, call actions
Speed	Very fast, no extra save	Slower, runs after the record is saved
Example	Fill the Next Step field on the deal	Create a Task for the deal

My flow creates a different record (a Task), so it has to be after-save.

Entry conditions and recursion
Entry conditions decide when the flow runs. Mine: Stage equals Prospecting.
Only when a record is updated to meet the condition requirements: the flow fires when the record starts to match, not on every later edit. This avoids duplicate tasks.
Recursion: a flow that updates the same record can trigger itself again. Avoid it with tight entry conditions, by using before-save for same-record updates, and by checking the flow does not change the field it tests.
In an after-save flow the triggering record ($Record) is read-only. To change it you need an Update Records element, which can retrigger the flow. In a before-save flow you can set fields with an Assignment element and no extra save is needed.
Testing
Create a deal with Stage Prospecting: one Task appears.
Create a deal with another stage: no Task.
Edit a Prospecting deal (change Amount): no second Task.
Change a deal from another stage to Prospecting: one Task.
Create several deals at once (bulk): one Task per deal.
Check the Task's owner and Related To match the deal.
Also useful
Flow versions: edit creates a new version, and only one is active.
Debug: run the flow in Flow Builder with a test record.
Fault paths: handle errors from Create Records.
Part 2: What I built on Day 14
Flow: record-triggered on Opportunity, Stage equals Prospecting
Create Records: Task "Follow up with customer", assigned to the deal owner, related to the deal
Entry setting: only when a record is updated to meet the condition requirements
Optimized for actions and related records
My test results (fill in from your org)
Test	Expected	What I saw
New deal, Stage Prospecting	1 Task created	Task "Follow up with customer" created
New deal, Stage Qualification	No Task	Not confirmed. The separate Next Step flow did fill Next Step on this deal, which is a different flow
Edit Amount on a Prospecting deal	No new Task	Only one Task, no second one
Change Stage to Prospecting	1 Task	Not tested yet
Task owner and Related To	Deal owner, the deal	
Note: I have two flows on Opportunity
Auto Populate Opportunity Next Step: before-save, runs when a record is created, with no entry condition. It sets Next Step = "Schedule customer follow-up" on every new deal.
The Task flow (this day): after-save, Stage = Prospecting, creates a Task. They do different jobs. Two small flows with one purpose each are easier to maintain than one big flow.
Possible extension

Create my own Follow-Up record (Follow_Up__c) instead of a standard Task, with Follow-Up Date set to today plus 3 days, so the automation uses my custom object.

Part 3: Business scenario questions with answers

Answer pattern: Problem, Solution, Business benefit.

1. New deals are never followed up. How do you fix it with no code? A record-triggered flow on Opportunity. When a deal is in Prospecting, it creates a follow-up Task for the owner. Benefit: no deal is forgotten.

2. Why did you choose an after-save flow? The flow creates a different record (a Task). After-save flows can create or update related records. Before-save is only for changing the same record.

3. What does "only when a record is updated to meet the condition requirements" do? The flow runs when the record starts to match the condition, not on every edit. Without it, every save of a Prospecting deal would create another Task.

4. How do you avoid recursion? Keep the entry conditions specific, avoid updating the same record in an after-save flow unless needed, use before-save for same-record updates, and make sure the flow does not change the field it tests.

5. How did you test it? Created deals in different stages, edited a deal without changing the stage, changed the stage into Prospecting, and ran a bulk set. Checked one Task per matching deal, with the right owner.

6. A manager wants the follow-up due in 3 days. How? Create a formula resource of today's date plus 3 and set it as the Task's Due Date (or the Follow-Up Date on my custom object).

7. Flow or Apex for this? Flow. It is a simple create-record rule, faster to build and easy for an admin to maintain. Apex is for complex logic or very large volumes.

8. The flow creates two Tasks for one deal. Why? Likely the entry condition runs on every update, or two flows exist for the same object. Fix the entry setting and keep one flow per purpose.

9. What is a fault path? A branch that handles an error from an element, for example showing a message or notifying an admin, instead of failing silently.

10. Tell me what you did on Day 14. "I automated follow-ups for new deals. When a deal is in Prospecting, a flow creates a follow-up Task for the deal owner, linked to the deal. I set the entry condition so it runs once, not on every edit, and tested several cases including bulk records."

Part 4: Quick definitions
Record-triggered flow: a flow that starts when a record changes.
Entry condition: the rule that decides if the flow runs.
After-save flow: runs after the record is saved, for related records and actions.
Before-save flow: updates the same record quickly before it is saved.
$Record: the record that triggered the flow.
Recursion: a flow triggering itself again.
Fault path: error handling for a flow element.
Part 5: Self-check
[ ] I can say when to use before-save and after-save
[ ] I can explain the "only when a record is updated to meet the condition" setting
[ ] I tested valid and invalid cases and a bulk case
[ ] I can answer scenarios 1 to 10 aloud in my own words
