# How to change the project lead in many Jira projects at once

A lead leaves or moves to another team, and forty projects still show the old name.

## Without an app

Open each project, go to **Project settings > Details**, pick a new lead and save. Atlassian tracks a request for a bulk change of the project lead ([JRACLOUD-44299](https://jira.atlassian.com/browse/JRACLOUD-44299)). Until it ships, the choices are manual work or the REST API.

## With Bulker

1. Open **Settings > Apps > Bulker > Project Lead Manager**. The list shows key, name, lead and type of every project that is not archived.
2. Type the old lead in **Filter by current project lead name...** and click **Select All by Lead**. For a hand-picked set, use **Search by project key, name, or ID...** and tick rows.
3. Click **Change Project Lead (N)**, pick the new lead under **New Project Lead** and click **Change Lead**.
4. Read the result banner. Each project gets one line, also in **Logs** with status **Done** or **Failed**.

![Bulker Project Lead Manager with twelve projects selected by their current project lead](../images/bulker/project-lead-manager.png)
*Filter by the current lead, select all, change once.*

## Tips

- Only the lead changes. Default assignee, category, description and schemes stay as they are.
- The new lead needs the Administer Projects permission. If Jira refuses one project, the others still go through.
- Apps cannot be project leads. Pick a real user.
- With the Advanced edition, the **Change Project Lead** action in Jira Automation can run when a handover ticket is closed. Put the project keys in **Projects** and the successor's account ID in **New Project Lead**.

## Read more

- [Bulker: features and use cases](../apps/bulker.md)
- [Hand over a leaver's filters, dashboards and project leads](jira-offboarding-filters-dashboards-project-lead.md)
- [How to change the project lead in multiple projects](https://moy-apps.com/blog/how-to-bulk-change-jira-project-lead?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app.
