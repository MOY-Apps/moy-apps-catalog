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

Open **Apps > Automation Map**, pick the project, click the rule and open **Links**. The tab lists the rules that start this one and the rules it starts, and marks each chain alive or blocked. You can also ask the Automation Expert: "What breaks if I disable this rule?"

![The Links tab of a demo rule in Automation Map, listing incoming and outgoing live chains and a blocked chain next to the map](../images/automation-map/20-rule-links-in-out.png)
*Demo data: what starts this rule and what it starts.*

### Find out why a rule never starts

Rule A moves a request to a new status, rule B should react, and nothing happens. Open the **Links** tab of rule A. Blocked chains name the receiving rule and the reason: **Allow flow trigger** (earlier **Allow rule trigger**) is off in that rule. Use **Confirm** for hand-offs you built on purpose and **Dismiss** for the rest, then switch the setting on in Jira.

![The Links tab of a demo rule with two chains that fire and four blocked chains, each naming the Allow rule trigger switch on the receiving rule](../images/automation-map/15-rule-links.png)
*Demo data: two chains fire, four cannot.*

### Find the source of a double comment

When two rules react to the same event, Jira does not guarantee which one runs first. On the map these rules are joined by orange dashed lines, and the **Findings** tab of a rule lists every rule on the same trigger. Compare the **Logic** tab of both, then merge them or add a condition in Jira.

![Example of three duplicate rules reacting to one created work item: three runs paid for one result](../images/automation-map/automap-duplicates.png)
*Three rules on one event: three runs for one result.*

### Use fewer automation steps

Look for the green **save** labels on the map. Open the rule card, then **Overview**: **Cost of a run** shows the shortest and the dearest run, and the findings list the steps you can avoid, such as a condition placed after an action. Make the change in Jira and load the rules again.

![Automation Map canvas on demo data, with rules as cards showing steps per run, green save labels and lines between rules](../images/automation-map/17-map-canvas.png)
*Demo data: steps per run and save labels on each rule.*

### Find credentials typed into rules

A token in the header of **Send web request** shows up as a finding on the rule card in every edition. The Advanced edition adds the **Audit** page: rules that hold credentials, with a text for a security ticket. Rotate the secret first, then enter the new value with **Hidden** ticked.

![The Audit page on demo data with one rule holding credentials, 116 events with racing rules and 12 loops or self-triggers](../images/automation-map/27-audit.png)
*Demo data: one rule holds a credential.*

### See which rules create work items in your project

Pick your project on the map. Rules from other projects that create work items in it hang off its green node, and a click on the node lists them. **+ links with another project...** shows only what crosses between two projects.

![Automation Map on demo data: four rules from one project create work items in the PMO project, two of them switched off](../images/automation-map/18-creates-in-other-space.png)
*Demo data: four rules create work items in PMO.*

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

The buttons **Ask Rovo** and **Document this project** on the map start the same agent. It creates a Confluence page only after you say yes.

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
- You want to know whether a rule ran yesterday. Automation Map reads the configuration, so the audit log is the place for that.

## FAQ

**Does the app change my rules?**
No. It shows what to change, and you do it in Jira.

**How do the rules get into the app?**
You upload the export file. In the Advanced edition your own job can send it automatically.

**Do I need Rovo?**
Only for the Automation Expert. The map and the findings work without it.

**What is different in the Advanced edition?**
It adds the site-wide **Audit** page with CSV exports, a way to send rules from your own job, and usage and run data (beta). The map, the rule card, the findings and the Automation Expert are in both editions.

## Related guides

- [Why a Jira automation rule does not start after another rule](../use-cases/jira-automation-rule-not-triggering.md)
- [Find duplicate Jira automation rules](../use-cases/find-duplicate-jira-automation-rules.md)
- [Find a Jira automation loop](../use-cases/find-jira-automation-loop.md)
- [Find which rules create work items in your project](../use-cases/find-rules-that-create-work-items-in-your-project.md)
- [Find Jira automation rules that waste steps](../use-cases/find-jira-automation-rules-that-waste-steps.md)
- [Use case: understand automation rules you did not write](../use-cases/understand-jira-automation-rules.md)
- [Jira automation rule dependencies](https://moy-apps.com/blog/jira-automation-rule-dependencies?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Why a Jira automation rule stopped working](https://moy-apps.com/blog/why-jira-automation-rule-stopped-working?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Find and stop an automation loop](https://moy-apps.com/blog/jira-automation-loop?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [High automation usage: find the rules](https://moy-apps.com/blog/jira-automation-high-usage?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Find unused automation rules](https://moy-apps.com/blog/unused-jira-automation-rules?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [API token in a Jira automation rule](https://moy-apps.com/blog/api-token-in-jira-automation-rule?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Jira automation across projects](https://moy-apps.com/blog/jira-automation-cross-project?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app. Questions: [support portal](https://moy-apps.atlassian.net/servicedesk/customer/portal/2). Need something the app does not do? We also build [custom Atlassian apps](../services/custom-development.md). Atlassian, Jira and Confluence are trademarks of Atlassian.
