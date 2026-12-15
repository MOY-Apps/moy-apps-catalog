# Let teams manage components without admin rights

A product team wants to add a component. In Jira, this needs the permission to administer the whole project, so they write a ticket to the Jira admin.

## Without an app

Make the team lead a project admin and accept that they can also change roles and settings. For versions, Jira has the separate permission **Manage versions**. For components, it has none.

## With Components, Versions & Releases Manager

1. Open **Project settings > Permissions** and grant **Manage Components** to a role.
2. Add the team lead to this role.
3. The lead opens **Apps > Manage Components/Releases** and creates, changes and deletes components.
4. Use a template when several projects need the same list.

## Tips

- Give every component a lead, so new issues reach a person.
- Agree on names: "Billing", not "billing-module-new".
- Once a year, remove components that no issue has used.

## Read more

- [Components, Versions & Releases Manager: features and use cases](../apps/component-version-manager.md)

MOY Apps makes this app.
