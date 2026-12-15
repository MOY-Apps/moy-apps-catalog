# Universal Properties Editor for Jira

Jira stores hidden data in entity properties, and it has no screen for them. This app shows the properties of users, issues, projects, issue types, comments and boards, and lets you create, change and delete them.

| | |
| --- | --- |
| Works with | Jira Cloud. Board properties need Jira Software |
| Languages | English |
| Install | [Atlassian Marketplace](https://marketplace.atlassian.com/apps/1238014) |
| Product page | [moy-apps.com](https://moy-apps.com/apps/upej?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog) |
| User guide | [Documentation](https://moy-apps.atlassian.net/wiki/spaces/Info/pages/85983234) |

## Who it is for

- Jira admins who use entity properties in automation rules
- Developers of Forge and Connect apps
- Consultants who look after several Jira sites
- Teams that clean up after an app was removed

## Problems it solves

- An automation rule stores a value in a property, and nobody can see it.
- To correct one value, you need an API token and a script.
- An app was uninstalled, and its data is still on the project.

## What it does

- Six property types: user, issue, project, issue type, comment and board, each on its own tab.
- Load all properties of one object, or read a single key.
- Create, change and delete values in a JSON editor with hints.

## Use cases

### Debug a rule that stores data

Open the app under **Settings > Apps**, choose the **Issue properties** tab, enter the work item key and click **Load properties**. You see every property of the work item, whether the rule wrote its value, and whether it is a number or text. Edit the value to test a case, for example to backdate a date. Step by step: [store a value on a work item for automation](../use-cases/store-a-value-on-a-jira-work-item-for-automation.md).

![UPEJ Issue properties tab with the work item key ATLASSIAN-2599, a Load properties button and a table with the keys checklist and pause_start and Edit and Delete buttons](../images/upej/upej-issue-properties.png)
*All properties of one work item, with Edit and Delete.*

### Store a value on a work item for a rule

In a Jira Automation rule, add the action **Set entity property**, choose **Issue** as the entity type, enter a key such as `pause_start` and a value such as `{{time}}`. The value is invisible on screens and in exports, and another rule reads it with `{{issue.properties.pause_start}}`. UPEJ shows you what was written.

![Jira Automation rule that starts when a work item moves to Blocked and sets the entity property pause_start to a time variable](../images/upej/upej-rule1-set-property.png)
*A rule writes the key pause_start when a work item is blocked.*

### Shift a deadline by the time a work item was blocked

Two rules do it: the first stores the start of the pause in `pause_start` when the work item enters Blocked, the second moves the planned end date forward by business days when it leaves. UPEJ lets you check and backdate `pause_start` while you test. Rules and formula: [shift deadlines by blocked time](../use-cases/shift-jira-deadlines-by-blocked-time.md).

![Jira Automation rule that creates a variable with a business-day formula and edits the Planned end date](../images/upej/upej-rule2-formula.png)
*Rule 2 computes the shift and edits the planned end date.*

### Correct one wrong value

Load the work item, click **Edit** next to the key, change the JSON and save. Load again to check the result. No API token and no script are needed.

### Switch a project flag

Open the **Project properties** tab, load the project by its key, set the key to `true` and save. Rules and apps that read the flag use the new value.

### Remove a leftover key

Load the project, find a key that no longer belongs to anything you use and click **Delete**. Check first who reads the key: a rule or an app that still needs it will stop working.

## When Jira is enough

- Writing a property from a rule: Automation has the action **Set entity property**.
- Changing thousands of issues: the Jira REST API has a bulk operation. This app works on one object at a time.

## FAQ

**What is an entity property?**
A key and a JSON value that Jira stores on an issue, project, user or other object. Apps and automation rules use them.

**Can I search for properties with JQL?**
Only if an app has registered the property for search.

**Can I change many issues at once?**
No. The app works on one object at a time.

## Related guides

- [Shift a deadline by the time an issue was blocked](https://moy-apps.com/blog/how-to-shift-deadlines-by-blocked-time-jira?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Use case: store a value on a work item for automation](../use-cases/store-a-value-on-a-jira-work-item-for-automation.md)
- [Use case: shift deadlines by blocked time](../use-cases/shift-jira-deadlines-by-blocked-time.md)
- [Product page](https://moy-apps.com/apps/upej?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app. Questions: [support portal](https://moy-apps.atlassian.net/servicedesk/customer/portal/2). Need something the app does not do? We also build [custom Atlassian apps](../services/custom-development.md). Atlassian, Jira and Confluence are trademarks of Atlassian.
