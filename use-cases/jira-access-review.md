# Run a Jira access review

An auditor asks who can administer Jira and who can see the HR project. In Jira, the answer is spread over global permissions, permission schemes, roles and groups.

## Without an app

1. Open **Global permissions** and write down the groups.
2. Open each permission scheme and note who has **Administer Projects** and **Browse Projects**.
3. Look up the members of each group and each project role.
4. An organization admin can export the users with their groups.

This is fine for a small site. With fifty projects it takes days.

## With AuditAdmin

1. Open **By Global Permission**, choose **Administer Jira** and export the CSV.
2. Open **By Project Permission**, choose **Administer Projects** and export the CSV.
3. Open **By Group** for groups with a lot of access.
4. Send each project owner their part of the list and ask: is this still needed?
5. Make the changes in Jira and export again as evidence.

## Tips

- Start with the groups that have admin rights.
- Review every quarter, and also when someone changes teams.
- Keep the export together with the date and the name of the reviewer.

## Read more

- [AuditAdmin: features and use cases](../apps/auditadmin.md)
- [Offboarding checklist for Jira admins](https://moy-apps.com/blog/jira-user-left-company-offboarding-admin-checklist?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app.
