Day 18: Service Cloud Basics, Cases, Queues, Rules (Notes + Business Scenarios)

Roadmap topic (Day 18): Understand Service Cloud: cases, queues, assignment and escalation rules, and the case status flow.

Part 1: Notes
The business problem (Sunrise Industrial Supplies)

Meera Kapoor from Kapoor Engineering Works calls: some Industrial Bolts she received are defective. Sales sold the goods, but now Support must fix the problem. The company needs to record the complaint, route it to the right team, and make sure urgent ones are not ignored.

Sales Cloud vs Service Cloud
	Sales Cloud	Service Cloud
Goal	Win new business	Solve customer problems
Main records	Lead, Opportunity	Case
Team	Sales reps	Support agents
Key pieces
Piece	What it is	Example
Case	One customer issue or request	Defective Industrial Bolts
Queue	A shared list of cases a team picks from	Technical Support
Assignment rule	Sends new cases to a user or queue by criteria	Priority High goes to Technical Support
Escalation rule	Acts if a case stays open too long	High priority case open 30 minutes, reassign and notify
Case Status	Where the case is in its life	New, Working, Escalated, Closed
Case fields I used

Subject, Contact, Account, Origin (Phone), Priority, Status, Description. Origin tells where the case came from (Phone, Email, Web).

Case status flow

New, Working, Escalated, Closed. Closed is a "closed" status, so in Lightning it is often set with the Close Case action rather than the normal edit dropdown.

Queue

A queue is a group owner. Cases sit in the queue until an agent takes them. A queue needs its Supported Objects set (Case). Owner of a case can be a user or a queue.

Assignment rule

Entries are checked in order. The first match wins. Each entry has criteria and an assignee (user or queue). The rule must be active and be applied when the case is created (through the "Assign using active assignment rules" option or the default setting).

Escalation rule

Entry with criteria, time basis (for example case creation), age over (minutes or hours), business hours setting, and an action (reassign to a user or queue and send a notification). It runs in the background, so the result appears after the time passes.

Part 2: What I did on Day 18
Created a Case: Defective Industrial Bolts. Contact Meera Kapoor, Account Kapoor Engineering Works, Origin Phone, Priority High, Status New, with a description.
Created a second Case: Urgent Bolt Replacement.
Created a Queue: Technical Support (API name Technical_Support), supported object Case. Changed a Case Owner to the queue and checked it.
Configured a Case Assignment Rule entry: Priority equals High, assign to the Technical Support queue.
Configured a basic Escalation Rule entry: Priority equals High, ignore business hours, time basis case creation, age over 30 minutes, assign to Technical Support queue, notification template "Support: Escalated Case Notification".
Updated Case Status: New to Working, then Working to Escalated.
What was NOT verified (honest status)
The assignment rule was saved, but the case was assigned to the queue manually. Automatic routing is not confirmed end to end.
The escalation rule was saved, but timed escalation (after 30 minutes) was not tested.
Closed status: it exists in the Status picklist setup but was not offered in the Case edit dropdown. Left for later.
Follow-ups (optional)
Follow-up	How
Close a case	Add the Close Case action to the Case page layout (Object Manager, Case, Page Layouts, Case Layout, Mobile and Lightning Actions). Then use Close Case from the record
Test assignment rule	Create a new High priority case with "Assign using active assignment rules" ticked. Check the owner is the queue
Test escalation rule	Leave a High priority case open past 30 minutes and check the owner and email
Part 3: Business scenario questions with answers

Answer pattern: Problem, Solution, Business benefit.

1. A customer calls about defective goods. What do you do in Salesforce? Create a Case with the contact, account, subject, priority and origin. Benefit: the issue is recorded and tracked until it is solved.

2. Urgent cases are lost among normal ones. Fix? Use Priority, a queue for the support team, and an assignment rule that sends High priority cases to the queue. Benefit: urgent issues reach the right team fast.

3. What is a queue? A shared owner for records. Team members see the cases and pick them up. Benefit: no case depends on one person being present.

4. Queue vs user as owner? A user owns work they are handling. A queue holds unassigned work for a team until someone accepts it.

5. What does an assignment rule do? Routes new cases to a user or queue based on criteria, for example Priority equals High goes to Technical Support.

6. My assignment rule did not assign the case. What do you check? The rule is active, the entry criteria match, the entry order, and that the case was created with assignment rules applied.

7. What does an escalation rule do? If a case stays open past a set time, it reassigns it and can send a notification. Benefit: no customer is left waiting too long.

8. Why does escalation not happen immediately? It is time-based and checks in the background, so it acts after the "age over" time passes.

9. What is Case Origin? Where the case came from: Phone, Email or Web. It helps the manager see which channel brings problems.

10. How do you close a case? Use the Close Case action, which is added to the page layout. Closed is a closing status, so it may not be in the normal edit dropdown.

11. Sales and Service both use Salesforce. How does a case connect to the deal? Through the Account and Contact. Support can see the customer's deals, and sales can see open cases before a renewal call.

12. Tell me what you did on Day 18. "I set up a basic service process. I created cases for a customer's defective goods, a Technical Support queue, an assignment rule for High priority cases, and a basic escalation rule. I moved a case from New to Working to Escalated. I tested the manual queue assignment, and I noted that automatic routing and timed escalation still need an end-to-end test."

Part 4: Quick definitions
Service Cloud: Salesforce for customer support.
Case: a customer issue or request.
Queue: a shared owner for a team.
Assignment rule: sends new cases to the right owner.
Escalation rule: acts when a case is open too long.
Case Origin: the channel the case came from.
Case Status: the case's stage.
Part 5: Self-check
[ ] I can explain Sales Cloud vs Service Cloud
[ ] I can explain queue, assignment rule and escalation rule
[ ] I can say why the Closed status may not show in the dropdown
[ ] I know which parts I tested and which I did not
[ ] I can answer scenarios 1 to 12 aloud in my own words
