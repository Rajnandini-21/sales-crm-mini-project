# Day 3: Standard Objects, Lead Conversion and Opportunities (Notes + Business Scenarios)

## Part 1: Notes

### The business problem
Enquiries, customers and deals were mixed together. The manager needed to see who is only an enquiry, who is a real customer, and which deals are in progress.

### The four core objects
| Object | Business meaning | Example in my CRM |
|---|---|---|
| Lead | A possible customer, not yet qualified | Neha Joshi, Bright Textiles |
| Account | A company we deal with | Tata Test Ltd |
| Contact | A person at that company | Rahul Sharma |
| Opportunity | A possible deal with an account | Tata Test Ltd - CRM Rollout |

### How they connect
- A Lead is qualified, then converted.
- Conversion creates an Account, a Contact and, optionally, an Opportunity.
- A Contact belongs to an Account. An Opportunity belongs to an Account.
- One Account can have many Contacts and many Opportunities.

### Why Leads are kept separate
Unqualified enquiries would clutter the customer list. Leads keep them apart until someone shows real interest.

### Lead conversion
- Converted leads leave the Leads list. The data now lives in the new Account, Contact and Opportunity.
- Lead Source and activity history carry across.
- The default org has no separate "Qualified" status. Working - Contacted leads straight to Convert.

### Opportunity essentials
- Key fields: Name, Account, Stage, Amount, Close Date, Probability.
- Stage controls Probability. Weighted amount = Amount x Probability.
- Closed Won = customer bought. Closed Lost = customer said no. Both end the deal.
- A deal with no Amount is invisible in the pipeline total.

## Part 2: What I built on Day 3
- 3 Leads: Neha Joshi, Karan Mehta, Anita Desai
- Converted Neha's lead into the Account Bright Textiles, the Contact Neha Joshi and the Opportunity Bright Textiles - Proposal
- 3 Opportunities with Amount, Stage and Close Date: Bright Textiles - Proposal, Tata Test Ltd - CRM Rollout, Infy Demo Corp - Support Contract
- Moved deals to Qualification and watched Probability change
- Fixed an unfinished opportunity name left by conversion

## Part 3: Business scenario questions with answers

Answer pattern: **Problem, Solution, Business benefit.**

**1. A website enquiry arrives. Should the rep create an Account right away?**
No. Create a Lead. Convert only when the person shows real interest. This keeps the customer list clean and avoids fake accounts.

**2. A rep converted a lead, then asked, "Where did my lead go?"**
Converted leads leave the Leads list. The data now lives in an Account, a Contact and an Opportunity, so nothing is lost. Check the Account's Related tab.

**3. The manager asks, "How much business is in the pipeline?"**
Add up the Amount of open Opportunities, ideally in a report by stage. This only works if every opportunity has an Amount, so it must be filled in every time.

**4. A customer buys a second product. New Account or new Opportunity?**
A new Opportunity on the same Account. One company, many deals. All history stays in one place.

**5. A rep wants to know who at Tata to call. Where do they look?**
The Contacts on the Tata Test Ltd account page. That is why Contacts were placed on the main screen on Day 2.

**6. Marketing asks which channel brings the best customers. How do you answer?**
Lead Source is stored on the lead and carried across on conversion, so we can report which sources lead to won deals. It needs to be filled in consistently.

**7. A rep creates an Opportunity with no Account. Is that a problem?**
Yes. A deal with no customer cannot be tracked or reported properly. A validation rule can enforce it.

**8. What is the difference between a Lead and a Contact?**
A Lead is an unqualified prospect. A Contact is a known person linked to an Account.

**9. Why does Probability change when you change the Stage?**
Each stage has a default win chance, such as lower at Prospecting and higher near the end. It lets the manager forecast revenue.

**10. A rep accidentally opens the "Close This Opportunity" box. What do you tell them?**
Cancel it. Closing a deal as Won or Lost removes it from the open pipeline, so it should only happen when the deal is really decided. If saved by mistake, edit the Stage back.

**11. Conversion left an opportunity name unfinished. Why does it matter?**
Managers scan the list by name. A clear name (customer, then purpose) makes the pipeline readable. Clean up names right after conversion.

**12. Explain the lead-to-deal journey to a non-technical manager.**
"An enquiry comes in as a lead. When the customer shows interest, we convert it, which creates the company, the contact person and the deal. The deal then moves through stages until we win or lose it."

## Part 4: Quick definitions
- **Lead:** possible customer, not yet qualified.
- **Account:** a company.
- **Contact:** a person at a company.
- **Opportunity:** a possible deal.
- **Convert:** turn a qualified lead into an Account, Contact and Opportunity.
- **Stage:** where a deal is in the sales process.
- **Probability:** estimated chance of winning, set by the stage.

## Part 5: Self-check
- [ ] I can explain the four objects and how they connect without notes
- [ ] I can convert a lead and find all three new records
- [ ] I can say why Amount must be filled in on every opportunity
- [ ] I can answer scenarios 1 to 12 aloud in my own words
