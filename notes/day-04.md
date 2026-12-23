Day 4: Fields and Data Types (Notes + Business Scenarios)
Part 1: Notes
The business problem

The manager could not tell which deals needed attention first, which customers mattered most, or where a lead really came from. Standard fields did not cover this, so I added custom fields.

Field types
Field type	What it stores	Business example
Text	Short free text	Lead Source Detail ("Mumbai Expo 2026")
Text Area (Long)	Long notes	Follow-Up Notes
Picklist	One choice from a fixed list	Deal Priority (High, Medium, Low)
Number / Currency / Percent	Numbers	Expected Discount %
Date / Date-Time	A date	Follow-Up Date
Checkbox	Yes or no	Completed
Formula	Calculated automatically (Day 10)	Weighted Amount
Lookup	Link to another record (Day 5)	Contact on a Follow-Up
Rules to remember
Custom field API names end in __c.
Use a picklist when answers must be consistent. Free text gives "High", "high" and "HIGH", and reports cannot group them.
Check for a standard field first (for example Account already has Rating).
Field-level security and the page layout decide who sees a field and where.
Changing a field type later can lose data, so choose carefully.
Part 2: What I built on Day 4
Opportunity: Deal Priority (picklist)
Account: Customer Tier (picklist: Gold, Silver, Bronze)
Lead: Lead Source Detail (text)
Follow-Up: Type (picklist), Status (picklist), Notes (long text), Completed (checkbox)
Added the fields to page layouts and tested them on real records
Part 3: Business scenario questions with answers

Answer pattern: Problem, Solution, Business benefit.

1. The manager wants to see which deals to chase first. What do you do? Add a Deal Priority picklist on Opportunity. Reps set High, Medium or Low, and list views and reports can sort by it. No one has to guess.

2. Why a picklist for Deal Priority and not a text field? A picklist forces consistent values, so reports can group by priority. A text field would give spelling variations that break reports.

3. Marketing says "Web" is not enough. How do you capture the exact campaign? Add a Lead Source Detail text field on Lead. Lead Source stays as the channel, and the detail records the campaign or event.

4. The business wants to rank customers by importance. How? A Customer Tier picklist on Account (Gold, Silver, Bronze). Managers can filter and report on top customers.

5. A rep wants to record what was discussed on a call. Where? A long text Notes field on the Follow-Up record, next to the type and status.

6. How do you show whether a follow-up is finished? A Status picklist (Planned, Done, Missed), and optionally a Completed checkbox. Status gives more detail, while a checkbox is a simple yes or no.

7. A rep asks for a field that already exists as standard. What do you do? Show them the standard field and reuse it. Standard fields are supported by Salesforce and need no upkeep.

8. You created a field, but users cannot see it. Why? Usually the field is not on the page layout, or field-level security hides it from their profile. Check both.

9. Why avoid creating too many custom fields? Each field adds clutter to the page, more maintenance and more data to keep correct. Only add fields the business will use in a report, a rule or a decision.

10. Tell me what you did on Day 4. "I added the fields the sales team was missing: deal priority, customer tier, lead source detail, and type, status and notes on follow-ups. They use picklists where consistency matters so reports stay clean."

Part 4: Quick definitions
Field: one detail stored on a record.
Picklist: a field with fixed choices.
Checkbox: yes or no.
Field-level security: controls who can see or edit a field.
Page layout: controls which fields appear on the page.
Part 5: Self-check
[ ] I can name 6 field types and give a business use for each
[ ] I can explain why a picklist is better than text for consistent data
[ ] I can say why a field might not show for a user
[ ] I can answer scenarios 1 to 10 aloud in my own words
