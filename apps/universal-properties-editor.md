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

- Six property types: user, issue, project, issue type, comment and board.
- Load all properties of one object, or read a single key.
- Create, change and delete values in a JSON editor with hints.

## Use cases

### Debug a rule that stores data

Open the app, choose **Issue** as the property type, enter the issue key and click **Load**. You see whether the rule wrote the value, and whether it is text or a number.

### Correct one wrong value

Load the issue, edit the JSON, save and load again to check.

### Switch a project flag

Load the project, set the key to `true` and save. Rules and apps that read the flag use the new value.

### Remove data of an old app

Load the project, find the key and delete it.

## Ready to use

**Values you can paste.** The value has to be valid JSON.

| Use | Key | Value |
| --- | --- | --- |
| Flag for a project | `featureRollout` | `true` |
| Counter | `reopenCount` | `3` |
| Start of a pause | `pause_start` | `"2026-12-15T09:00:00Z"` |
| Several values | `customerInfo` | `{"tier": "gold", "region": "EU"}` |

**Read a property in an automation rule**

```
{{issue.properties.customerInfo.tier}}
```

Use keys without dots, such as `pause_start`. They are easier to read in smart values.

**Limits in Jira:** a value can have up to 32,768 bytes and a key up to 255 characters.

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
- [Product page](https://moy-apps.com/apps/upej?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app. Questions: [support portal](https://moy-apps.atlassian.net/servicedesk/customer/portal/2). Need something the app does not do? We also build [custom Atlassian apps](../services/custom-development.md). Atlassian, Jira and Confluence are trademarks of Atlassian.
