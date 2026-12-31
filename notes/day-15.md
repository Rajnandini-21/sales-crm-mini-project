Day 15: Reports (Notes + Business Scenarios)

Roadmap topic (Day 15): Learn reports: tabular, summary and matrix reports; filters, grouping and charts. Create a Lead or Opportunity report.

Part 1: Notes
The business problem (Sunrise Industrial Supplies)

Every Monday the manager asks: how many deals are open, at which stage, and who owns them? Staff were counting in Excel. Reports answer these questions from live Salesforce data.

What a report is

A saved question about your data, with filters, groupings and an optional chart. It always shows live data.

The four report formats
Format	What it shows	Example
Tabular	A plain list of rows, no grouping	All open deals
Summary	Rows grouped by one or more fields, with subtotals	Deals grouped by Stage
Matrix	Grouped by rows and columns	Stage down the side, Owner across the top
Joined	Several report blocks side by side	Deals and follow-ups together
Parts of a report
Part	What it does	Example
Report type	Decides which objects and fields are available	Opportunities
Filters	Limit which records show	Stage equals Prospecting
Grouping	Puts rows into buckets with counts or sums	Group by Stage
Columns	The fields shown	Name, Amount, Close Date
Chart	A picture of the grouped data	Donut by Stage
Summary field / formula	Calculated numbers across groups	Sum of Amount
Filters, scope and visibility
Filters: field, operator and value (Stage equals Prospecting).
Scope: All opportunities, My opportunities or My team's.
Reports show only records the running user can see (org-wide default, role, sharing).
Reports live in folders. Folder sharing controls who can open them.
Charts

Chart types include bar, column, line, donut and funnel. A chart needs a grouping. I used a donut chart with Record Count grouped by Stage.

Part 2: What I built on Day 15
A Tabular report of opportunities
A Summary report of opportunities grouped by Stage
A Matrix report idea: rows by Stage, columns by Opportunity Owner (practised grouping columns)
Applied a filter: Stage equals Prospecting
Added a donut chart: Record Count grouped by Stage
Saved the report as "Sales CRM - Prospecting Opportunities"
Result: the chart showed 2 opportunities in Prospecting
Next

Day 16: build a dashboard from these reports.

Part 3: Business scenario questions with answers

Answer pattern: Problem, Solution, Business benefit.

1. The manager asks, "How many deals are at each stage?" How do you answer? A Summary report on Opportunities grouped by Stage with a Record Count and a sum of Amount. Benefit: a live answer in seconds, no Excel.

2. How do you show deals by stage and by owner together? A Matrix report: Stage as rows, Opportunity Owner as columns. Benefit: see who is behind at each stage.

3. The manager wants only deals in Prospecting. How? Add a filter: Stage equals Prospecting. Benefit: a focused list for the follow-up push.

4. What is the difference between tabular, summary and matrix reports? Tabular is a plain list. Summary groups rows with subtotals. Matrix groups on both rows and columns.

5. A report shows fewer records for a rep than for the manager. Why? Reports follow record access. With private deals a rep sees only their own, and the manager sees the team's through the role hierarchy.

6. Report vs dashboard? A report shows detailed rows. A dashboard shows charts and numbers from several reports on one page.

7. What is a report type? It decides which objects and fields the report can use, and how related objects connect. For example, "Opportunities" or a custom type "Opportunities with Follow-Ups".

8. How do you see deals closing this month? Filter Close Date to "This Month" and Stage not Closed Lost. Group by Stage if needed.

9. How do you add a chart? Run the report, click Add Chart, choose a type, set the value (Record Count) and the grouping (Stage), then save.

10. A report is empty. What do you check? The filters and date range, the scope (My versus All), the report type, and whether the user can see the records.

11. Tell me what you did on Day 15. "I built reports on the Sales CRM so the manager can see the pipeline without Excel. I grouped opportunities by stage, filtered to Prospecting, added a donut chart, and saved it for the Monday meeting."

Part 4: Quick definitions
Report: a saved question about your data.
Report type: which objects and fields a report can use.
Grouping: buckets with subtotals.
Filter: limits which records show.
Chart: a picture of grouped data.
Matrix: groups by rows and columns.
Dashboard: charts from several reports on one page.
Part 5: Self-check
[ ] I can explain tabular, summary, matrix and joined reports
[ ] I can build a summary report with a filter and a chart
[ ] I can say why two users may see different numbers in the same report
[ ] I can answer scenarios 1 to 11 aloud in my own words
