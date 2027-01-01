Day 12: Permission Set, Test User and Field-Level Security (Notes + Business Scenarios)

Roadmap topic (Day 12): Create a permission set, assign it to a test user, and check field-level security. Test what the user can and cannot do.

Part 1: Notes
The business problem (Sunrise Industrial Supplies)

A new sales rep, Test Rep, joins. Reps should log their customer follow-ups, but they must not be able to delete them. An admin must give exactly that access, no more. This is the "least privilege" idea: give only the access a person needs.

Profile vs permission set
	Profile	Permission set
How many per user	One	Many
What it does	The base access for the user	Adds extra access on top
Can it take access away?	Sets the base	No, it only adds
Example	Standard User (base)	Sales Rep Access (adds Follow-Up access)

Rule: keep the profile small and give extra access through permission sets.

What a permission set can give
Object permissions: Read, Create, Edit, Delete (and View All, Modify All)
Field permissions: Read and Edit per field
Tab visibility: Available or hidden
App access, system permissions, Apex and other access
Field-level security (FLS)

Controls whether a user can see or edit a field, even if they can open the object. For a user to see a field, it needs to be allowed by FLS and be on the page layout.

Test user and Login As

A test user lets the admin check what a rep really sees. The admin uses Login As to see the org through the user's eyes. Login As needs the setting Login Access Policies: Administrators Can Log in as Any User. An admin banner shows while logged in as another user.

Part 2: What I built on Day 12
Test user: Test Rep, profile Standard User.
Permission set: Sales Rep Access, with
Follow-Up object: Read, Create, Edit (no Delete)
Follow-Ups tab: Available
Field permissions on Follow-Up fields
Opportunity field: Deal Priority
Login as Test Rep to test (after enabling Login Access Policies for admins).
Problems I hit and how I fixed them
Problem	Reason	Fix
Test Rep not in the Users list	User was never saved	Created the user again and saved
No Login button on the user	Admin login is off	Setup, Login Access Policies, enable "Administrators Can Log in as Any User"
Not sure if I was logged in as admin or Test Rep	No obvious sign	Look for the banner at the top showing the logged-in user
My test results (as Test Rep)
Test	Expected	What I saw
Follow-Ups tab before the permission set	Missing	Missing
Follow-Ups tab after assigning it	Visible	Visible
Create a Follow-Up	Works	Created
Delete a Follow-Up	Not allowed	Menu showed only Edit and Edit Label, no Delete

Conclusion: the permission set gave exactly what was intended: see the tab, create and edit, but not delete.

Part 3: Business scenario questions with answers

Answer pattern: Problem, Solution, Business benefit.

1. A rep needs to log follow-ups but must not delete them. How? Create a permission set with Read, Create and Edit on Follow-Up and no Delete. Assign it to the rep. Benefit: reps can do their work, and history cannot be removed by mistake.

2. Why a permission set and not a new profile? A user has only one profile. A permission set adds access to one user or a group without cloning profiles. Benefit: easier to maintain.

3. A rep cannot see the Follow-Ups tab. What do you check? Tab visibility and object Read permission in the profile or permission set, and whether the app includes the tab.

4. Can a permission set take access away? No. It only adds access. To remove access, change the profile or remove the permission set from the user.

5. What is field-level security? It controls which fields a user can see or edit. Benefit: sensitive fields, like discount or cost, stay hidden from reps.

6. A field is visible to me but not to the rep. Why? FLS may not allow it for the rep's profile or permission sets, or the field is not on the page layout they use.

7. How do you test what a user sees without knowing their password? Use Login As from the user record. It needs "Administrators Can Log in as Any User" turned on.

8. What is least privilege? Give users only the access needed for their job. Benefit: fewer mistakes and better data safety.

9. How do you know you are logged in as the test user? An admin banner appears at the top of the screen. Log out from the banner to return to your own login.

10. Several reps need the same access. How? Assign the same permission set to all of them. If there are many permission sets, group them in a permission set group.

11. Tell me what you did on Day 12. "I created a test rep and a permission set, Sales Rep Access, that let reps read, create and edit follow-ups but not delete them. I logged in as the test rep and confirmed the tab was missing before the permission set, visible after, creation worked and delete was not offered."

Part 4: Quick definitions
Profile: the base access for a user, one per user.
Permission set: extra access added to a user, many allowed.
Field-level security: who can see or edit each field.
Least privilege: give only the access needed.
Login As: admin views the org as another user.
Tab visibility: whether a tab shows for a user.
Part 5: Self-check
[ ] I can explain profile vs permission set in one minute
[ ] I can explain why the user needed the permission set for the tab
[ ] I can explain how FLS and page layout work together
[ ] I can test as another user with Login As
[ ] I can answer scenarios 1 to 11 aloud in my own words
