# Run a Jira access review

An auditor asks who can administer Jira and who can see the HR project. In Jira, the answer is spread over global permissions, permission schemes, roles and groups.

## Without an app

1. Open **Global permissions** and write down the groups.
2. Open each permission scheme and note who has **Administer Projects** and **Browse Projects**.
3. Look up the members of each group and each project role.
4. An organization admin can export the users with their groups.

This is fine for a small site. With fifty projects it takes days.

## With AuditAdmin

1. A Jira admin opens **Manage Apps > AuditAdmin for Jira > Configure**, adds the reviewer under **Select users** and clicks **Save**. The reviewer then needs no Jira admin rights.
2. Open **By Global Permission**, choose **Administer Jira**, click **Load Global Permissions** and then **Export CSV**.
3. Open **By Project Permission**, choose **Administer Projects**, click **Load Projects** and then **Export CSV**. The result shows every project with its **Users with Permission** and **Groups with Permission**.
4. Open **By Group** (**Search Groups**, **Load Group Audit**) for groups with a lot of access. Members show as active or inactive.
5. Open **Project Roles** for the projects with sensitive data and tick **Only show roles used in the permission scheme**.
6. Send each project owner their part of the list and ask: is this still needed?
7. Make the changes in Jira and export again as evidence.

Review table for the answers:

| Project | Person or group | Permission | Still needed? | Decided by | Date |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

## Tips

- Start with the groups that have admin rights.
- Review every quarter, and also when someone changes teams.
- Keep the export together with the date and the name of the reviewer.

## Read more

- [AuditAdmin: features and use cases](../apps/auditadmin.md)
- [Show which projects a user can access](show-which-jira-projects-a-user-can-access.md)
- [Find where a Jira group is used](find-where-a-jira-group-is-used.md)
- [Export project members with their roles](export-jira-project-members-and-roles.md)
- [Offboarding checklist for Jira admins](https://moy-apps.com/blog/jira-user-left-company-offboarding-admin-checklist?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app.
