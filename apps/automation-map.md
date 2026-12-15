# Automation Map for Jira

Automation Map draws a map of your Jira automation rules: which rule starts which, where a chain is broken, and where two rules react to the same event. It also shows how many steps a run of each rule uses and where you can save some.

| | |
| --- | --- |
| Works with | Jira Cloud, including Jira Service Management |
| Install | [Atlassian Marketplace](https://marketplace.atlassian.com/apps/503651487) |
| Product page | [moy-apps.com](https://moy-apps.com/apps/automation?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog) |
| User guide | [Documentation](https://moy-apps.atlassian.net/wiki/spaces/Info/pages/383352833) |

## Who it is for

- Companies with hundreds of automation rules written by different people
- Jira admins who watch the usage of their automation plan
- IT teams that inherited rules without documentation
- Consultants who review a customer's Jira

## Problems it solves

- Nobody knows what breaks if a rule is switched off.
- Rule A changes a status, rule B should react, and nothing happens.
- A ticket gets the same comment twice.
- Automation usage goes up, and no one can say which rule is responsible.
- A token or password was typed into a rule years ago.

## What it does

- **Map:** chains, direct calls, conflicts, loops and rules that write into other projects.
- **Rule card:** overview, logic, findings and links of one rule, with the cost of a run.
- **Findings:** typed-in secrets, broken chains, unused and duplicate rules, avoidable steps.
- **Automation Expert:** a Rovo agent that answers questions about your rules and writes documentation.
- **Advanced edition:** audit page for the whole site, usage and automatic updates from your own job.
- The app reads an export of your rules and never changes a rule.

## Use cases

### Check a rule before you switch it off

Open the project in **Automation Map**, click the rule and open **Links**. You see every rule that it starts, and whether the connection works.

### Find out why a rule never starts

Open the rule and look for a possible chain. Very often **Allow flow trigger** (earlier **Allow rule trigger**) is switched off in the second rule.

### Find the source of a double comment

Look for an orange dashed line between two rules. Both react to the same event. Merge them or add a condition.

### Use fewer automation steps

Look for the green **save** labels on the map. The rule card shows which step you can avoid.

## Ready to use

**How to start in five minutes**

1. In Jira, open the global automation page and export all rules as one JSON file.
2. Open **Apps > Automation Map** and load the file.
3. Choose a project and look at broken chains and trigger conflicts first.

**Questions for the Automation Expert**

- What breaks if I switch off this rule?
- Which rules change the field Priority?
- Are there two rules that do the same?
- Which rules write into another project?
- Document all rules of this project for a new admin.

**Rule hygiene checklist**

1. Give every rule a name that says trigger and result: "Bug created: assign to component lead".
2. Put the condition before the expensive action.
3. Replace "Issue updated" with "Field value changed" where you can.
4. Switch on **Allow flow trigger** only where a chain is wanted.
5. Use hidden values for tokens in web requests.
6. Switch off rules that have not run for six months, then delete them.

## When Jira is enough

- You have a handful of rules. Open them one by one.
- You want to know why one run failed. The audit log in Jira shows it.
- You need the total usage. Jira's **Usage** page lists the flows with the most steps.

## FAQ

**Does the app change my rules?**
No. It shows what to change, and you do it in Jira.

**How do the rules get into the app?**
You upload the export file. In the Advanced edition your own job can send it automatically.

**Do I need Rovo?**
Only for the Automation Expert. The map and the findings work without it.

## Related guides

- [Jira automation rule dependencies](https://moy-apps.com/blog/jira-automation-rule-dependencies?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Why a Jira automation rule stopped working](https://moy-apps.com/blog/why-jira-automation-rule-stopped-working?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Find and stop an automation loop](https://moy-apps.com/blog/jira-automation-loop?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [High automation usage: find the rules](https://moy-apps.com/blog/jira-automation-high-usage?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Find unused automation rules](https://moy-apps.com/blog/unused-jira-automation-rules?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Use case: understand automation rules you did not write](../use-cases/understand-jira-automation-rules.md)

MOY Apps makes this app. Questions: [support portal](https://moy-apps.atlassian.net/servicedesk/customer/portal/2). Need something the app does not do? We also build [custom Atlassian apps](../services/custom-development.md). Atlassian, Jira and Confluence are trademarks of Atlassian.
