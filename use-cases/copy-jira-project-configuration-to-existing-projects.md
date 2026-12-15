# How to copy a Jira project configuration to existing projects

One project is set up the way you want. Twenty others are not, and they already hold issues.

## Without an app

Jira can share an existing project's configuration only when you create a new project. For projects that already exist you open each one in **Project settings** and reassign the permission, workflow, notification, screen and other schemes by hand. Issue type and priority schemes are the exception: Jira can attach one to several projects at once.

## With Bulker

1. Open **Settings > Apps > Bulker > Copy Space Config**.
2. Choose the **Source space** and one or more **Target spaces**. Bulker calls projects "spaces". Both sides must be company-managed.
3. For each scheme type pick **Skip**, **Link the same scheme** or **Clone, then link**.
4. Click **Preview changes**. Every row reads **Link**, **Clone + link**, **Already set** or **Blocked**, with the reason.
5. If a target has issues and its workflow scheme changes, click **Review** and check the status mapping.
6. Click **Apply N change(s)**.

![Bulker Copy Space Config tab with a source project, three target projects and a table with Skip, Link and Clone per scheme type](../images/bulker/copy-config.png)
*Source, targets and one decision per scheme type.*

## Tips

- Link when the projects must stay identical: change the scheme once and every linked project follows. Clone when a project should start from the same setup and then differ.
- A clone copies the scheme only. Workflows and screens behind it stay shared.
- One preview takes up to 50 targets.
- The last five copies can be undone. Undo does not move issues back to an earlier status.

## Read more

- [Bulker: features and use cases](../apps/bulker.md)
- [Change the workflow scheme and map statuses](change-jira-workflow-scheme-with-status-mapping.md)
- [How to copy a Jira project configuration to existing projects](https://moy-apps.com/blog/how-to-copy-jira-project-configuration-to-existing-projects?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Link or clone: shared scheme or own copy](https://moy-apps.com/blog/jira-link-or-clone-scheme-shared-scheme-vs-own-copy?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app.
