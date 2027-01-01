Day 11: Security Basics (Notes + Business Scenarios)
Part 1: Notes
The business problem

The CRM now has reps, a manager and finance using it. The owner asked: can a rep see every other rep's deals? Can they delete customers? Who can see the discount field? Security answers two separate questions.

Question 1: What can a user do? (object and field access)
Tool	What it does	Business example
Profile	The user's baseline permissions. Every user has exactly one	Sales Rep can create and edit Opportunities but not delete Accounts
Permission set	Extra permissions added on top. A user can have many	Give one rep access to the Follow-Up object
Field-level security (FLS)	Which fields a user can see or edit	Only managers see the discount field

Object permissions are Read, Create, Edit and Delete (CRUD), plus View All and Modify All.

Question 2: Which records can they see? (record access)
Layer	What it does	Business example
Org-wide default (OWD)	The most restrictive baseline for each object: Private, Public Read Only, Public Read/Write	Opportunities are Private, so reps see only their own deals
Role hierarchy	Managers see the records of the people below them	The sales manager sees all reps' deals
Sharing rule	Opens records to a group beyond the hierarchy	Share Gold-tier accounts with the support team
Manual sharing	One user shares one record	A rep asks a colleague to help on one deal

Order to remember: the OWD locks records down. Role hierarchy, sharing rules and manual sharing open them up. You can open access up but never go below the OWD.

Profile vs role (very common interview question)
Profile decides what a user can do: create, edit, delete, see fields.
Role decides whose records a user can see: it builds the hierarchy.
A user has one profile and (usually) one role.
Object access vs record access

A user needs both. Permission to read Opportunities (object access) is useless if sharing hides every record from them (record access), and the other way round.

Best practice
Keep profiles minimal and add permission sets for extra access. It is easier to maintain.
Give users the least access they need ("least privilege").
Set the OWD to the most restrictive level that fits the business, then open up with roles and rules.
Real example: Sunrise Industrial Supplies

A new rep, Rohan, joins. The owner says Rohan must not see Priya's deals, only finance should see the discount field, and the manager should see every deal.

Rohan must not see Priya's deals: Opportunity org-wide default is Private.
Only finance sees Discount: field-level security through a finance permission set.
The manager sees every deal: the Sales Manager role sits above the Sales Rep role in the hierarchy.
A blank role is not an error

A user with no role is simply outside the role hierarchy. Managers will not see their records through the hierarchy, role-based sharing rules will not reach them, and "My team's" report filters show nothing for them. It is fine for admins and integration users, and a problem for reps with private records.

Where profile permissions are in my org

My org shows the older single-page profile layout. Object permissions are in the Standard Object Permissions and Custom Object Permissions tables lower on the page, not under an Object Settings link.

Part 2: What I found in my org (fill in from Setup)
Item	What I found
Standard User on Account (Read, Create, Edit, Delete)	Read on, Create on, Edit on, Delete on. View All Records off
Standard User on Opportunity	Not checked yet
OWD: Account	Public Read/Write
OWD: Contact	Controlled by Parent
OWD: Lead	Public Read/Write/Transfer
OWD: Opportunity	Public Read/Write
OWD: Follow-Up	Not listed. Master-Detail child, so access follows the parent Opportunity
Top role in the hierarchy	CEO
Roles under CEO	CFO, COO, SVP Customer Service and Support, SVP Human Resources, SVP Sales and Marketing (with VPs, directors and sales teams below)
My profile	System Administrator
My role	Blank. The org has Salesforce's sample role hierarchy, but no role is assigned to my user. A role is optional
What this means for my CRM
With Public Read/Write on Account, Lead and Opportunity, any rep can see and edit any of these records. The role hierarchy does not limit visibility here.
In a real company I would set Account and Opportunity to Private and let managers see the team's records through the role hierarchy.
The Follow-Up object does not appear in the OWD list because a Master-Detail child follows its parent.
Part 3: Business scenario questions with answers

Answer pattern: Problem, Solution, Business benefit.

1. A rep should see only their own deals. How? Set the Opportunity org-wide default to Private. Each rep then sees only the records they own. Benefit: reps cannot see or take over each other's deals.

2. The sales manager must see all of the team's deals. How, with Private OWD? Put the manager in a role above the reps in the role hierarchy. Managers see the records of everyone below them. Benefit: oversight with no extra setup per record.

3. Support needs to see Gold-tier accounts owned by sales. How? A sharing rule that shares accounts where Customer Tier is Gold with the support group. Benefit: access for the people who need it, without changing the default for everyone.

4. Only finance should see the discount field. How? Field-level security: hide the field from the Sales profile and allow it through a permission set for finance. Benefit: sensitive data stays protected.

5. One rep needs access to a new object, but no one else. How? Create a permission set with that object's permissions and assign it to that user. Do not change the profile for everyone.

6. What is the difference between a profile and a permission set? A profile is the baseline, one per user. A permission set adds access, and a user can have many. Use permission sets for exceptions.

7. What is the difference between a profile and a role? A profile controls what a user can do (objects and fields). A role controls which records they can see through the hierarchy.

8. A user has permission to read Opportunities but sees none. Why? Object access is not enough. Record access (OWD, role, sharing) may hide the records because they belong to someone else and nothing shares them.

9. A rep needs help on one specific deal from a colleague. How? Manual sharing: the owner shares that one record with the colleague. Benefit: temporary, targeted access.

10. Can sharing rules give less access than the OWD? No. They only open access up. To restrict further, you change the OWD.

11. A user cannot see a field that others can. What do you check? Field-level security for their profile and permission sets, then the page layout.

12. Why use least privilege? Fewer permissions mean fewer mistakes and less risk of data leaks. Give extra access only when the business needs it.

13. Is it a problem if a user has no role? Not an error. The user is just outside the hierarchy. For a rep with private records, their manager would not see the deals, so I would give the rep a role under the manager's role.

14. Tell me what you did on Day 11. "I studied how Salesforce controls access. I looked at which objects each profile can use, the default record visibility for each object, and how the role hierarchy lets managers see their team's deals. I can explain how to keep reps' data private while managers and other teams get the access they need."

Part 4: Quick definitions
Profile: baseline permissions for a user (one per user).
Permission set: extra permissions (many per user).
Role: position in the hierarchy that controls record visibility.
OWD: the most restrictive default access to records.
Sharing rule: automatic extra access for a group of users.
Manual sharing: one-off sharing of one record.
FLS: field-level security.
Least privilege: giving only the access that is needed.
Part 5: Self-check
[ ] I can explain profile vs permission set vs role
[ ] I can explain object access vs record access
[ ] I can list the record-access layers in order (OWD, role hierarchy, sharing rules, manual sharing)
[ ] I filled in the "What I found in my org" table
[ ] I can answer scenarios 1 to 14 aloud in my own words
