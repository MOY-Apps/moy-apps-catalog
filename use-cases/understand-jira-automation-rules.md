# Understand Jira automation rules you did not write

You take over a Jira site with 200 automation rules. Nobody knows which of them are still needed, which ones depend on each other, or who wrote them.

## Without an app

1. Export all rules from the global automation page as JSON.
2. Search the file for a field name or a project key.
3. Open the audit log of each rule and look at the last run.
4. Check **Allow flow trigger** in every rule that should react to another rule.

With a handful of rules this is fine. With hundreds, nobody sees how the rules hang together.

## With Automation Map

1. Load the export in **Apps > Automation Map**.
2. Choose a project. The counters above the map show live chains, conflict groups and recursions.
3. Click a rule. **Overview** gives the purpose and the cost of a run, **Logic** shows the trigger, conditions and actions as a readable tree, and **Links** shows what starts the rule and what it starts.
4. Open **Findings** for broken chains, racing rules, typed-in secrets and avoidable steps.
5. Click **Ask Rovo** or **Document this project**. The Automation Expert writes a summary and creates a Confluence page only after you say yes.

![Automation Map on demo data with the Automation Expert agent listing what stops working if one escalation rule is disabled](../images/automation-map/22-rovo-what-breaks.png)
*Demo data: the Automation Expert lists what breaks if a rule is disabled.*

## Tips

- Do not delete a rule on the first day. Switch it off and wait a month.
- Write the reason into the description of the rule.
- Start with rules that run on "Work item updated". They react to the most events.
- Ask the Automation Expert: "Which rules change the field Priority?" and "Are there two rules that do the same?"

## Read more

- [Automation Map: features and use cases](../apps/automation-map.md)
- [Why a rule does not start after another rule](jira-automation-rule-not-triggering.md)
- [Find duplicate Jira automation rules](find-duplicate-jira-automation-rules.md)
- [Document Jira automation rules](https://moy-apps.com/blog/document-jira-automation-rules?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Jira automation audit](https://moy-apps.com/blog/jira-automation-audit?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app.
