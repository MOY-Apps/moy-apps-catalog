# Export the members of a Jira project with their roles

A project owner or an auditor asks for "a list of everyone on project X and what role they have". The Jira project page shows people and groups per role, but there is no export, and groups hide the individual members. The question appears in the Atlassian Community in many forms ("How to export users per project").

## Without an app

Open **Project settings > People** and copy the names by hand. For group members, open each group in Atlassian Administration. An organization admin can export the users of the site with their groups, but that file does not say which project they work in.

## With AuditAdmin

1. Open AuditAdmin for Jira from the **Apps** menu and go to the **Project Roles** tab.
2. Pick the project.
3. Tick **Expand groups to show individual members**, so that the group members are listed one by one.
4. Click **Load Role Assignments**.
5. Read the table: each role, who is assigned, the member count and whether the role is **Used in Scheme** (yes or no).
6. Click **Export CSV** or **Export JSON**.

To see only roles that give something, tick **Only show roles used in the permission scheme** and load again. Roles marked as not used are candidates for removal.

## Tips

- Send the file to the project owner with the question "is everyone here still needed?". The review table in [Run a Jira access review](jira-access-review.md) can be used for the answers.
- A role with many members and no use in the scheme is cleaner to remove than to leave.
- Run the export after each change and keep the date in the file name, for example `ABC-roles-2026-12-15.csv`.
- For a view by person across all projects, use the **By User** tab instead.

## Read more

- [AuditAdmin: features and use cases](../apps/auditadmin.md)
- [Show which projects a user can access](show-which-jira-projects-a-user-can-access.md)

MOY Apps makes this app.
