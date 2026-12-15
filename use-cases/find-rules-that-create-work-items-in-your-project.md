# Find which Jira automation rules create work items in your project

"Who keeps creating these tickets in our backlog?" Nobody on the team did it. A rule did, and it lives in another project, written by another team.

## Without an app

Jira's rule list is scoped by where a rule lives. Open the automation settings of project B and you see the rules owned by project B. A rule owned by project A that creates work items in B does not appear there, unless its scope includes B.

What you can do:

1. Ask the teams around you.
2. Export all rules as JSON and search the file for the project key and the create action. Atlassian publishes a [Python script](https://support.atlassian.com/jira/kb/find-what-automation-rules-contain-certain-values-ie-custom-fields-using-python/) that searches the export for values.

## With Automation Map

1. Export the rules and load the file in **Apps > Automation Map**.
2. Pick your project. Rules from other projects that create work items in it hang off its green node.
3. Click the node. The list names each rule and links to its card and to the rule in Jira.
4. To see everything that crosses between two teams, choose the second project under **+ links with another project...**.
5. Switched-off rules have a dashed border, so you see which copies are still active.
6. Talk to the owning team, then change or disable the rule in Jira.

![Automation Map on demo data: four rules from one project create work items in the PMO project, two of them switched off](../images/automation-map/18-creates-in-other-space.png)
*Demo data: four rules create work items in PMO.*

## Tips

- The map lists rules that create work items elsewhere. Field edits and transitions that reach into another project are not listed. Ask the Automation Expert "who touches this field" for those.
- Use **Copy link** to send the exact view to the other team.
- Check the receiving project too: its own rules may react to the new work items.

## Read more

- [Automation Map: features and use cases](../apps/automation-map.md)
- [Jira automation across projects (guide)](https://moy-apps.com/blog/jira-automation-cross-project?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Find duplicate Jira automation rules](find-duplicate-jira-automation-rules.md)

MOY Apps makes this app.
