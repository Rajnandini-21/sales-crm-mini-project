Day 8: Data Management, Import and Duplicate Control (Notes + Business Scenarios)
Part 1: Notes
The business problem

Marketing came back with a spreadsheet of records (accounts and leads). Typing them in one by one wastes time, and some people may already be in the system. I imported records in bulk and set up rules to warn about duplicates.

Ways to load data
Tool	Best for	Limits and notes
Data Import Wizard	Small, simple imports in the browser (Accounts, Contacts, Leads, custom objects)	Up to 50,000 records. Insert and update, no delete
Data Loader	Large volumes, scheduled or technical loads	Desktop tool. Insert, update, upsert, delete, export. Handles millions of records
Manual entry	A handful of records	Slow and error-prone at scale
Import checklist (before loading)
Clean the CSV: no blank key columns, no extra spaces, correct values.
Picklist values must match exactly (for example Lead Source must be one of the allowed values).
Map each column to the right field.
Test with a few rows first.
Check the results afterwards and keep the error file.
Duplicate management
Matching rule: defines when two records are "the same" (for example the Email is an exact match).
Duplicate rule: decides what happens when a match is found: Block the save, or Allow it with an alert, and optionally Report it.
Both must be saved and activated.
Duplicate rules stop duplicates at entry. Existing duplicates must be cleaned up by merging or deleting.
Key points
Upsert = update if it exists, insert if it does not (needs a unique or external ID).
An External ID is a custom field marked as unique, used to match records from outside systems.
Always keep a backup (export) before a large update or delete.
Bad data in means bad reports out.
Part 2: What I built on Day 8
Imported 5 practice Accounts from a CSV with the Data Import Wizard
Mapped the columns: Account Name to Account Name, Phone to Phone, Website to Website
Learned the 5 Data Loader operations: Insert (create new records), Update (change existing records), Upsert (update if it exists, insert if not), Delete (remove records), Export (take records out)
Created a matching rule on Account: Account Name Matching, method Exact, and activated it
Created a duplicate rule on Account: Account Duplicate Check, Action on Create: Allow, Alert and Report ticked, using the matching rule, and activated it
Tested it: entered an existing Account name again, Salesforce showed the "Similar Records Exist" warning, View Duplicates showed the original, and I cancelled instead of saving the duplicate
Part 3: Business scenario questions with answers

Answer pattern: Problem, Solution, Business benefit.

1. Marketing has 500 leads in Excel. How do you load them? Clean the file, then use the Data Import Wizard to insert them, mapping columns to fields. Test with a few rows first. Benefit: minutes instead of days of typing.

2. There are 2 million records to load. Which tool? Data Loader. The wizard is limited to 50,000 records and is meant for simple imports.

3. The same customer was entered twice by two reps. How do you prevent it? A matching rule (for example Email exact match) plus a duplicate rule that blocks or warns on save. Benefit: one history per customer and correct reports.

4. Duplicates already exist. What now? Find them with a duplicate report or list, merge or delete them, then switch on the duplicate rule so it does not happen again.

5. What is the difference between a matching rule and a duplicate rule? The matching rule decides what counts as a match. The duplicate rule decides what to do when there is a match: block, or allow with an alert.

6. When would you choose "Allow with alert" instead of "Block"? When the match might be legitimate, such as two real people sharing a company email, so the user can decide. Block is for cases where a duplicate is always wrong.

7. What is upsert and when do you use it? Update if the record exists, insert if it does not. It is used for repeated loads from another system, using an External ID to match.

8. An import fails on some rows. What do you check? The error file: usually a picklist value that is not allowed, a required field that is empty, or a wrong date or number format. Fix the CSV and re-load only the failed rows.

9. Before a big update or delete, what do you do? Take a backup by exporting the records. Then test on a few records. Benefit: you can recover if something goes wrong.

10. Why does data quality matter to the business? Reports, forecasts and emails depend on clean data. Duplicates and blanks give wrong numbers and waste the sales team's time.

11. Tell me what you did on Day 8. "Marketing had a spreadsheet of accounts, so I imported them in bulk instead of typing. To stop the same company being entered twice, I set up a matching rule on Account Name and a duplicate rule that warns the user. When I tested it with an existing name, Salesforce showed the duplicate and I cancelled."

Part 4: Quick definitions
Data Import Wizard: browser tool for small imports.
Data Loader: desktop tool for large loads and deletes.
Matching rule: defines what counts as a duplicate.
Duplicate rule: defines what happens when one is found.
Upsert: update or insert in one step.
External ID: a unique field used to match outside data.
