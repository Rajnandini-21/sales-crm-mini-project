Day 16: Dashboards (Notes + Business Scenarios)

Roadmap topic (Day 16): Build a dashboard from reports. Add charts and a metric, understand the running user and folder sharing.

Part 1: Notes
The business problem (Sunrise Industrial Supplies)

Every Monday the sales manager does not want to open five reports. They want one screen that shows the pipeline. A dashboard gives that.

What a dashboard is

A one-page view of charts, metrics and tables. Each component (widget) is built from a saved report. A dashboard has no data of its own. If the report is empty or filtered, the widget is too.

Report to dashboard flow

Report (filters, grouping, chart) feeds a Widget on the Dashboard, which sits in a Folder with sharing.

Widget types I used
Widget	Display As	Built from	Shows
Deals by Stage	Donut	Stage summary report	Deals count per stage
Prospecting Deals	Vertical Bar	Sales CRM - Prospecting Opportunities	Deals in Prospecting
Total Pipeline (Rs)	Metric	Stage summary report	Sum of Amount
Rules I learned
A chart widget needs a report with a grouping (a Summary or Matrix report). A tabular report has no chart.
The groups come from the report. The widget has no separate Groups setting for a donut or bar.
The Metric widget needs Sum of Amount. If the report does not summarize Amount, only Record Count is offered. Fix it in the report: Amount column, Summarize, Sum.
Report filters apply to the dashboard. My report was filtered to Stage = Prospecting, so deals in other stages never appeared.
A count chart changes when a Stage changes. It does not change when Amount changes. The metric changes when Amount changes.
The dashboard shows data as of the last Refresh.
Running user (View Dashboard As)
Option	What happens	Example
Run as a fixed user	Everyone sees that one user's data	Manager's dashboard seen by all
Run as the logged-in user	Each viewer sees data they have access to	Rohan sees his deals, the manager sees the team's
Let viewers choose	Viewer picks whose data to see	Manager checks Rohan's view

I kept it as Me because it is for practice and I am the admin.

Folders and sharing
Sharing is done on the folder, not on the dashboard.
A private folder cannot be shared.
Folder access: Viewer (open), Editor (change), Manager (everything).
To share: create a folder, move the dashboard into it, share the folder.
Part 2: What I built on Day 16
Dashboard: Sales CRM - Pipeline Overview (Private Dashboards folder)
Widget 1: Deals by Stage (donut, sorted by Record Count)
Widget 2: Prospecting Deals (vertical bar)
Widget 3: Total Pipeline (Rs) (metric, Sum of Amount)
Fixed my reports: added Stage grouping and a chart, summarized Amount
Removed the Stage = Prospecting filter from the Stage summary report
My test results
Test	Expected	What I saw
Changed Amount on a deal in the report	Total Pipeline changes after Refresh	Total became Rs 6,05,000
Changed Amount on a deal outside the report filter	No change	No change (filter excluded it)
Changed a deal's Stage to Prospecting	Counts change after Refresh	
View Dashboard As	Me	Me
Part 3: Business scenario questions with answers

Answer pattern: Problem, Solution, Business benefit.

1. The manager wants the whole pipeline on one screen. How? Build a dashboard with a stage chart, a prospecting chart and a total-amount metric from saved reports. Benefit: one screen on Monday, no Excel.

2. I changed a deal's Amount but the dashboard did not change. Why? Possible causes: dashboard not refreshed, the report filters exclude the deal, the widget uses Record Count instead of Sum of Amount, or the report was not saved. I check the report first, then the widget.

3. Why can a chart not be added to a dashboard? The report has no grouping. Dashboards need a Summary or Matrix report with a grouping.

4. Report vs dashboard? A report lists rows with filters. A dashboard shows charts and numbers from several reports on one page.

5. What is the running user? The user whose data access the dashboard uses. A fixed user shows everyone the same data. The logged-in user option shows each person their own data.

6. A rep should see only their own deals on the dashboard. How? Set the dashboard to run as the logged-in user. The rep's access (org-wide default, role) limits what they see.

7. A rep with no access can see sensitive totals. Why? The dashboard probably runs as a fixed user with wide access. Change it to the logged-in user.

8. How do you share a dashboard? Put it in a folder and share the folder as Viewer, Editor or Manager.

9. What is the difference between Record Count and Sum of Amount? Record Count is the number of deals. Sum of Amount is the money total.

10. Can a dashboard have a filter? Yes. A dashboard filter (for example Owner or Close Date) narrows all widgets together.

11. Tell me what you did on Day 16. "I built a Pipeline Overview dashboard for the sales manager with three widgets: deals by stage, prospecting deals and total pipeline amount. When the total did not change, I found my report was filtered to Prospecting only, fixed the filter, refreshed, and the total updated."

Part 4: Quick definitions
Dashboard: a page of charts and metrics from reports.
Widget (component): one chart, metric or table.
Metric: one big number.
Refresh: reload the data in the dashboard.
Running user: the user whose access the dashboard uses.
Folder: where reports and dashboards are stored and shared.
Part 5: Self-check
[ ] I can build a dashboard with a chart and a metric
[ ] I can explain why a widget does not change after data changes
[ ] I can explain the running user options
[ ] I can say how sharing works (folder, Viewer, Editor, Manager)
[ ] I can answer scenarios 1 to 11 aloud in my own words
