# Change one scheme in many Jira projects

You have built a better permission scheme. Now 80 projects have to use it.

## Without an app

Open each project, go to **Permissions**, choose **Actions > Use a different scheme** and select the new one. Issue type and priority schemes are easier: Jira can connect them to several projects in one step. Admins who can write scripts can use the REST API.

## With Bulker

1. Open **Space Schemes** and select the projects.
2. Choose the scheme type and the new scheme.
3. Click **Assign Scheme**. You get one result line for each project.

To copy a complete setup, use **Copy Space Config**. It shows a preview and can undo the last five copies.

## Tips

- Test with one small project first.
- For workflow schemes, decide before the change where each old status goes.
- Tell the project leads the day before.

## Read more

- [Bulker: features and use cases](../apps/bulker.md)
- [How to bulk change Jira schemes](https://moy-apps.com/blog/how-to-bulk-change-jira-schemes?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Change the permission scheme of several projects](https://moy-apps.com/blog/bulk-change-jira-permission-scheme-multiple-projects?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Workflow scheme change and status mapping](https://moy-apps.com/blog/jira-change-workflow-scheme-projects-with-issues-status-mapping?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app.
