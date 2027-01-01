Day 13: Flow Builder Basics, Screen Flow (Notes + Business Scenarios)

Roadmap topic (Day 13): Learn Flow Builder basics. Build a screen flow that collects input and creates a record.

Part 1: Notes
The business problem (Sunrise Industrial Supplies)

A rep finishes a call and wants to log a follow-up quickly, without filling a long form or hunting for the right related list. The manager wants every follow-up to be linked to the correct deal. A screen flow gives the rep a short guided form from the deal itself.

What a flow is

Automation built by clicking, not coding. Flow Builder is the tool.

Flow types (basics)
Type	Starts when	Example
Screen flow	A user clicks a button or link	Create Follow-Up form on the deal
Record-triggered flow	A record is created or updated	Create a Task when a deal is Prospecting (Day 14)
Scheduled flow	At a set time	Daily reminder of overdue follow-ups
Autolaunched flow	Called by another flow or Apex	Reusable logic
Flow building blocks
Block	Job	In my flow
Start	Says how the flow begins	Screen Flow
Screen	Shows fields to the user	Follow-Up Name, Date, Type, Notes
Create Records	Saves a new record	Creates a Follow-Up
Resource (variable)	Stores a value	recordId
Resource (choice set)	Gives a list of choices	typeChoices
Display Text	Shows a message	"Follow-Up created successfully."
The recordId variable

When a screen flow runs from a record page, Salesforce fills a variable named exactly recordId with the id of the current record. It must be spelled exactly recordId (capital I), type Text, and Available for input. The flow uses it to fill the Opportunity field on the Follow-Up, which is required (Master-Detail).

Flow versions

Each save of an active flow is a new version. Only one version is active. To change an active flow, use Save As New Version and Activate it.

Part 2: What I built on Day 13 (and finished in Day 21)

Flow: Create Follow-Up (Screen Flow)

Resources

recordId: Variable, Text, Available for input
typeChoices: Picklist Choice Set, Object Follow-Up, Field Type, Data Type Picklist

Elements, in order

Screen "Create Follow-Up": Follow-Up Name (text, required), Follow-Up Date (date, required), Type (picklist using typeChoices), Notes (long text)
Create Records "Create Follow-Up Record": object Follow-Up, set field values Manually
Name = Follow-Up Name
Follow_Up_Date__c = Follow-Up Date
Type = Type
Notes = Notes
Opportunity = {!recordId}
Screen "Follow-Up Created": Display Text "Follow-Up created successfully."

Then: saved, activated, and added as an Opportunity action (Object Manager, Opportunity, Buttons, Links and Actions, New Action, Type Flow) and placed on the Opportunity page layout.

Problems I hit and fixes
Problem	Reason	Fix
Could not type capital I in recordId	Typing issue on keyboard	Copy and paste recordId. It must be exact
Picklist choice set asked for a Data Type	Choice sets for picklist fields need it	Chose Picklist (not Multi-Select Picklist)
Create Records showed "From a Record Variable"	That option needs a record variable	Chose Manually to set each field
Flow was only a Start element	Part 2 was not finished in Day 13	Built the Screen, Create Records, confirmation screen and activated
My test results
Test	Expected	What I saw
Open the Kapoor deal, click Create Follow-Up	Screen shows	Screen showed
Fill Name, Date, Type, Notes, click Next	Confirmation message	Follow-Up created
Check Follow-Ups related list	New record on this deal	"Call Meera again" appeared
Part 3: Business scenario questions with answers

Answer pattern: Problem, Solution, Business benefit.

1. Reps waste time logging follow-ups. How do you speed it up? A screen flow on the deal with four fields. It saves a Follow-Up linked to the deal. Benefit: faster logging and correct links.

2. What is a screen flow? A flow that runs when a user clicks a button, with screens that collect input and then creates or updates records.

3. What is recordId? A variable that Salesforce fills with the id of the record the flow was started from. It must be named exactly recordId and available for input.

4. Why does the flow set the Opportunity field? Opportunity is a Master-Detail field, so it is required. The flow uses recordId so the Follow-Up belongs to the deal the rep is on.

5. What is a choice set? A list of choices for a picklist or radio field. A picklist choice set reads the values from a picklist field, so the screen always matches the field.

6. The flow button does not appear on the deal. Why? The flow is not active, the action was not created, or the action is not on the page layout.

7. How do you change an active flow? Open it, make the change, use Save As New Version and Activate. Only one version is active.

8. Screen flow vs record-triggered flow? A screen flow starts when a user clicks and needs input. A record-triggered flow starts by itself when a record is created or updated.

9. When would you use Apex instead of a flow? For complex logic, very large data volumes or things flows cannot do. Otherwise flow is faster to build and easier to maintain.

10. How do you test a flow? Use Debug in Flow Builder, then test it from the real page as a user and check the records created.

11. Tell me what you did on Day 13. "I built a screen flow that lets a rep log a follow-up from the deal. It has a form screen, a Create Records step and a confirmation. It reads recordId so the follow-up is linked to the right deal, and I added it as a button on the Opportunity page."

Part 4: Quick definitions
Flow Builder: the no-code automation tool.
Screen flow: a flow that users run with screens.
Variable: stores a value in the flow.
Choice set: a list of choices for a screen field.
Create Records: saves a new record.
Version: a saved copy of a flow. One is active.
Action: a button on a record page that can launch a flow.
Part 5: Self-check
[ ] I can explain the parts of my screen flow
[ ] I can explain why recordId must be spelled exactly
[ ] I can say how to change an active flow safely
[ ] I can answer scenarios 1 to 11 aloud in my own words
