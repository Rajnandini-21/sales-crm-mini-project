Day 10: Formula Fields (Notes + Business Scenarios)
Part 1: Notes
The business problem

Managers kept asking questions that needed a calculation: What is the real value of a deal after the win chance? Which follow-ups are overdue? Is this a big deal or a small one? Staff should not calculate these by hand. A formula field calculates a value automatically from other fields and recalculates whenever they change.

What a formula field is
Read-only. It never appears on the Edit form, only on Details and in lists and reports.
Recalculates by itself. No one needs to update it.
Has a return type: Currency, Number, Percent, Text, Checkbox, Date or Date/Time.
Uses fields of the same record, and fields of parent records.
It stores no data of its own. It is calculated when viewed.
Functions practised
Function	Use	Example
IF(test, then, else)	Choose between two results; can be nested	Deal Size
CASE(value, v1, r1, v2, r2, else)	Match one value against many	Priority Action
TEXT(picklist)	Turn a picklist into text for CASE and others	TEXT(Deal_Priority__c)
ISPICKVAL(field, "Value")	Test a picklist value	Status is Planned
ISBLANK(field)	Is the field empty?	Amount empty
TODAY()	Today's date	Follow-up date minus today
AND / OR	Combine conditions	Overdue check
Date minus date	Number of days between two dates	Days Until Due
Key points
Percent fields are stored as fractions in formulas (10% is 0.1), so Amount * Probability works with no division.
Always handle blanks (ISBLANK) so the formula does not give wrong results.
A formula field must also be on the page layout and visible by field-level security.
Formulas have a size limit, so keep them simple. Very large formulas are hard to maintain.
Formula field vs roll-up summary: a formula uses one record and its parents, while a roll-up summarises child records.
Formula vs validation rule: a formula returns a value, a validation rule returns true or false to block a save.
Part 2: What I built on Day 10
Field	Object	Return type	Formula idea	Business reason
Weighted Amount	Opportunity	Currency	Amount * Probability	Forecast value, not just headline value
Days Until Due	Follow-Up	Number	Follow-Up Date minus TODAY()	Shows how many days are left
Is Overdue	Follow-Up	Checkbox	Date before today AND Status is Planned	Flags missed follow-ups
Deal Size	Opportunity	Text	Nested IF on Amount (No amount, Large, Medium, Small)	Quick label for managers
Priority Action	Opportunity	Text	CASE on Deal Priority (Act this week, Act this month, Monitor, Not set)	Turns a rating into an instruction

Tested each by changing the source fields (stage, date, status, amount, priority) and comparing the result with my own calculation, including blank values.

Problem I met and solved

A new formula field did not appear on the record page. A field must be added to the page layout and be visible through field-level security before users can see it. Checking both fixed it.

Part 3: Business scenario questions with answers

Answer pattern: Problem, Solution, Business benefit.

1. The manager wants to see the realistic value of each deal, not just the amount. How? A formula field Weighted Amount = Amount times Probability. It updates when the stage changes. Benefit: a forecast that reflects the chance of winning.

2. Reps want to see at a glance how many days remain on a follow-up. How? A number formula: Follow-Up Date minus TODAY(). Benefit: reps prioritise without opening each record.

3. How do you flag follow-ups that were missed? A checkbox formula: date before today and Status still Planned. Done follow-ups are not flagged. Benefit: nothing slips and managers can filter on the flag.

4. Deals need a Large, Medium or Small label. How do you build it? A text formula with nested IF on Amount, with a first check for blank. Benefit: quick filtering and cleaner reports.

5. Why use CASE instead of many IFs? CASE is shorter and easier to read when one value is compared with several fixed options, such as a picklist.

6. Why do you need TEXT() with a picklist in a formula? CASE and other text functions need text, and a picklist is not plain text. TEXT() converts the selected value.

7. Your formula field exists, but users cannot see it. What do you check? The page layout, then field-level security, then the Lightning page. A new field does not show everywhere automatically.

8. Can a user edit a formula field? No. It is read-only and calculated from other fields. To change the result, change the source fields.

9. Formula field vs roll-up summary? A formula calculates from the record itself and its parents. A roll-up summary calculates a count, sum, min or max from child records, and needs Master-Detail.

10. Formula field vs validation rule? A formula returns a value to show. A validation rule returns true or false to block a bad save.

11. A formula gives wrong results when a field is empty. What is the fix? Add an ISBLANK check, or use a default value, so empty fields do not produce wrong or confusing results.

12. Tell me what you did on Day 10. "I built five calculated fields so managers and reps do not need to work things out by hand: the real weighted value of each deal, days left on a follow-up, a flag for missed follow-ups, a Large, Medium or Small label on deals, and an action label from the deal priority. They update automatically, so the information is always current."

Part 4: Quick definitions
Formula field: a read-only field calculated from other fields.
Return type: the kind of result the formula gives.
IF / CASE: choose a result by one condition, or by matching a value against many.
TODAY(): today's date.
Nested IF: an IF inside another IF.
Weighted amount: amount multiplied by the win probability.
Part 5: Self-check
[ ] I can write an IF, a nested IF and a CASE from memory
[ ] I can explain why TEXT() is needed with a picklist
[ ] I can explain formula vs roll-up vs validation rule
[ ] I can say why a new field might not be visible
[ ] I can answer scenarios 1 to 12 aloud in my own words
