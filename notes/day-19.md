Day 19: Data Quality and Troubleshooting (Notes + Business Scenarios)

Roadmap topic (Day 19): Practise data quality and troubleshooting: required fields, validation errors, duplicate records and access issues.

Part 1: Notes
The business problem (Sunrise Industrial Supplies)

Bad data costs money. Accounts without phone numbers cannot be called. The same customer saved twice splits the deal history. A rep who "cannot see a record" wastes an hour. An admin must stop bad data at the door and solve access problems quickly.

The four areas
Area	  					Problem it prevents	  				Salesforce tool

Required fields			Records with missing key data		Required field, page layout, validation rule
Validation errors		Wrong or incomplete data			Validation rule
Duplicate records		Same customer saved twice			Matching rule and duplicate rule
Access issues			User cannot see or change a record	Profile, permission set, role, sharing


Required fields
Some fields are always required by the system (Account Name on Account).
Error: "We hit a snag. Review the following fields: Account Name".
An admin can make a field required on the layout or with a validation rule.
Validation rule
A rule that blocks the save when its formula is true.
Mine: Phone_Number_Required on Account with formula ISBLANK(Phone), message "Please enter Account Phone Number", shown at the Phone field.
Lesson: validation rules also run on imports, flows and lead conversion. A strict rule can block them.
Duplicate records
Salesforce warned: "Similar Records Exist. This record looks like an existing record."
View Duplicates shows the match. Open This Account opens the existing record.
Duplicate management uses a matching rule (how to compare) and a duplicate rule (what to do: allow with alert, or block).
This was already set up on Day 8 (Account Duplicate Check: Allow, Alert, Report).
Access issues: troubleshooting order

When a user says "I cannot see or edit this":

Object access: does the profile or permission set give Read, Create, Edit, Delete on the object?
Record access: org-wide default, role hierarchy, sharing rules, manual sharing.
Field access: field-level security and page layout.
Login and status: is the user active and not frozen?
Reproduce: use Login As the user, if allowed.
What I saw on the Standard User profile (Accounts)
Permission	Seen
Read	On
Create	On
Edit	On
Delete	On
View All Records	Off
Read, Create, Edit and Delete control what the user can do to records they can see.
View All Records is a special permission that overrides sharing. It being Off is normal. It does not mean the user cannot see other accounts. Which accounts a user sees depends on the org-wide default, role and sharing rules.
Object permissions say what the user can do. Sharing says which records.
Part 2: What I did on Day 19
Required field test: opened New Account, left Account Name blank, saved. Error on Account Name.
Validation rule: created Phone_Number_Required on Account, formula ISBLANK(Phone), error at the Phone field. Checked syntax and saved.
Validation test: New Account "Test Industries" with no phone. Error "Please enter Account Phone Number". Added phone 9876543210 and saved.
Duplicate test: created another "Test Industries" with the same phone. Got "Similar Records Exist", opened View Duplicates and saw the existing account.
Access review: checked my user's profile (System Administrator), opened the Standard User profile and read the Account object permissions.
Quiz: Read, Create, Edit, Delete matched to the right tasks (4 of 4).
Clean up and caution
I now have two "Test Industries" accounts if I saved the duplicate. Delete the extra one, or merge.
My validation rule makes Phone required on every Account, including accounts created during lead conversion and imports. If it blocks practice work, deactivate it after the test (Object Manager, Account, Validation Rules, Edit, untick Active).
My results
Test	Expected	What I saw
Account with no name	Error on Account Name	Error shown
Account with no phone	Validation error	"Please enter Account Phone Number"
Account with phone	Saves	Saved
Same name and phone again	Duplicate warning	"Similar Records Exist", View Duplicates
Standard User, Account permissions	Read, Create, Edit, Delete on	As seen above
Part 3: Business scenario questions with answers

Answer pattern: Problem, Solution, Business benefit.

1. Reps save accounts without phone numbers. Fix? Add a validation rule with ISBLANK(Phone) and a clear message at the Phone field. Benefit: every account can be called.

2. What is the difference between a required field and a validation rule? A required field only checks it is filled. A validation rule can check any condition, for example "Phone is required when Type is Customer".

3. The same customer was saved twice. How do you prevent it? Use a matching rule and a duplicate rule. Set the duplicate rule to alert or block. Benefit: one customer, one history.

4. What does "Similar Records Exist" mean? The duplicate rule found a record that matches. The user can view the duplicates and open the existing record instead of creating a new one.

5. Alert vs block in a duplicate rule? Alert lets the user continue after a warning. Block stops the save. Use alert first to avoid blocking valid cases.

6. A rep says, "I cannot see the Follow-Ups tab." What do you check? Tab visibility and object permissions on the profile or permission set, then that the app includes the tab.

7. A rep cannot see another rep's account. Is it a bug? Not necessarily. With a private org-wide default, reps see only their own records. Access comes from role, sharing rules or manual sharing.

8. A rep can see an account but cannot edit it. Why? Either no Edit permission on the object, or the record is shared read-only. Check the profile and permission set, then sharing.

9. What is View All Records? A permission that lets a user see all records of an object and ignores sharing. Use it carefully.

10. Explain Read, Create, Edit, Delete. Read views records, Create adds new ones, Edit changes them, Delete removes them.

11. An import failed on many rows. What do you check? Required fields, validation rules, duplicate rules, and field formats. The error file shows the reason per row.

12. Tell me how you troubleshoot a user issue. "I check the error message first. Then object permissions, record access, field-level security and whether the user is active. If I can, I log in as the user to reproduce it."

13. Tell me what you did on Day 19. "I tested data quality. I saw the required field error, built a validation rule for Account Phone, tested the duplicate warning, and reviewed Standard User object permissions. I also noted that a strict validation rule can block other processes such as lead conversion."

Part 4: Quick definitions
Required field: must be filled before saving.
Validation rule: blocks the save if its formula is true.
Duplicate rule: decides what happens when a match is found.
Matching rule: how Salesforce decides two records are alike.
Object permission: Read, Create, Edit, Delete on an object.
View All Records: sees every record and ignores sharing.
Login As: admin logs in as a user to see what they see.
Part 5: Self-check
[ ] I can explain the difference between required field and validation rule
[ ] I can explain how duplicate management works
[ ] I can list the steps to troubleshoot an access problem
[ ] I know View All Records Off does not mean "cannot see other records"
[ ] I can answer scenarios 1 to 13 aloud in my own words
