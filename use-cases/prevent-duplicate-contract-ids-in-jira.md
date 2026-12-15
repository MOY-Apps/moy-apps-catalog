# Prevent duplicate contract IDs or serial numbers in Jira

Two work items carry the same contract ID. Nobody notices until finance asks which one is real.

## Without an app

Jira has no field that refuses a value another work item already has. Teams search by hand before saving, or let an automation rule comment on duplicates afterwards. If the number is an Assets object, the attribute setting **Unique values** does the job natively ([Atlassian](https://support.atlassian.com/jira-service-management-cloud/docs/verify-attribute-values-to-be-unique)).

## With RegEx Custom Fields

1. Create a custom field of the type **Unique Value Field**, for example "Contract ID".
2. Open **Contexts and default values > Edit custom field config**.
3. Choose the **Scope**: **In the issue's project**, **On the whole site** or **Among issues matching a JQL query**.
4. Optional: add a **Format** and an error message so the value also has to look right, for example `^(HR|IT|FIN|LEG)-20[0-9]{2}-[0-9]{3}$` and "Use department, year and number, for example LEG-2026-014".
5. Click **Save** and add the field to your screens.

When someone enters a value that is taken, the field refuses it and names the work item that holds it, if the person may see that work item. Upper and lower case and spaces at the start or end do not make a value new.

![Contract ID field on a Jira work item with the message that the value is already used in SHOP-15](../images/regex-custom-fields/regex-autumn26-unique-duplicate.png)
*The message names the work item that already has the value.*

## Tips

- The check runs when a person enters the value in Jira or in the portal. Values from REST, automation, CSV import and bulk edit are not checked.
- Use a JQL scope, for example one project type or only open work items, if old duplicates are allowed to stay.
- JQL on the field supports `=`, `!=`, `in`, `not in` and `is EMPTY`, not `~`.

## Read more

- [RegEx Custom Fields: features and use cases](../apps/regex-custom-fields.md)
- [Check the format of a Jira field](validate-jira-field-format.md)
- [Regex patterns for Jira](https://github.com/MOY-Apps/jira-regex-patterns)
- [What is new in RegEx Custom Fields, autumn 2026](https://moy-apps.com/blog/regex-custom-fields-release-notes-autumn-2026?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app.
