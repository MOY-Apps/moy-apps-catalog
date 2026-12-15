# AuditAdmin for Jira

AuditAdmin shows who has access to what in Jira: global permissions, project permissions, project roles, groups and issue security. You can look at it by permission, by user, by group or by project, and export it to CSV or JSON.

| | |
| --- | --- |
| Works with | Jira Cloud |
| Install | [Atlassian Marketplace](https://marketplace.atlassian.com/apps/1235391) |
| Product page | [moy-apps.com](https://moy-apps.com/apps/auditadmin?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog) |
| User guide | [Documentation](https://moy-apps.atlassian.net/wiki/spaces/Info/pages/19005441) |

## Who it is for

- Companies that review access for ISO 27001, SOC 2 or an internal audit
- Banks, insurers and other regulated businesses
- Jira admins who take over a site that has grown for years
- Security teams that answer "who can see this project?"

## Problems it solves

- Nobody can say how many people are Jira administrators.
- A person gets access through a group, and the project settings do not show it.
- Before deleting a group, you need to know where it is used.
- The auditor wants a file, not screenshots.

## What it does

- **By Global Permission:** users, groups and apps for each global permission.
- **By Project Permission:** every project with the users and groups that hold one permission.
- **By User:** one person's groups, projects, direct roles, roles through groups and issue security.
- **By Group:** members, projects and issue security of a group.
- **Project Roles:** who is in each role and whether the permission scheme uses it.
- **Export** to CSV and JSON. An admin can give chosen people access to the app, for example an auditor.

## Use cases

### Run a quarterly access review

Open **By Project Permission**, choose **Administer Projects**, click **Load Projects** and then **Export CSV**. Repeat in **By Global Permission** with **Administer Jira** and **Load Global Permissions**. Send each project owner their rows and ask them to confirm. Full walk-through: [run a Jira access review](../use-cases/jira-access-review.md).

### Find out who can administer Jira

Open **By Global Permission**, pick **Administer Jira** and click **Load Global Permissions**. The result lists the users, groups and apps that hold it. Do the same for **Make bulk changes**. Export the CSV to keep the state of the day.

### Check a person who changes teams or leaves

Open **By User**, click **Select user** and click **Load User Audit**. You see groups, projects, **Direct Roles**, **Group Roles (with groups)** and **Work Item Security Access** on one page. Details: [show which projects a user can access](../use-cases/show-which-jira-projects-a-user-can-access.md).

### Check a group before you delete it

Open **By Group**, use **Search Groups** and click **Load Group Audit**. It shows the members with their active or inactive status, the projects and the security levels. Check filters, dashboards and automation rules separately. More: [find where a group is used](../use-cases/find-where-a-jira-group-is-used.md).

### Export the members of a project with their roles

Open **Project Roles**, pick the project, tick **Expand groups to show individual members** and click **Load Role Assignments**, then **Export CSV**. Tick **Only show roles used in the permission scheme** to hide roles that grant nothing. See [export project members with their roles](../use-cases/export-jira-project-members-and-roles.md).

### Let an auditor look without admin rights

Open **Manage Apps**, find AuditAdmin for Jira, click **Configure**, use **Select users** and **Save**. The selected person opens the app from the Jira **Apps** menu and needs no Jira admin permission.

## Ready to use

**Access review checklist**

1. Who has **Administer Jira**? Most sites need only a few people.
2. Who has **Administer Projects** in each project? Is there an owner for every entry?
3. Which groups have access to more projects than their name suggests?
4. Which users in admin groups are inactive?
5. Which project roles are not used in the permission scheme?
6. Who can make bulk changes?
7. Save the export with the date and the name of the reviewer.

**Review table for project owners**

| Project | Person or group | Permission | Still needed? | Decided by | Date |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

**JQL to find confidential issues without protection**

```
labels = confidential AND level IS EMPTY
```

## When Jira is enough

- You want to know why one person can or cannot see one issue. Use the **Permission Helper** in Jira.
- You need a list of users with their groups. An organization admin can export it in Atlassian Administration.
- You want the project roles of one user. In Atlassian Administration, open the user and choose **View Jira space roles**. It shows roles, not permissions.

## FAQ

**Can AuditAdmin change permissions?**
No. It shows and exports them. You make the change in Jira.

**Does it export to a file?**
Yes. Each tab has **Export CSV** and **Export JSON**. **By User** also has **Export Work Item Security CSV** and **JSON**.

**Can an auditor use it without being a Jira admin?**
Yes. An admin selects the person under **Configure**.

**Does it show access through groups?**
Yes, with the names of the groups.

## Related guides

- [Run a Jira access review](../use-cases/jira-access-review.md)
- [Show which projects a user can access](../use-cases/show-which-jira-projects-a-user-can-access.md)
- [Find where a Jira group is used before you delete it](../use-cases/find-where-a-jira-group-is-used.md)
- [Export project members with their roles](../use-cases/export-jira-project-members-and-roles.md)
- [Find filters and dashboards shared with everyone](https://moy-apps.com/blog/jira-filters-dashboards-shared-with-everyone-fix-sharing?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Who changed a scheme, owner or project lead?](https://moy-apps.com/blog/jira-audit-who-changed-schemes-owners-project-lead?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app. Questions: [support portal](https://moy-apps.atlassian.net/servicedesk/customer/portal/2). Need something the app does not do? We also build [custom Atlassian apps](../services/custom-development.md). Atlassian, Jira and Confluence are trademarks of Atlassian.
