# Bulker: bulk schemes and configuration for Jira

Bulker changes many Jira projects at once. It copies a project's configuration to other existing projects, assigns schemes, adds people to roles, changes project leads, archives projects, and updates the owners and sharing of filters and dashboards.

| | |
| --- | --- |
| Works with | Jira Cloud |
| Languages | English |
| Install | [Atlassian Marketplace](https://marketplace.atlassian.com/apps/1234753) |
| Product page | [moy-apps.com](https://moy-apps.com/apps/bulker?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog) |
| User guide | [Documentation](https://moy-apps.atlassian.net/wiki/spaces/Info/pages/2785284) |

## Who it is for

- Companies with dozens or hundreds of Jira projects
- Jira admins after a merger or a Server to Cloud migration, when every project is set up differently
- Agencies and IT service providers that run one project per customer
- Teams that need a standard permission or workflow setup everywhere

## Problems it solves

- Jira shares a configuration only when you create a new project, not with projects that already exist.
- A new permission scheme has to be assigned project by project.
- Someone leaves, and their filters, dashboards and projects need a new owner.
- Scheme names follow no rule, so nobody knows what is still in use.

## What it does

- **Copy Space Config:** one source, many targets, eight scheme types. Link the same scheme or clone it first. With a preview, status mapping and undo for the last five copies.
- **Space Schemes:** assigns one workflow, permission, notification, issue type, screen, field configuration, priority or security scheme to many projects.
- **Bulk Add Users/Groups:** adds people to a role in many projects.
- **Project Lead Manager:** replaces a lead everywhere at once.
- **Filters and Dashboards Manager:** changes owners, viewers and editors in bulk.
- **Rename:** prefix, suffix, find and replace, and a naming policy with preview and undo.
- **Archive and unarchive** many projects, with a log of every change.
- **Jira Automation actions** in the Advanced edition, for example create or archive a project from a rule.

## Use cases

### Make existing projects match a reference project

Open **Copy Space Config**, choose the source and the targets, then select **Link the same scheme** or **Clone, then link** for each scheme type. Click **Preview changes**, review the status mapping and apply.

### Roll out a new permission scheme

Open **Space Schemes**, select the projects, choose **Permission schemes** and the new scheme, then **Assign Scheme**. Try it on one project first, because this tab has no preview.

### Hand over the work of someone who left

In **Filters Manager**, sort by owner, tick the filters and use **Change Owner**. Repeat in **Dashboards Manager**. Then filter by the old lead in **Project Lead Manager** and set the new one.

### Give a team the same role in many projects

Open **Bulk Add Users/Groups**, select the projects and the role, search for the people or groups and click **Add**.

## Ready to use

**Naming policies for the Rename tab**

| Object | Policy | Example result |
| --- | --- | --- |
| Scheme of one project | `{key}: *` | `CP: Kanban Issue Type Scheme` |
| Scheme used by many projects | `Shared: *` | `Shared: Standard Permission Scheme` |
| Old scheme to remove later | `ZZZ: *` | `ZZZ: Old HR Screen Scheme` |

`{key}` is a project key and `*` is any text.

**Checklist: an employee leaves**

1. Filters: change the owner.
2. Dashboards: change the owner.
3. Project lead: set a new lead.
4. Project roles and groups: remove the person in Jira.
5. Automation rules: check the rule owner and actor.

**Checklist: before you change a workflow scheme**

1. List the statuses of the old and the new workflow.
2. Decide where each old status goes.
3. Test with one small project.
4. Change the rest outside working hours.

## When Jira is enough

- Jira can associate one issue type scheme with several projects in one step.
- A new project can share the configuration of an existing one when you create it.
- Archiving two or three projects by hand is quick.
- Bulk editing issues is a native Jira feature. Bulker does not edit issues.

## FAQ

**Does Bulker change issues?**
Not their fields. When a workflow scheme changes, issues move to the statuses in your mapping.

**Can I undo a change?**
Yes for the last five configuration copies, and for renames within 30 days. Statuses that were migrated are not restored.

**Does it work with team-managed projects?**
Archiving and schemes are for company-managed projects.

## Related guides

- [How to bulk change Jira schemes](https://moy-apps.com/blog/how-to-bulk-change-jira-schemes?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Copy a project configuration to existing projects](https://moy-apps.com/blog/how-to-copy-jira-project-configuration-to-existing-projects?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Bulk change filter owners and sharing](https://moy-apps.com/blog/how-to-bulk-change-jira-filter-owner-and-sharing?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Offboarding checklist for Jira admins](https://moy-apps.com/blog/jira-user-left-company-offboarding-admin-checklist?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Use case: change one scheme in many projects](../use-cases/bulk-change-jira-schemes.md)

MOY Apps makes this app. Questions: [support portal](https://moy-apps.atlassian.net/servicedesk/customer/portal/2). Need something the app does not do? We also build [custom Atlassian apps](../services/custom-development.md). Atlassian, Jira and Confluence are trademarks of Atlassian.
