# Store a value on a Jira work item for automation

A rule needs to remember something: when a pause started, how often a work item was reopened, whether a customer was notified. A visible custom field adds clutter to screens, exports and search for data no person needs.

## Without an app

Automation has the action **Set entity property**, so a rule can write a property. Jira has no screen that shows it. To check the value you call the REST API with a client such as Postman, which many company networks block, or you build a throwaway rule that logs the value ([Atlassian REST API](https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issue-properties/)).

## With UPEJ

1. In your rule, add **Set entity property**. Choose **Issue**, enter a key such as `reopenCount` or `pause_start` and a value. Use keys without dots.
2. Another rule reads the value with a smart value: `{{issue.properties.pause_start}}`.
3. To check what the rule wrote, open **Settings > Apps > Universal Properties Editor for Jira (UPEJ)** and the **Issue properties** tab.
4. Enter the work item key and click **Load properties**. The table lists each key and its value, with **Edit** and **Delete**.
5. Change a value to test the second rule, for example set a counter to `3`, then load again to confirm.

![UPEJ Issue properties tab for one work item with the keys checklist and pause_start, each with Edit and Delete buttons](../images/upej/upej-issue-properties.png)
*Every property of one work item, visible and editable.*

## Tips

- A value must be valid JSON: `3`, `true`, `"text"` or an object. A value can have up to 32,768 bytes.
- Store dates as numbers, for example `{{now.toDays}}`. A rule cannot reliably read back a date written as text.
- To change many work items at once, use the Jira REST API. UPEJ works on one work item at a time.

## Read more

- [Universal Properties Editor: features and use cases](../apps/universal-properties-editor.md)
- [Shift deadlines by the time a work item was blocked](shift-jira-deadlines-by-blocked-time.md)
- [Jira automation actions](https://support.atlassian.com/cloud-automation/docs/jira-automation-actions/)

MOY Apps makes this app.
