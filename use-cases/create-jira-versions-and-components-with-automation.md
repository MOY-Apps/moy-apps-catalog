# Create Jira components and versions with automation rules

Every two weeks someone creates the next release by hand. Or a request "New customer project" ends with a person adding the same components. People ask in the Atlassian Community: "Can Automation Rules create project components?"

## Without an app

Jira Automation has the action **Create a version**, and Atlassian documents a rule that copies a version to another project ([how to copy a version](https://support.atlassian.com/jira/kb/how-to-copy-a-version-from-a-project-to-another-project/)). Atlassian documents no built-in action for components.

## With Components, Versions & Releases Manager

The app adds three actions to Jira Automation:

| Action | What it does |
| --- | --- |
| **CVMFJ: Create or Update Component** | Creates the component, or updates the one with the same name in the project |
| **CVMFJ: Create or Update Version** | Creates or updates a version: name, description, start date, release date, released flag |
| **CVMFJ: Apply Template to Project** | Applies a template. Enable **Update Existing Items** to update items that exist |

Build a rule that creates a release two weeks ahead:

1. Open **Project settings > Automation** and create a rule. Choose a trigger that fits, for example **Issue transitioned**.
2. Add the action **CVMFJ: Create or Update Version**.
3. Fill the fields. All of them accept smart values:

| Field | Value |
| --- | --- |
| Project key | `{{issue.fields.project.key}}` |
| Version name | `Release {{now.plusDays(14).format("yyyy-MM-dd")}}` |
| Release date | `{{now.plusDays(14)}}` |

4. Save and switch the rule on.

The rule's connection user needs the Jira permission *Administer projects* in the target project. If a rule fails on a CVMFJ action, open the rule's audit log. The usual causes are a missing permission and a wrong project key.

## Tips

- Run a rule once and check the **Releases** tab before you schedule it.
- **CVMFJ: Create or Update Component** updates the component with the same name instead of creating a second one.
- A rule that runs on an issue, for example a "New customer project" request, can use **CVMFJ: Apply Template to Project**. Choose the template from the list in the action and take the project key from a field with a smart value.

## Read more

- [Components, Versions & Releases Manager: features and use cases](../apps/component-version-manager.md)
- [Give every new project the same components and versions](standard-components-and-versions-for-new-jira-projects.md)

MOY Apps makes this app.
