Day 9: Validation Rules (Notes + Business Scenarios)
Part 1: Notes
The business problem

Bad data was getting in because nothing stopped it. Deals closed with no amount, follow-ups were dated in the past, and contacts had no way to be reached. A validation rule checks a condition when someone saves a record and blocks the save with a clear message when the data is wrong.

How a validation rule works
The formula describes the bad case.
If the formula is TRUE, Salesforce shows the error and the record does not save.
If the formula is FALSE, the record saves.
Every rule has: Rule Name, Active tick, Error Condition Formula, Error Message and Error Location (a field, or the top of the page).
Useful functions
Function	Use
ISBLANK(field)	Is the field empty?
AND(a, b) / OR(a, b)	Combine conditions
ISPICKVAL(field, "Value")	Check a picklist (never use = on a picklist)
ISNEW()	True only when the record is being created
ISCHANGED(field)	True when a field is edited
TODAY()	Today's date
NOT(condition)	Reverse a condition
Validation rule vs other ways to enforce data
Method	Applies to	Limit
Required on page layout	User interface only	Imports and code skip it
Required field (field setting)	Everywhere	Always required, no conditions
Validation rule	Everywhere (UI, import, code)	Needs a formula; can be conditional
Key points
A good error message tells the user exactly how to fix the problem.
New rules meet old data: existing records may fail to save until fixed.
Test both an invalid and a valid record every time.
Do not test on real records. Use spare ones.
Rules can be deactivated for a big data load, then switched back on.
Part 2: What I built on Day 9
Rule	Object	Formula idea	Business reason
Closed_Won_Needs_Amount	Opportunity	Stage is Closed Won and Amount is blank or zero	Revenue reports need a real amount
Follow_Up_Date_Not_In_Past	Follow-Up	New record and date is before today	A follow-up for yesterday cannot be done on time
Contact_Needs_Email_Or_Phone	Contact	Email blank and Phone blank	A contact you cannot reach is useless

Tested each with an invalid record (blocked, error shown) and a valid record (saved).

Part 3: Business scenario questions with answers

Answer pattern: Problem, Solution, Business benefit.

1. Reps close deals with no amount, so revenue reports are wrong. What do you do? A validation rule on Opportunity that blocks Closed Won when Amount is blank or zero, with a message telling the rep what to enter. Benefit: reliable revenue numbers.

2. Why a validation rule instead of making the field required on the layout? A layout requirement applies only in the user interface. A validation rule also applies to imports and code, and can be conditional, such as only when the stage is Closed Won.

3. The business wants follow-ups never dated in the past. How? A rule on Follow-Up using ISNEW() and the date less than TODAY(). ISNEW means old records can still be edited later without being blocked.

4. Users say they cannot save any contact after a new rule was added. Why? Old records break the new rule, for example contacts with no email or phone. Fix the data, or write the rule so it applies only to new records (ISNEW), or only when a field changes (ISCHANGED).

5. How do you write a helpful error message? Say what is wrong and how to fix it, for example "Enter an amount greater than zero before closing this deal as Won." Vague messages create support tickets.

6. Where should the error show, at the top or on the field? On the field when it points to one field, so the user knows where to fix it. At the top when it depends on several fields.

7. Your rule is blocking a data import. What do you do? Check which rows break the rule and fix the data. If the rule is a real blocker for a one-off load, deactivate it, load, and reactivate it, with the business owner's approval.

8. Why use ISPICKVAL for a picklist? Picklist fields cannot be compared with the equals sign in formulas. ISPICKVAL checks the selected value.

9. How do you test a validation rule? One invalid record, which must be blocked with the right message, and one valid record, which must save. Also test the edge case, for example Amount equals zero.

10. Validation rule vs Flow, when do you use which? A validation rule only blocks or allows a save. A Flow can do things: update fields, create records, send messages. Use a rule to protect data quality, a Flow to automate work.

11. Tell me what you did on Day 9. "I added three safety checks to the CRM: a deal cannot be closed won without an amount, a follow-up cannot be dated in the past, and every contact needs an email or phone. Each one blocks bad data at the point of entry with a clear message, so the reports and the team's work stay reliable."

Part 4: Quick definitions
Validation rule: a formula that blocks a save when it is true.
Error location: where the message shows (field or top of page).
ISNEW(): true when the record is being created.
ISBLANK(): true when a field is empty.
Edge case: a boundary value, such as exactly zero.
