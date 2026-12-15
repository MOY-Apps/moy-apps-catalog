# Create asset audits automatically with a Jira Automation rule

Quarterly inventories slip because nobody remembers to open the next audit. The date passes and the count starts late.

## Without an app

A scheduled Jira Automation rule can create a reminder work item every quarter. Someone still has to build the list of devices, assign it and track what was counted.

## With Scannix

1. Create an audit with the scope you want and save it as a template.
2. In Jira automation, create a rule with the trigger **Scheduled**, for example every week or the first day of each quarter.
3. Add the action **Scannix: Create audit from template** and pick the template. The action can also resolve the scope and start the audit.
4. Fill in **Audit name**. It accepts smart values: `Monthly audit {{now.format("yyyy-MM")}}`. If a name already exists, a number such as (2) is added.
5. Optional: enter a **Scope AQL override** for this rule only. Leave it empty to use the scope of the template.
6. To start or close an audit by rule, use **Scannix: Set audit status** and choose the target status: **Start audit**, or the option that closes the audit. Start needs a resolved scope that is not empty. A closed audit cannot be restarted.

![Jira Automation rule with the action Scannix: Set audit status, an audit selected and the target status Start audit](../images/scannix/jira-automation-status.png)
*The action Set audit status starts or closes an audit.*

## Tips

- Test the rule with a small template first, for example ten devices.
- If a later step needs the new audit, use the smart value `{{audit.auditId}}` from the create step.
- Scheduled audits give you one dated record per cycle, which is useful when an auditor asks for the whole period.

## Read more

- [Scannix: features and use cases](../apps/scannix.md)
- [Collect asset inventory evidence for ISO 27001 or SOC 2](iso-27001-soc-2-asset-inventory-evidence.md)
- [How to run a physical asset audit in Jira](https://moy-apps.com/blog/how-to-run-physical-asset-audit-in-jira?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app.
