Day 6: Page Layouts, Record Pages, Compact Layouts and Related Lists (Notes + Business Scenarios)
Part 1: Notes
The business problem

Reps opened a deal and could not quickly find what mattered: the key fields, the follow-ups and the contact. Different users need different information on the same page. Today I made the pages match how the team works.

The four tools
Tool	What it controls	Where	Business use
Page layout	Which fields, sections, buttons and related lists appear, and which fields are required or read-only	Object Manager, Page Layouts	Put the right fields on the page and hide clutter
Lightning record page	The look of the page: component positions, tabs, and when a component shows	Edit Page (Lightning App Builder)	Make the page fast to scan
Compact layout	The few key fields in the highlights panel, in lookups and on mobile	Object Manager, Compact Layouts	Show the essentials at the top of every record
Related list	Child records shown on the parent page	Page Layouts, Related Lists	See follow-ups on the deal without searching
Key points
A field can exist and still not show. It must be on the page layout, and field-level security must allow it.
A related list only appears on the parent if it is added to the parent's page layout.
Page layouts can be assigned by profile (and by record type). Lightning pages can be assigned by app, profile or record type.
Page layout settings: Required, Read-Only. Read-Only on a layout stops edits even if the user has permission.
Compact layout: the first four fields appear in the highlights panel.
Always Save, and Activate a Lightning page, then refresh to see the change.
Part 2: What I built on Day 6
Follow-Up page layout with Name, Opportunity, Contact, Follow-Up Date, Type, Status, Notes and Completed
Follow-Ups related list added to the Opportunity page layout
Compact layout for Follow-Up showing Name, Date and Status
Tidied the record page so key information is near the top
Part 3: Business scenario questions with answers

Answer pattern: Problem, Solution, Business benefit.

1. A new field exists but the sales team cannot see it. Why? The field is probably not on the page layout, or field-level security hides it from their profile. I check both, add the field to the layout and make it visible. Benefit: the team sees the data they need.

2. Reps want to see the follow-ups on the deal page. How? Add the Follow-Ups related list to the Opportunity page layout. Benefit: no searching, so reps act faster.

3. The manager says the page is cluttered. What do you do? Remove fields nobody uses from the layout, group fields into sections and move key items to the top. No code needed, and it can be undone.

4. Sales and Service need different views of an Account. How? Create separate page layouts or Lightning pages and assign them by profile or app. Each team sees what it needs.

5. What is a compact layout and why does it matter? It decides which key fields appear in the highlights panel at the top of a record and on mobile. It lets a rep see the essentials at a glance.

6. A field is required on the layout but a user can still save it blank through an import. Why? Page-layout requirements apply only to the user interface. Imports and code are not forced by the layout, so a real requirement needs a validation rule or a required field setting. (Day 9)

7. What is the difference between a page layout and a Lightning record page? A page layout decides which fields, buttons and related lists exist on the page. A Lightning page decides how they are arranged and displayed. Both work together.

8. A rep cannot edit a field they have permission for. What do you check? Whether the field is set to Read-Only on their page layout, then field-level security and permissions.

9. Why is it risky to make a field Required on a page layout? It forces data entry in the UI for every record, which can block quick updates. Make a field required only when the business always needs it.

10. Tell me what you did on Day 6. "I made the pages work for the sales team. Follow-ups now appear on the deal page, the key facts sit at the top of each record, and the layouts show only the fields the team uses. Reps find information in seconds."

Part 4: Quick definitions
Page layout: which fields, buttons and related lists appear.
Lightning record page: the arrangement of components on the page.
Compact layout: key fields in the highlights panel.
Related list: child records shown on the parent page.
Read-Only / Required (layout): edit restrictions in the user interface.
