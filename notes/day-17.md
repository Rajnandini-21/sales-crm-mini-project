Day 17: Sales Cloud Process, Lead to Closed Won (Notes + Business Scenarios)

Roadmap topic (Day 17): Understand the Sales Cloud process from lead to opportunity to closed deal, and walk through it end to end.

Part 1: Notes
The business problem (Sunrise Industrial Supplies)

Meera Kapoor from Kapoor Engineering Works meets a rep at an expo. The company needs one clear process: capture her as a lead, talk to her, convert her to an account, contact and deal, move the deal through stages, follow up, close it and see it in reports.

The Sales Cloud process
Step	What the rep does	Salesforce feature
1. Capture	Save the new person	Lead
2. Work the lead	Call or email, update status	Lead Status path
3. Convert	Turn the lead into real records	Lead conversion
4. Sell	Move the deal through stages	Opportunity Stage path
5. Follow up	Never forget the customer	Follow-Up records, Tasks
6. Close	Win or lose the deal	Closed Won / Closed Lost
7. Measure	Manager sees the pipeline	Reports and dashboards
Lead status path in my org

Open - Not Contacted, Working - Contacted, Closed - Not Converted, Converted. (There is no "Qualified" value. Statuses are a picklist that an admin can change.)

Lead conversion creates
An Account (the company)
A Contact (the person)
An Opportunity (the deal), optional

The lead record is then marked Converted and is no longer worked as a lead.

Opportunity stage path in my org

Prospecting, Qualification, Needs Analysis, Value Proposition, Id. Decision Makers, Perception Analysis, Proposal/Price Quote, Negotiation/Review, Closed. A rep can click any stage and does not have to complete each one in order.

Stage and probability

Each stage has a probability. Weighted pipeline is Amount multiplied by probability. This is why stages matter for the forecast.

Problem I hit: validation rule on conversion

When I converted the lead, Salesforce showed: "Enter an email or a phone number for this contact." This is my Day 9 validation rule (Contact_Needs_Email_Or_Phone). Conversion creates a Contact, so the rule runs. Fix: add Email or Phone to the lead, save, convert again. Lesson: validation rules also run during lead conversion, imports and flows. Plan data capture so leads have the fields the rules need.

Part 2: What I did on Day 17
Created a lead: Meera Kapoor, Kapoor Engineering Works
Moved the lead status to Working - Contacted
Converted the lead (first attempt failed on the contact validation rule, then I added Email and Phone and converted)
Created Account, Contact and Opportunity: Kapoor Engineering Works - Supply Contract
Moved the Opportunity stage forward (path showed Prospecting and Qualification complete, then Needs Analysis)
Next: Proposal/Price Quote stage, Follow-Up record, Closed Won, check the dashboard
Still to complete and fill in
Step	Done?	What I saw
Stage set to Proposal/Price Quote		
Follow-Up created (Call Meera about proposal)		
Closed Won with Amount		
Dashboard Refresh shows the deal		
Part 3: Business scenario questions with answers

Answer pattern: Problem, Solution, Business benefit.

1. A new person meets a rep at an expo. What do you create? A Lead. A lead is an unqualified person or company. Benefit: the expo contact is stored and can be followed up.

2. When do you convert a lead? When the rep has spoken to the person and there is a real chance of business. Benefit: the sales team works only real deals.

3. What does conversion create? An Account, a Contact and optionally an Opportunity.

4. Conversion shows "Enter an email or a phone number." Why? A validation rule on Contact needs one of them. Conversion creates a Contact, so the rule runs. Add Email or Phone on the lead and convert again.

5. What is the difference between a Lead and a Contact? A lead is someone not yet qualified. A contact is a known person linked to an account.

6. Why do opportunities have stages? They show how far the deal has moved and drive probability and forecast. Benefit: the manager can predict revenue.

7. A deal is stuck in Needs Analysis for weeks. What do you do? Check follow-ups, contact the customer, and create a flow or report to list stale deals. Benefit: deals do not die quietly.

8. How do you make sure follow-ups are not forgotten? Create a Follow-Up or Task on the deal, and use a record-triggered flow to create one automatically.

9. How does the manager see the result? Through reports and a dashboard: deals by stage, prospecting deals and total pipeline.

10. Can a lead be converted into an existing account? Yes. In the convert window choose an existing account instead of creating a new one. This avoids duplicate accounts.

11. Lead is converted by mistake. Can it be undone? Not normally. A converted lead cannot be reopened in standard Salesforce. Fix the created records or contact an admin. Convert only after the rep has qualified the lead.

12. Tell me the Sales Cloud process. "A person comes in as a lead. The rep works the lead, then converts it to an account, a contact and an opportunity. The opportunity moves through stages, with follow-ups, until it is Closed Won or Closed Lost. The manager tracks it in reports and dashboards."

Part 4: Quick definitions
Sales Cloud: the Salesforce product for sales teams.
Lead: an unqualified person or company.
Lead conversion: turning a lead into account, contact and opportunity.
Opportunity: a possible deal with amount, stage and close date.
Stage: where the deal is in the sales process.
Pipeline: all open deals and their value.
Closed Won / Closed Lost: the deal ended, won or lost.
Part 5: Self-check
[ ] I can explain the full process from lead to Closed Won
[ ] I can explain what conversion creates
[ ] I can explain why a validation rule can block conversion
[ ] I can answer scenarios 1 to 12 aloud in my own words
