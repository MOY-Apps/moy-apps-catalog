# Find duplicate Jira automation rules

Someone copies a rule to try a change and leaves both switched on. Someone else builds the same rule again because they never found the first one. Work items get two comments, and each copy uses steps for one result.

## Without an app

1. Export all rules from the global automation page as one JSON file.
2. Search the file for "Copy of".
3. List the enabled rules by trigger and project. Rules that share both are candidates, whatever their names.
4. Open each pair and compare conditions and actions.

For a few dozen rules this works.

## With Automation Map

1. Load the export into **Automation Map** and pick a project.
2. Look for the dotted clone line. It joins a "Copy of" rule to its original. A finding on the rule card tells you when the copy is enabled and the original is off.
3. Look for orange dashed lines. They join rules that react to the same event. The **Findings** tab lists them and notes that Jira does not guarantee their execution order.
4. On the Advanced edition, open **Audit** for the lists **Duplicate rules** and **Rules on one event that could be one rule**.
5. Before you switch one off, read **Before you disable this rule** on the **Overview** tab and the **Links** tab.
6. Keep the rule with the right logic, switch off the others in Jira and delete them later.

![A demo Copy of rule, switched on, linked by a dotted clone line to its switched-off original, with a finding that the clone is enabled](../images/automation-map/19-clones-and-throwaway.png)
*Demo data: the copy runs while the original is off.*

## Tips

- Keep the rule with the right logic, not the oldest one.
- Near-identical names can hide one condition that differs. Compare trigger filters, projects, conditions and actions.
- A switched-off copy uses no steps, but it confuses the next admin. Remove it after a month.

## Read more

- [Automation Map: features and use cases](../apps/automation-map.md)
- [Find duplicate Jira automation rules (guide)](https://moy-apps.com/blog/duplicate-jira-automation-rules?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Find unused automation rules](https://moy-apps.com/blog/unused-jira-automation-rules?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Understand Jira automation rules you did not write](understand-jira-automation-rules.md)

MOY Apps makes this app.
