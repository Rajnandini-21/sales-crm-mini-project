Day 20: Admin Mini-Project Plan (Sales CRM)

Roadmap topic (Day 20): Plan the Admin mini-project: requirements, what is built, demo story, gaps and the plan for Days 21 to 30.

Part 1: Project summary (for the README)

Project: Sales CRM (Sunrise Industrial Supplies)

Problem: The sales team keeps deals and follow-ups in Excel. Deals are forgotten, follow-ups are missed, and the manager cannot see the pipeline.
Users: Sales reps (Rohan, Priya), Sales manager, Finance (Anil), Support agent
Goal: Track leads, deals, follow-ups and customer cases in one place, and show the manager the pipeline on one dashboard.
Part 2: Inventory (what I built)
Area	What I built
App	Sales CRM (Accounts, Contacts, Leads, Opportunities, Follow-Ups)
Custom object	Follow-Up (Master-Detail to Opportunity, Lookup to Contact)
Custom fields	Deal Priority, Customer Tier, Lead Source Detail
Formula and roll-up	Weighted Amount, Deal Size, Priority Action, Days Until Due, Is Overdue, Total Follow-Ups
Validation rules	Closed Won needs Amount, Follow-Up date not in the past, Contact needs Email or Phone, Account Phone required
Data	Accounts, Contacts, Leads, Opportunities, import practice, duplicate rule
Security	Test Rep user, Sales Rep Access permission set, field-level security
Automation	Screen flow (Day 13, to be confirmed), record-triggered flow that creates a Task for Prospecting deals
Reporting	Reports (tabular, summary, matrix practice) and Sales CRM - Pipeline Overview dashboard
Sales process	Lead conversion, stage path, Closed Won (Day 17 practical complete)
Service	Cases, Technical Support queue, assignment rule, escalation rule (not fully tested)
Data quality	Required field, validation and duplicate tests (Day 19)
Part 3: The 10-minute demo story

Tell one story, not a list of features.

Minute	What to show	What to say
1	Sales CRM app and tabs	"One place for the whole sales team"
2-3	Lead Meera Kapoor, convert	"Met at an expo. Conversion created Account, Contact and Deal"
4-5	Opportunity and stage path to Proposal	"The deal moves stage by stage"
6	Create a Follow-Up	"Follow-ups are not forgotten"
7	Closed Won with Amount	"Without an Amount it cannot be saved. That is a validation rule"
8-9	Dashboard, Refresh	"The manager sees the pipeline on one screen"
10	Log in as Test Rep, no Delete on Follow-Up	"Reps can log follow-ups but cannot delete them. That is security"
Part 4: Gaps and polish list
#	Gap	When	Priority	Done
1	Day 13 screen flow Part 2: Create Records, confirmation screen, Save, add to the Opportunity page	Day 21	High	Done
2	Day 14 flow test: a Prospecting deal creates a Task, check the Assignment caution	Day 21	High	Done (Test A and C pass)
3	Account Phone rule: deactivate before demo or always enter a phone	Day 21	High	Done (deactivated)
4	Delete the extra "Test Industries" account (Day 19)	Day 21	Medium	Not needed, only one exists
5	Day 11 notes: fill blanks (Standard User CRUD, OWD, top role)	Day 22	Medium	
6	Day 18: test assignment and escalation rules, add Close Case action	Day 22	Medium	
7	Clean sample data: test records, Bright Textiles opportunity name	Day 23	Medium	
8	Dashboard polish: titles, order, add one dashboard filter	Day 24	Low	
9	GitHub: notes/day-NN.md files and README progress table	Day 25	High	
10	5 screenshots in README: app, dashboard, flow, security, case	Day 26	Medium	
11	Mock interview: 20 questions from the interview prep file	Days 28 to 30	High	
Part 5: Plan for Days 21 to 30
Days	Focus
21-23	Fix gaps, test flows and rules, clean data
24-26	Polish dashboard, GitHub, screenshots
27	Practice the demo aloud, 10 minutes
28-30	Mock interviews, revision, add the project to the resume
Part 6: Interview answers for this project

Tell me about your project. "I built a Sales CRM for a fictional company, Sunrise Industrial Supplies, in a Salesforce Developer org. It tracks leads, deals, follow-ups and customer cases. I used a custom Follow-Up object, validation rules, formula fields, permission sets, flows, reports and a dashboard."

What was the hardest part? "Master-Detail relationships. I saw that Follow-Up needs a parent Opportunity, so old records without one caused errors. I fixed it by recreating them against the right deal and enabling reparenting."

What would you improve? "I would add approval for big discounts, test the escalation rule end to end, and move complex logic to Apex when I learn it in Month 2."

How do you keep data clean? "Required fields, validation rules and duplicate rules. For example, Closed Won needs an Amount, and Contacts need an email or phone."

How is security handled? "Profiles give base access, a permission set adds Follow-Up access without Delete, and I tested it by logging in as a test user."

Part 7: Self-check
[ ] I can say the project summary in one minute
[ ] I can run the demo story in 10 minutes
[ ] I know my three biggest gaps and when I will fix them
[ ] I can answer the five project questions aloud
