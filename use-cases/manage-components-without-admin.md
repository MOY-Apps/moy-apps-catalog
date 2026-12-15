# Let teams manage components without admin rights

A product team wants to add a component. In Jira, this needs the permission to administer the whole project, so they write a ticket to the Jira admin. Searches such as "granular permission for components" and "right to create components without project admin" come up again and again in the Atlassian Community.

## Without an app

Make the team lead a project admin and accept that they can also change roles and settings. For versions, Jira has the separate permission **Manage versions (releases)**. For components, it has none: Atlassian lists the request as "Gathering Interest" ([JRACLOUD-43683](https://jira.atlassian.com/browse/JRACLOUD-43683)).

## With Components, Versions & Releases Manager

1. Open **Project settings > Permissions** and click **Actions > Edit permissions**.
2. Grant **Manage Components** to a project role, a group or single users. If the same people should handle versions, also grant **Manage Releases**. The two permissions are independent.
3. Add the team lead to this role.
4. The lead opens the project, then **Apps > Manage Components/Releases**. The badge at the top says CAN MANAGE. Without the permission it says READ ONLY and shows no buttons.
5. On the **Components** tab, the lead uses **Create Component**, **Edit** and **Delete**. A component has a name, a description, a lead and a default assignee (*Project Default*, *Component Lead*, *Project Lead* or *Unassigned*).
6. When a component is deleted and issues use it, the lead chooses **Move issues to another component** or **Do not move**.

If the page stays read-only after you grant the permission, check that you edited the permission scheme that this project really uses. A shared scheme changes every project on it.

## Tips

- Give every component a lead, so new issues reach a person.
- Agree on names: "Billing", not "billing-module-new".
- Once a year, remove components that no issue has used. The issue count in the table links to Jira search.
- Use a [template](standard-components-and-versions-for-new-jira-projects.md) when several projects need the same list.

## Read more

- [Components, Versions & Releases Manager: features and use cases](../apps/component-version-manager.md)
- [Import components from a CSV file](import-jira-components-from-csv.md)

MOY Apps makes this app.
