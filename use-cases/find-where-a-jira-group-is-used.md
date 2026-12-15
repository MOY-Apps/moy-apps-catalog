# Find where a Jira group is used before you delete it

The site has groups like "jira-users-old" or "contractors-2021". Someone wants to delete them. Jira's group page shows the members, but it does not show where the group is used. Atlassian lists this as a request with over 1,000 votes ([JRACLOUD-71967](https://jira.atlassian.com/browse/JRACLOUD-71967)).

## Without an app

Atlassian publishes a [REST and Python recipe](https://support.atlassian.com/jira/kb/how-to-find-group-usage-in-permission-schemes-for-jira-cloud-via-rest-api-and-python/) that finds groups in permission schemes. It needs a script, an API token and someone who runs it. Without it, you open every permission scheme and every project role by hand.

## With AuditAdmin

1. Open AuditAdmin for Jira from the **Apps** menu and go to the **By Group** tab.
2. Type the group name into **Search Groups** and select it.
3. Click **Load Group Audit**.
4. Read the result: the members with their account ID and active or inactive status, the projects where the group has access and its work item security access.
5. Click **Export CSV** or **Export JSON** and attach the file to your change ticket.
6. Decide per project: replace the group with a role or another group, then delete the group in Jira.

Check one more thing: AuditAdmin does not report where a group is used in filters, dashboards or automation rules. Search for the group name there before you delete it. For filters and dashboards shared with a group, [Bulker's sharing tools](https://moy-apps.com/blog/jira-filters-dashboards-shared-with-everyone-fix-sharing?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog) change the sharing in bulk.

## Tips

- A group whose members are all inactive and which appears in no project is a candidate for deletion. Confirm with the project owners first.
- Do not delete the group in the middle of a review. Export first, change second, export again.
- Give groups names that say what they grant, for example "proj-billing-developers".

## Read more

- [AuditAdmin: features and use cases](../apps/auditadmin.md)
- [Show which projects a user can access](show-which-jira-projects-a-user-can-access.md)

MOY Apps makes this app.
