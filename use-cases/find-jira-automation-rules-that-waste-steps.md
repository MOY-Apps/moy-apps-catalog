# Find Jira automation rules that waste steps

Jira bills automation by the step from 3 December 2026. Your usage is higher than planned and you want to know which rule to change, and what to change in it.

## Without an app

1. Open the automation **Usage** view. It lists the flows that use the most steps ([how usage is calculated](https://support.atlassian.com/cloud-automation/docs/how-is-my-usage-calculated/)).
2. Open the top flows one by one and count the steps by hand.

Good to know: Log action, Create variable, Create lookup table, Re-fetch work item data and Lookup work items are not counted. Since 5 November 2026 a run that ends as "No actions performed" uses no steps.

Jira shows which flows are big. It does not show which step in a rule is avoidable.

## With Automation Map

1. Load the export of your rules.
2. On the map, look for green **save** labels. Each one shows how many steps per run a rule could lose.
3. Open the rule card, then **Overview**. **Cost of a run** shows the range from the shortest to the dearest run.
4. Open **Findings**. Each finding names a pattern, for example consecutive **Edit issue** actions that one edit could do, or three conditions in a row that one JQL condition could replace.
5. Press **Fix in Jira**, change the rule and load the rules again.
6. On the Advanced edition, the **Audit** page lists the rules by saving and exports to CSV.

![Automation Map canvas on demo data, with rules as cards showing steps per run, green save labels and lines between rules](../images/automation-map/17-map-canvas.png)
*Demo data: steps per run and save labels on each rule.*

## Tips

- Treat the numbers as an estimate. Compare them with the **Usage** view after a change.
- Put conditions that do not depend on an action above the first action.
- Start with rules on busy triggers such as created or updated. One step saved there beats five saved in a weekly rule.

## Read more

- [Automation Map: features and use cases](../apps/automation-map.md)
- [Eight patterns that waste automation steps](https://moy-apps.com/blog/jira-automation-wasted-steps?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [High automation usage: find the rules](https://moy-apps.com/blog/jira-automation-high-usage?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Jira automation billing from December 2026](https://moy-apps.com/blog/jira-automation-billing-december-2026?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app.
