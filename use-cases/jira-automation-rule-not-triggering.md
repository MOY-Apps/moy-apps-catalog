# Why a Jira automation rule does not start after another rule

Rule A moves a request to "Escalated". Rule B should page the on-call engineer on that status change, and nothing happens. There is no error and no failed run, because rule B was never started.

## Without an app

1. Open rule B in Jira and check **Allow flow trigger** (earlier **Allow rule trigger**) in its settings. A rule ignores changes made by other rules unless this setting is on, and it is off by default ([Atlassian explains it](https://support.atlassian.com/automation/kb/rules-dont-get-triggered-if-the-trigger-came-from-another-rule/)).
2. Open the audit log of rule B. It shows nothing for the missing run.
3. Repeat for every pair of rules you suspect.

This is enough when you already know which two rules are involved.

## With Automation Map

1. In Jira, open **Jira settings > System > Automation flows**, then **More actions (...) > Export flows**.
2. In **Apps > Automation Map**, load the file on the **Data** tab.
3. Open rule A and read its **Links** tab. Chains that fire and chains that cannot are listed separately, and each blocked chain names the receiving rule and the switch.
4. Press **Confirm** on the links you built on purpose and **Dismiss** on the rest. The verdict stays until the trigger, conditions or actions of either rule change.
5. Switch on **Allow flow trigger** in rule B in Jira. The app never changes a rule.

![The Links tab of a demo rule with two chains that fire and four blocked chains, each naming the Allow rule trigger switch on the receiving rule](../images/automation-map/15-rule-links.png)
*Demo data: two chains fire, four cannot.*

## Tips

- Switch the setting on only where a chain is wanted. With a broad trigger such as "Work item updated", it is also how [loops](find-jira-automation-loop.md) start.
- Test with one work item after the change and read the audit log of rule B.
- The map shows what the configuration allows. It does not show whether a rule ran.

## Read more

- [Automation Map: features and use cases](../apps/automation-map.md)
- [Why a Jira automation rule stopped working](https://moy-apps.com/blog/why-jira-automation-rule-stopped-working?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Jira automation rule dependencies](https://moy-apps.com/blog/jira-automation-rule-dependencies?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app.
