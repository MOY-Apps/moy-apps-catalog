# Components, Versions & Releases Manager for Jira

This app lets team leads and release managers maintain components and versions without the permission to administer the whole project. It also has templates, CSV import, bulk changes and Jira Automation actions.

| | |
| --- | --- |
| Works with | Jira Cloud, including Jira Service Management projects |
| Install | [Atlassian Marketplace](https://marketplace.atlassian.com/apps/3076673300) |
| Product page | [moy-apps.com](https://moy-apps.com/apps/cvmfj?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog) |
| User guide | [Documentation](https://moy-apps.atlassian.net/wiki/spaces/Info/pages/120750092) |

## Who it is for

- Software companies with many Jira projects and one admin team
- Product teams where the component owner is not a Jira admin
- Release managers who keep the same versions in several projects
- Agencies that start every customer project with the same components

## Problems it solves

- To add a component, a person needs project admin rights, which also cover roles and settings.
- Every new project needs the same components and versions typed in again.
- Deleting a component leaves issues that have to be moved.
- Changing a component lead means opening each component.

## What it does

- **Two permissions:** **Manage Components** and **Manage Releases**, granted in the permission scheme.
- **Components:** table with issue counts, create, edit, delete with move, CSV import, bulk change of leads.
- **Releases:** versions with dates and status, bulk archive, unarchive and delete.
- **Templates:** components, versions or both. Apply them to a project with a preview.
- **Automation actions:** create or update a component or version, or apply a template from a rule.

## Use cases

### Let a team lead maintain components

In **Project settings > Permissions**, grant **Manage Components** to a role. The lead opens **Apps > Manage Components/Releases** and works there. Nothing else in the project settings opens up.

### Start every project with the same components

Create a template under **Component & Version Templates**. In the new project choose **Apply Template**, check the preview and confirm. Components that already exist are kept.

### Import a long component list

Choose **Import CSV**, select the file, check the preview and confirm.

### Create the next release from a rule

Add the action **CVMFJ: Create or Update Version** to a rule and take the project key and the date from smart values.

## Ready to use

**CSV file for the import.** Only `name` is required. `assigneeType` is `PROJECT_DEFAULT`, `COMPONENT_LEAD`, `PROJECT_LEAD` or `UNASSIGNED`.

```
name,description,leadAccountId,assigneeType
Backend,Server and API,,PROJECT_DEFAULT
Mobile app,iOS and Android,,UNASSIGNED
Billing,Invoices and payments,,PROJECT_DEFAULT
```

**Values for a two-week release rule**

| Field | Smart value |
| --- | --- |
| Project key | `{{issue.fields.project.key}}` |
| Version name | `Release {{now.plusDays(14).format("yyyy-MM-dd")}}` |
| Release date | `{{now.plusDays(14)}}` |

**Starter components for a software project:** Backend, Frontend, Mobile, API, Billing, Infrastructure, Documentation.

## When Jira is enough

- You only want to delegate versions. Jira has its own [Manage versions permission](https://community.atlassian.com/forums/Jira-articles/Announcing-new-permission-for-Version-management-Releases-in/ba-p/3102212). Components have no such permission.
- A few components that the project admin maintains. Jira's own page is enough.

## FAQ

**Can a user manage components but not versions?**
Yes. The two permissions are independent.

**What happens to issues when I delete a component?**
You choose: move them to another component or leave them without one.

**Does it work in Jira Service Management projects?**
Yes, the user guide covers Jira and Jira Service Management projects.

## Related guides

- [Use case: let teams manage components](../use-cases/manage-components-without-admin.md)
- [Product page](https://moy-apps.com/apps/cvmfj?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app. Questions: [support portal](https://moy-apps.atlassian.net/servicedesk/customer/portal/2). Need something the app does not do? We also build [custom Atlassian apps](../services/custom-development.md). Atlassian, Jira and Confluence are trademarks of Atlassian.
