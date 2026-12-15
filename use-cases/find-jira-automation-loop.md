# Find a Jira automation loop

One rule edits a work item, a second rule reacts and edits it back, and the first starts again. You see a history full of flip-flopping fields or a stack of identical comments. Jira stops a chain after 10 triggerings ([Atlassian limits](https://support.atlassian.com/cloud-automation/docs/automation-service-limits/)), but the steps before that are used.

## Without an app

1. Open the audit log and look for runs with the status `LOOP`.
2. Open the rules that touched that work item.
3. Note what each rule changes, what it triggers on and whether **Allow flow trigger** is on.

This finds loops that already happened.

## With Automation Map

1. Load the export of your rules and open the map.
2. Read the **Recursion** counter above the map. It counts rules that trigger themselves and rings that run through several rules.
3. Choose **recursion** in the **Any link** filter to show only those rules.
4. Click a rule and open **Links**. You read what sets it off and what it sets off, with each chain marked alive or blocked.
5. In Jira, either switch off **Allow flow trigger** in one rule of the ring, or give the rule a guard.

A recursion on the map means a loop is possible, not that it happened.

![Diagram of two rules, A and B, that edit the same work item ten times until Jira stops the chain and marks it LOOP](../images/automation-map/automap-loop.png)
*Two rules edit each other's work until Jira stops at 10.*

## Tips

- Before you switch off **Allow flow trigger**, check the **Links** tab: another rule may depend on that hand-off.
- A guard can be a condition that acts only if the field does not hold the target value yet.
- Narrow the trigger. "Field value changed" for one field catches fewer events than "Work item updated".

## Read more

- [Automation Map: features and use cases](../apps/automation-map.md)
- [Find and stop an automation loop (guide)](https://moy-apps.com/blog/jira-automation-loop?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [The issue updated trigger](https://moy-apps.com/blog/jira-automation-issue-updated-trigger?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Why a rule does not start after another rule](jira-automation-rule-not-triggering.md)

MOY Apps makes this app.
