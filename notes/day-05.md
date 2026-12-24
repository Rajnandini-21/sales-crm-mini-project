Day 5: Relationships, Lookup vs Master-Detail (Notes + Business Scenarios)
Part 1: Notes
The business problem

A follow-up must belong to a deal and a person. Follow-ups were loose records. The manager wanted every follow-up to show on its deal, and to be removed with the deal if the deal is deleted.

Lookup vs Master-Detail
	Lookup	Master-Detail
Link strength	Loose. Child can exist alone	Tight. Child cannot exist without parent
Parent field	Optional	Required
Delete the parent	Child stays	Child is deleted too (cascade)
Roll-up summary on parent	No	Yes (count, sum, min, max)
Owner and sharing	Child has its own owner	Child inherits access from parent
My example	Follow-Up to Contact	Follow-Up to Opportunity
Other points
Parent = master. Child = detail.
A relationship field exists on the child object (Opportunity__c on Follow-Up).
Related lists show children on the parent page. They must be added to the page layout.
Master-Detail cannot be added to an object with existing records until they have a parent. Convert Lookup to Master-Detail after filling the field, or delete test data.
By default a Master-Detail child cannot be moved to another parent unless "Allow reparenting" is turned on.
Roll-up summary fields calculate on the parent from its children.
Part 2: What I built on Day 5
Master-Detail: Follow-Up to Opportunity
Lookup: Follow-Up to Contact
Added the Follow-Ups related list to the Opportunity page layout
Created follow-ups on the Tata Test Ltd - CRM Rollout deal
Tested: parent required, Lookup optional, cascade delete
Roll-up summary on Opportunity: Total Follow-Ups (COUNT)
Part 3: Business scenario questions with answers

Answer pattern: Problem, Solution, Business benefit.

1. Every follow-up must belong to a deal. How do you enforce it? Make the relationship Master-Detail. The parent becomes required, so a follow-up cannot be saved without a deal. No orphan records.

2. A deal is deleted. What should happen to its follow-ups? With Master-Detail they are deleted too, so no meaningless follow-ups remain. With a Lookup they would stay and point to nothing.

3. When would you choose Lookup instead of Master-Detail? When the link is optional or the child should survive the parent. Example: a follow-up with an optional contact. The contact can be removed and the follow-up still matters.

4. The manager wants to see the number of follow-ups on each deal. How? A roll-up summary field (COUNT) on Opportunity. It works because the relationship is Master-Detail. No code is needed.

5. A rep can't see the Follow-Ups on a deal page. Why? The relationship exists, but the related list is not on the page layout. Add it in Page Layouts, then Related Lists.

6. Saving a follow-up fails with "Unable to create/update fields: Opportunity__c". Why? The record has no parent, or the parent field is read-only on the layout. Fill in the Opportunity, or untick Read-Only in the layout. Old records created before the relationship need a parent or must be deleted.

7. You need to add a required relationship to an object that already has data. How? Create it as a Lookup, fill in the parent on every record, then convert to Master-Detail. Or delete test data. Plan for existing records before the change.

8. Why can a Master-Detail child not have its own owner? It inherits ownership and sharing from the parent. The deal's access rules decide who sees its follow-ups. This keeps data access simple.

9. Can an object have more than one Master-Detail relationship? Yes, up to two. That is how a junction object (many-to-many) is built.

10. Tell me what you did on Day 5. "I connected follow-ups to deals. A follow-up cannot exist without a deal, so nothing gets lost or orphaned, and deleting a deal removes its follow-ups. I also linked each follow-up to a contact, and added a count of follow-ups on each deal so the manager sees activity at a glance."

Part 4: Quick definitions
Parent / child: the record that owns, and the record that belongs to it.
Lookup: optional, loose relationship.
Master-Detail: required, tight relationship with cascade delete.
Roll-up summary: parent field calculated from children (Master-Detail only).
Related list: the child records shown on the parent's page.
Cascade delete: deleting the parent deletes its children.
