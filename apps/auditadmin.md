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

Open **By Project Permission**, choose **Administer Projects**, load the projects and export the CSV. Repeat in **By Global Permission** for **Administer Jira**. Send each project owner their rows and ask them to confirm.

### Check a person who changes teams or leaves

Open **By User**, select the person and load the audit. You see groups, direct roles and roles that come from groups on one page.

### Check a group before you delete it

Open **By Group**, find the group and load the audit. It shows the members, the projects and the security levels. Check filters, dashboards and automation rules separately.

### Clean up project roles

Open **Project Roles**, pick a project and tick **Expand groups to show individual members**. Roles that the permission scheme does not use are marked.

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

## FAQ

**Can AuditAdmin change permissions?**
No. It shows and exports them. You make the change in Jira.

**Can an auditor use it without being a Jira admin?**
Yes. An admin selects the person under **Configure**.

**Does it show access through groups?**
Yes, with the names of the groups.

## Related guides

- [Use case: run a Jira access review](../use-cases/jira-access-review.md)
- [Find filters and dashboards shared with everyone](https://moy-apps.com/blog/jira-filters-dashboards-shared-with-everyone-fix-sharing?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Who changed a scheme, owner or project lead?](https://moy-apps.com/blog/jira-audit-who-changed-schemes-owners-project-lead?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app. Questions: [support portal](https://moy-apps.atlassian.net/servicedesk/customer/portal/2). Need something the app does not do? We also build [custom Atlassian apps](../services/custom-development.md). Atlassian, Jira and Confluence are trademarks of Atlassian.
