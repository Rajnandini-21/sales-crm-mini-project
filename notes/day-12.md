Day 12 -- Salesforce Security & Permission Sets
Project: Sales CRM
Role: Salesforce Administrator
Status: Completed
Objective
Understand how Salesforce controls user access using Profiles,
Permission Sets, Object Permissions, and Field-Level Security (FLS).
Test the Sales CRM application from a Sales Representative's
perspective.
1. Concepts Learned
  Concept                             Description
  Profile                             Defines a user's baseline
permissions and access.

  Permission Set                      Grants additional permissions
without changing the user's
profile.

  Object Permissions                  Control Create, Read, Edit, and
Delete access to an object.

  Field-Level Security (FLS)          Controls whether users can view or
edit specific fields.

  User Management                     Allows administrators to create and
manage users.
Login as User                       Helps an administrator test the
application as another user.
2. Practical Implementation in Sales CRM
Step 1: Created a Test Rep User
Created a separate Salesforce user to test the application as a Sales
Representative.

  Field          Value
  First Name     Test
Last Name      Rep
Alias          trep
User License   Salesforce
Profile        Standard User
Step 2: Enabled Administrator Login Access
Navigation:

Setup → Login Access Policies

Enabled:

Administrators Can Log in as Any User

This allowed the administrator to log in as Test Rep and verify the
user's application access.
Step 3: Tested Access Before Assigning the Permission Set
Logged in as Test Rep and opened:

App Launcher → Sales CRM

Observed result:
- Leads -- Available
- Accounts -- Available
- Contacts -- Available
- Opportunities -- Available
- Follow-Ups -- Not visible
This established the baseline access before assigning the additional
permission set.
Step 4: Assigned the Permission Set
Navigation:

Setup → Permission Sets → Sales Rep Access

Procedure:
1. Click Manage Assignments.
2. Click Add Assignments.
3. Select Test Rep.
4. Click Next.
5. Click Assign.
6. Click Done.
Step 5: Tested Access After Assigning the Permission Set
Logged in again as Test Rep and opened Sales CRM.

Observed result:
- The Follow-Ups tab became visible.
- Opened an Opportunity record.
- Opened the Related tab.
- Located the Follow-Ups related list.
- Created a new Follow-Up successfully.
Step 6: Checked the Delete Action
Opened the newly created Follow-Up and checked its available actions.

Observed result: The available actions included Edit and Edit
Label. The Delete action was not available.

This was consistent with the intended restriction that the Test Rep user
should not have Delete access. The practical test confirmed that the
Delete action was not offered in that interface.
3. Final Practical Results
  Test                                   Result
  Follow-Ups tab before Permission Set   Not visible
Follow-Ups tab after Permission Set    Visible
Create Follow-Up                       Successful
Edit action                            Available
Delete action                          Not available
4. Business Scenario -- Sales CRM Project
The Sales CRM project has different user roles, including:
- Salesforce Administrator
- Sales Manager
- Sales Representative
The administrator configures the application and manages user
permissions. Sales Representatives need access to create and update
Follow-Ups, while Delete access should be restricted.

In this practical, the Sales Rep Access Permission Set was assigned
to Test Rep. The user could then see the Follow-Ups tab and create a
Follow-Up, while the Delete action was not available.
5. Interview Questions and Answers
Q1. What is a Profile in Salesforce?
A Profile defines a user's baseline permissions and access in
Salesforce.
Q2. What is a Permission Set?
A Permission Set grants additional permissions to users without changing
their profile.
Q3. What is the difference between a Profile and a Permission Set?
A Profile provides baseline access, while a Permission Set extends a
user's access.
Q4. Why did you create a Test Rep user?
To test the Sales CRM application from a Sales Representative's
perspective and verify the permissions assigned to that user.
Q5. Why do we use Login as User?
An administrator can use it to check the application from another user's
perspective and verify the user's access.
Q6. What is Field-Level Security?
Field-Level Security controls whether users can view or edit particular
fields.
Q7. Can a user have multiple Permission Sets?
Yes. A user can have multiple Permission Sets assigned.
6. Interview Explanation of This Practical
In my Salesforce Sales CRM project, I created a Test Rep user with a
Standard User profile. I created a Permission Set called Sales Rep
Access and assigned it to Test Rep.

Before assigning the Permission Set, the Follow-Ups tab was not
visible to the user. After assigning it, the Follow-Ups tab became
visible.

I tested the creation of a Follow-Up successfully and checked that the
Delete action was not available.

This practical helped me understand how Profiles and Permission Sets
control user access in Salesforce.

7. Day 12 Completion Checklist
- [x] Created Test Rep user.
- [x] Enabled administrator login access.
- [x] Tested application access before assigning the Permission Set.
- [x] Assigned Sales Rep Access to Test Rep.
- [x] Tested Follow-Ups tab visibility after assignment.
- [x] Created a Follow-Up successfully.
- [x] Checked the available actions and confirmed Delete was not
  offered.
