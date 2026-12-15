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

In **Project settings > Permissions**, grant **Manage Components** to a project role and add the lead to it. The lead opens **Apps > Manage Components/Releases**, where the badge reads CAN MANAGE, and uses **Create Component**, **Edit** and **Delete**. Nothing else in the project settings opens up. Step by step: [let teams manage components](../use-cases/manage-components-without-admin.md).

### Start every project with the same components and versions

Open **Apps > Component & Version Templates**, click **Create Template** and choose **Components only**, **Versions only** or **Combined**. In a new project open **Apps > Manage Components/Releases**, click **Apply Template**, read the preview (what will be created and what already exists) and confirm. Existing items are kept unless you tick **Update existing**. Details: [standard components and versions for new projects](../use-cases/standard-components-and-versions-for-new-jira-projects.md).

### Import a long component list

Click **Import CSV** on the **Components** tab, choose the file, check the preview and confirm. Only `name` is required, so a spreadsheet with one column is enough. See [import components from a CSV file](../use-cases/import-jira-components-from-csv.md).

### Change the lead when someone leaves

On the **Components** tab tick the components, click **Edit leads** and pick the new lead. Choose *Keep existing* if each component should keep its own default assignee. One change covers all ticked rows in that project.

### Clean up old components and versions

Tick the rows and use **Delete** on the **Components** tab, or **Archive** and **Delete** on the **Releases** tab. Items that still have issues are skipped, and the dialog lists them with a link to the issues. For one of those, use **Delete** in its row and choose **Move issues to another component** or **Do not move**. To find issues left without a component afterwards, run `project = ABC AND component IS EMPTY`.

### Create the next release from a rule

Add the action **CVMFJ: Create or Update Version** to a Jira Automation rule and fill the fields with smart values. The same works for components and for templates. Values and rule layout: [create components and versions with automation](../use-cases/create-jira-versions-and-components-with-automation.md).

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

**JQL for the clean-up**

```
project = ABC AND component IS EMPTY
project = ABC AND component = "Billing"
project = ABC AND fixVersion IS EMPTY AND resolution = Unresolved
```

Replace `ABC` with your project key. The first query finds issues that lost their component after **Do not move**.

**Starter components for a software project:** Backend, Frontend, Mobile, API, Billing, Infrastructure, Documentation.

## When Jira is enough

- You only want to delegate versions. Jira has its own [Manage versions permission](https://community.atlassian.com/forums/Jira-articles/Announcing-new-permission-for-Version-management-Releases-in/ba-p/3102212). Components have no such permission.
- A few components that the project admin maintains. Jira's own page is enough.
- You only copy versions between projects. Atlassian documents an [automation rule](https://support.atlassian.com/jira/kb/how-to-copy-a-version-from-a-project-to-another-project/) with **Version created** and **Create a version**.

## FAQ

**Can a user manage components but not versions?**
Yes. The two permissions are independent.

**What happens to issues when I delete a component?**
You choose: move them to another component or leave them without one.

**Why can I only see a read-only page?**
The **Manage Components** or **Manage Releases** permission is not granted to you in the project's permission scheme. Templates, bulk actions and CSV import also need version 3.0, which a Jira administrator approves once in **Manage apps**.

**Why did a bulk delete skip some components?**
Components and versions that still have issues are never deleted in bulk. Delete them one by one and choose where the issues go.

**Does it work in Jira Service Management projects?**
Yes, the user guide covers Jira and Jira Service Management projects.

## Related guides

- [Let teams manage components without admin rights](../use-cases/manage-components-without-admin.md)
- [Standard components and versions for every new Jira project](../use-cases/standard-components-and-versions-for-new-jira-projects.md)
- [Import Jira components from a CSV file](../use-cases/import-jira-components-from-csv.md)
- [Create Jira components and versions with automation](../use-cases/create-jira-versions-and-components-with-automation.md)
- [Product page](https://moy-apps.com/apps/cvmfj?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app. Questions: [support portal](https://moy-apps.atlassian.net/servicedesk/customer/portal/2). Need something the app does not do? We also build [custom Atlassian apps](../services/custom-development.md). Atlassian, Jira and Confluence are trademarks of Atlassian.
