# Understand Jira automation rules you did not write

You take over a Jira site with 200 automation rules. Nobody knows which of them are still needed.

## Without an app

1. Export all rules from the global automation page as JSON.
2. Search the file for a field name or a project key.
3. Open the audit log of each rule and look at the last run.
4. Check **Allow flow trigger** in every rule that should react to another rule.

## With Automation Map

1. Load the export into **Automation Map**.
2. Choose a project and look at the map.
3. Click a rule to see what it starts and what starts it.
4. Open the findings for broken chains, duplicates and typed-in secrets.
5. Ask the Automation Expert to document the project.

## Tips

- Do not delete a rule on the first day. Switch it off and wait a month.
- Write the reason into the description of the rule.
- Start with rules that run on "Issue updated". They run most often.

## Read more

- [Automation Map: features and use cases](../apps/automation-map.md)
- [Document Jira automation rules](https://moy-apps.com/blog/document-jira-automation-rules?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Find duplicate automation rules](https://moy-apps.com/blog/duplicate-jira-automation-rules?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Jira automation audit](https://moy-apps.com/blog/jira-automation-audit?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app.
