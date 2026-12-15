# Show which projects a Jira user can access

A colleague changes teams, a contractor leaves, or a manager asks "what can Anna see?". In Jira Cloud there is no single page with the answer. This is one of the most asked admin questions in the Atlassian Community.

## Without an app

- An organization admin can open the user in Atlassian Administration and choose **View Jira space roles**. It lists the project roles, not the permissions.
- For one project and one work item, **Settings > System > Admin Helper > Permission Helper** explains why the user can or cannot see it.
- Otherwise you open every project's permission scheme and every group.

This works for one project. It does not work for "all projects".

## With AuditAdmin

1. Open the Jira **Apps** menu and choose AuditAdmin for Jira. If it does not open, ask a Jira admin to add you under **Manage Apps > AuditAdmin for Jira > Configure > Select users**.
2. Open the **By User** tab.
3. Click **Select user** and pick the person.
4. Click **Load User Audit**.
5. Read the result: the user's groups, projects, **Direct Roles**, **Group Roles (with groups)** and **Work Item Security Access**.
6. Click **Export CSV** or **Export JSON**. For issue security levels there are separate buttons, **Export Work Item Security CSV** and **Export Work Item Security JSON**.

The split between direct roles and roles through groups matters: when you remove a person from a project role, the access through a group stays. The result names the group, so you know which membership to change.

## Tips

- For a leaver, run the audit before and after the change and keep both files.
- A colleague who moves teams: compare the export with the list of projects of the new team and remove the rest.
- Do the same per group in **By Group** if many people share the same access.
- AuditAdmin shows access. You change it in Jira.

## Read more

- [AuditAdmin: features and use cases](../apps/auditadmin.md)
- [Run a Jira access review](jira-access-review.md)
- [Offboarding checklist for Jira admins](https://moy-apps.com/blog/jira-user-left-company-offboarding-admin-checklist?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app.
