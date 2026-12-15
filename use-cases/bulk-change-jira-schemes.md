# Change one scheme in many Jira projects

You have built a better permission scheme. Now 80 projects have to use it.

## Without an app

Open each project, go to **Permissions**, choose **Actions > Use a different scheme** and select the new one. Issue type and priority schemes are easier: Jira can connect them to several projects in one step. Admins who can write scripts can use the REST API.

## With Bulker

1. Open **Space Schemes** and select the projects. Bulker lists company-managed projects.
2. Choose one scheme type: workflow, issue type, issue security, issue type screen, field configuration, priority, notification or permission.
3. Pick the new scheme and click **Assign Scheme**. You get one result line for each project.

![Bulker Space Schemes tab with five spaces selected, a scheme type chosen and a new scheme in the dropdown](../images/bulker/space-schemes.png)
*Several projects, one scheme type, one new scheme.*

This tab has no preview and no undo, so test one project first. For a workflow scheme on projects with issues, Bulker builds the status mapping itself. To copy a complete setup and see a preview, use **Copy Space Config**: it can undo the last five copies.

## Tips

- Test with one small project first.
- For workflow schemes, decide before the change where each old status goes.
- Tell the project leads the day before.
- For a reviewed status mapping, see [Change the workflow scheme with status mapping](change-jira-workflow-scheme-with-status-mapping.md).

## Read more

- [Bulker: features and use cases](../apps/bulker.md)
- [Copy a project configuration to existing projects](copy-jira-project-configuration-to-existing-projects.md)
- [How to bulk change Jira schemes](https://moy-apps.com/blog/how-to-bulk-change-jira-schemes?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Change the permission scheme of several projects](https://moy-apps.com/blog/bulk-change-jira-permission-scheme-multiple-projects?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Workflow scheme change and status mapping](https://moy-apps.com/blog/jira-change-workflow-scheme-projects-with-issues-status-mapping?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app.
