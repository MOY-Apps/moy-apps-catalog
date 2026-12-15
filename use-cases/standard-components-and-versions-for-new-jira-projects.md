# Give every new Jira project the same components and versions

An agency or a product company starts a new Jira project every few weeks. Each one needs the same components (Backend, Frontend, Billing) and the same first versions. Someone types them in again, and the spelling differs from project to project.

## Without an app

Jira has no copy function for components. Atlassian lists "copy/paste components between projects" as a request in "Gathering Interest" with more than 300 votes ([JRACLOUD-8081](https://jira.atlassian.com/browse/JRACLOUD-8081)). People enter each component by hand or script the REST API. For versions, Atlassian documents an [automation rule](https://support.atlassian.com/jira/kb/how-to-copy-a-version-from-a-project-to-another-project/) that copies a new version to another project.

## With Components, Versions & Releases Manager

1. Open **Apps > Component & Version Templates** and click **Create Template**.
2. Enter a name and a description. Choose the type: **Components only**, **Versions only** or **Combined**.
3. Fill in the table. Components have name, description, lead and default assignee. Versions have name, description and status.
4. Click **Create Template**. A Jira administrator can mark it **Official**, which pins it to the top of the list.
5. In the new project open **Apps > Manage Components/Releases** and click **Apply Template** on the **Components** or **Releases** tab.
6. Pick the template and read the preview: it lists what will be created and what already exists.
7. Tick **Update existing** only if existing items should get the description, lead and default assignee (or status) from the template. Empty template values never overwrite anything.
8. Click **Apply Template**.

If a lead from the template is not a member of the target project, the component is created without a lead and the result shows a warning.

## Tips

- Keep one **Combined** template per kind of project, for example "Customer project" and "Internal tool".
- Use **Clone** to make a variant of a template you can see.
- Add co-editors so that the template does not depend on one person. The owner or a Jira administrator can transfer it.
- Under **Settings** on the templates page, a Jira administrator limits who may create templates: **Everyone**, **Jira administrators only** or **Selected groups**.
- The documentation describes no export of existing components into a template, so the rows of a template are filled in by hand.

## Read more

- [Components, Versions & Releases Manager: features and use cases](../apps/component-version-manager.md)
- [Create components and versions with automation](create-jira-versions-and-components-with-automation.md)

MOY Apps makes this app.
