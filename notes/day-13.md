Day 13 -- Salesforce Flow Builder
Project
Sales CRM Project
Objective
Learn how to create, configure, activate, and debug a Record-Triggered
Flow in Salesforce. The practical automation populates the Opportunity
Next Step field when a new Opportunity is created.
Practical status: The user completed the configuration and
reported that the new Opportunity showed the expected Next Step value.
The Debug run also confirmed that the Assignment updated
$Record.NextStep. Debug was run in rollback mode, so the Debug run
itself did not save record changes; the separate real-record test
confirmed the result.

1. What is Salesforce Flow Builder?
Salesforce Flow Builder is a declarative automation tool. It allows an
admin to automate business processes without writing code.
Common Flow Types
  Flow Type                           Purpose
  Record-Triggered Flow               Runs when a record is created,
updated, or deleted, depending on
configuration.

  Screen Flow                         Guides a user through a process
with screens and inputs.

  Schedule-Triggered Flow             Runs on a schedule for records
matching its criteria.

  Autolaunched Flow                   Runs without a screen, often when
invoked by another automation or
process.
Platform Event-Triggered Flow       Runs when a platform event message
is received.
2. Practical Scenario
Business requirement: When a Sales Rep creates a new Opportunity,
automatically populate its Next Step field with:

Schedule customer follow-up

This provides a default follow-up instruction and reduces manual data
entry.
3. Create the Record-Triggered Flow
1. Log in using the Salesforce Admin account.
2. Open Setup.
3. Search for Flows in Quick Find.
4. Open Flows and click New Flow.
5. Select Record-Triggered Flow.
6. Click Create.
Configure Start
  Setting                  Value
  Object                   Opportunity
Trigger the Flow When    A record is created
Condition Requirements   None -- No Condition Requirements
Optimize the Flow For    Fast Field Updates

Click Done.
4. Add an Assignment Element
1. Click the + below the Start element.
2. Select Assignment.
3. Configure the Assignment:
  Setting    Value
  Label      Set Next Step
API Name   Set_Next_Step
Variable   $Record.NextStep (Opportunity: Next Step)
Operator   Equals
Value      Schedule customer follow-up
4. Click Done.
The Assignment sets the Next Step field on the record currently being
processed.
5. Save and Activate
Save the Flow using:
  Setting                             Value
  Flow Label                          Auto Populate Opportunity Next Step

  Flow API Name                       Auto_Populate_Opportunity_Next_Step
Description                         Automatically populates Next Step on
a new Opportunity.
Click Save, then Activate.

Important: If you edit an active Flow, save the changes as a new
version and activate that new version. Confirm that the version you
intend to test is Active.
6. Test the Flow with a Real Opportunity
1. Open the Sales app.
2. Go to Opportunities.
3. Click New.
4. Enter sample details (use a valid close date in your org):
  Field              Example
  Opportunity Name   Test Flow Opportunity
Close Date         31 January 2027
Stage              Prospecting
Amount             50000
5. Save the Opportunity.
6. Open the saved Opportunity and select Details.
7. Check the Next Step field.
Expected Result
Schedule customer follow-up

Observed practical result: The user confirmed that the Next Step
field was populated with the expected value on the newly created
Opportunity.
7. Debug the Flow
1. Open the Flow in Flow Builder.
2. Click Debug.
3. For a record-triggered Flow, select or provide a triggering
   Opportunity record when prompted.
4. Run Debug and inspect the output.
Debug Output Observed
  Debug Message                                        Meaning
  The Opportunity record was created                   Debug simulated a create event.

  The triggering record met the start conditions       Start conditions passed.

  Assignment: Set Next Step                            Assignment element executed.

  1 variable was updated                               The Assignment changed one
variable.
$Record.NextStep = "Schedule customer follow-up"   The expected field value was
assigned.
Important: Rollback Mode
The Debug output stated that the Flow ran in rollback mode and that
changes were rolled back.

This means the Debug run verified the Flow's logic, but did not persist
its changes to the database. To verify the saved result, create a
separate new Opportunity outside Debug and inspect its Next Step field.
Debug Without a Triggering Record
If Debug says:

No triggering record was specified, so the flow didn't run.

Select or provide a triggering record in the Debug settings, then run
Debug again.
8. Flow Elements -- Quick Reference
  Element          Purpose
  Start            Defines when the Flow begins.
Assignment       Sets or changes variable values.
Decision         Creates branches based on conditions.
Get Records      Retrieves Salesforce records.
Create Records   Creates records.
Update Records   Updates records.
Delete Records   Deletes records.
Loop             Repeats actions over a collection.
9. Interview Questions and Answers
Q1. What is Salesforce Flow Builder?
Answer: Salesforce Flow Builder is a declarative automation tool
used to automate business processes without writing code.
Q2. What is a Record-Triggered Flow?
Answer: A Record-Triggered Flow runs when a Salesforce record is
created, updated, or deleted, according to its trigger configuration and
entry conditions.
Q3. What is an Assignment element?
Answer: An Assignment element sets or changes the value of one or
more variables in a Flow.
Q4. What does $Record represent?
Answer: $Record represents the record that triggered the
record-triggered Flow. Its fields can be referenced in the Flow.
Q5. What is the difference between Fast Field Updates and Actions and Related Records?
Answer: Fast Field Updates is used for before-save record updates to
fields on the triggering record. Actions and Related Records is used for
after-save actions, including creating or updating related records and
performing other actions.
Q6. Why can Debug show rollback?
Answer: Debug can run in rollback mode to test the Flow without
permanently saving changes made during that Debug run.
Q7. What did you automate in your Sales CRM Project?
Answer: I created a Record-Triggered Flow on the Opportunity object.
When a new Opportunity is created, the Flow assigns
Schedule customer follow-up to the Next Step field using an Assignment
element.
10. Completion Checklist
- [x] Opened Flow Builder in the Admin account.
- [x] Created a Record-Triggered Flow.
- [x] Selected the Opportunity object.
- [x] Configured the Flow to run when a record is created.
- [x] Selected Fast Field Updates.
- [x] Added the Assignment element.
- [x] Set $Record.NextStep to Schedule customer follow-up.
- [x] Saved and activated the Flow.
- [x] Ran Debug with a triggering record.
- [x] Confirmed the Assignment output in Debug.
- [x] Tested with a new Opportunity and confirmed the Next Step value.
11. Key Learning
A Record-Triggered Flow can automatically update a field on the record
that triggered it. In this practical, the Opportunity's Next Step field
was populated automatically when a new Opportunity was created.
Next
