Day 7: Weekly Revision, Data Model (Notes + Business Scenarios)
Part 1: Revision notes (Days 1 to 6)
The business story so far

A small sales team lost leads in Excel. I built a Sales CRM so every enquiry, customer, person, deal and follow-up lives in one place, with an owner and a history.

My data model
Lead  --convert-->  Account  <--  Contact
                       ^              ^
                       |              | (Lookup, optional)
                  Opportunity         |
                       ^              |
                       | (Master-Detail, required)
                    Follow-Up --------+
Object	Type	Role
Lead	Standard	Possible customer
Account	Standard	Company
Contact	Standard	Person at the company, belongs to an Account
Opportunity	Standard	Possible deal, belongs to an Account
Follow-Up (Follow_Up__c)	Custom	Planned action, child of an Opportunity
Relationships
Contact to Account: standard Lookup
Opportunity to Account: standard Lookup
Follow-Up to Opportunity: Master-Detail (required, cascade delete, roll-up count)
Follow-Up to Contact: Lookup (optional)
Custom fields I added
Object	Field	Type
Lead	Lead Source Detail	Text
Account	Customer Tier	Picklist
Opportunity	Deal Priority	Picklist
Opportunity	Total Follow-Ups	Roll-up summary (COUNT)
Follow-Up	Follow-Up Date, Type, Status, Notes, Completed	Date, Picklist, Picklist, Long text, Checkbox
Concepts to explain aloud
CRM, SaaS and why a business uses Salesforce
Object, record, field, standard vs custom, API name
The four core objects and how a lead becomes a deal
Apps, tabs, list views, record pages and Setup
Field types and why a picklist beats text
Lookup vs Master-Detail
Layouts, compact layouts and related lists
Part 2: What I did on Day 7
Drew the data model above on paper
Rebuilt it in the org and checked it: followed a lead through conversion to a deal and its follow-ups
Explained each concept aloud as if answering an interviewer
Part 3: Revision scenarios with answers

1. Walk me through your project in two minutes. "I built a Sales CRM for a small sales team. Enquiries come in as leads. When a lead shows interest, we convert it into an account, a contact and an opportunity. Each deal has a stage, an amount and a priority. Every follow-up belongs to a deal, so nothing is forgotten, and managers see a count of follow-ups on each deal. I tuned the pages so reps see the essentials at once."

2. Why is Follow-Up a custom object? The standard objects have no clean place for planned customer actions with their own date, type and status. One deal can have many follow-ups, so a field would not work.

3. Why Master-Detail to Opportunity but Lookup to Contact? A follow-up is meaningless without its deal, so the deal is required and deleting it removes its follow-ups. A contact is optional, because the person may not be known yet.

4. A manager wants the number of follow-ups per deal. How did you build it? A roll-up summary (COUNT) on Opportunity. It works because the relationship is Master-Detail.

5. A user says a field is missing from the page. What do you check? The page layout, then field-level security, then whether the Lightning page is activated and assigned.

6. What would you do differently if the business wanted follow-ups to stay when a deal is deleted? Use a Lookup instead of Master-Detail. The trade-off is no cascade delete and no roll-up summary.

7. How do you decide between standard and custom? Use standard first, then configuration, and code last. Custom only when the business need is not covered.

8. What problems did you hit and how did you solve them? Adding a required relationship to an object that already had records caused a save error. I learned to plan for existing data: delete test data, or fill the parent first. I also learned that a field can exist and still not show until it is on the layout.

