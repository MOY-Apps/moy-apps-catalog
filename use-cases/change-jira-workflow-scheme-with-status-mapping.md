# How to change the workflow scheme of Jira projects that have issues

Jira switches the workflow scheme of an empty project directly. If the project has issues, it asks where every old status goes, and you repeat that for each project.

## Without an app

Change the scheme in each project's settings and work through Jira's status migration wizard. With ten projects that is an afternoon, and a wrong mapping moves real issues into the wrong status.

## With Bulker

Two routes, depending on how much control you want.

**Fast: Space Schemes**

1. Open **Space Schemes** and select the projects.
2. Choose **Workflow Schemes** and the new scheme, then click **Assign Scheme**.
3. Bulker builds the mapping for you: the same status, else the same name, else the first status of the same category, else the initial status of the workflow. You get one result line per project.

This tab has no preview and no undo.

**Reviewed: Copy Space Config**

1. Choose a source project that already uses the right workflow scheme, and the targets.
2. Set the workflow scheme row to **Link the same scheme** or **Clone, then link**, then **Preview changes**.
3. Click **Review** on the workflow row. For every issue type the dialog shows **Now**, **Becomes**, **Change to** and the number of **Issues**. Change any target.
4. Click **Apply N change(s)**.

![Status migration dialog in Bulker for one project: each issue type with Now, Becomes and Change to columns and an issue count](../images/bulker/status-migration.png)
*Every old status, where it goes and how many issues it affects.*

## Tips

- Run one small project first and look at its issues afterwards.
- Both routes work on company-managed projects only.
- Undo puts the schemes back, not the statuses of issues that were already moved.

## Read more

- [Bulker: features and use cases](../apps/bulker.md)
- [Copy a project configuration to existing projects](copy-jira-project-configuration-to-existing-projects.md)
- [Workflow scheme change and status mapping](https://moy-apps.com/blog/jira-change-workflow-scheme-projects-with-issues-status-mapping?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app.
