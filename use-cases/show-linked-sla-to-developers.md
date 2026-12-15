# Show the customer SLA on a linked Jira work item

A customer reports a bug in Jira Service Management. The fix is a work item in a software project. The developer does not see that a customer clock is running, because the SLA lives in the service project.

## Without an app

Link the request to the work item and tell the developer in the description or a comment. A common workaround is an automation rule that copies a target date into a field on the linked work item. That date does not follow the SLA when it pauses, and it carries no status.

## With Portal Suite

1. Open the settings of the service project: **Apps > Public SLA**.
2. In the row of the SLA, for example "Time to resolution", switch on **Show on linked issues**.
3. Click **Configure...** and set **Link scope**: all link types, children (sub-tasks), parents (parent or epic), or **Specific link types**.
4. Optional: add a JQL condition, such as `priority = High`. It is evaluated on the linked request.
5. Click **Save**. Any linked work item, also in a software or business project, now shows **Linked SLA** in a compact side panel and in a full panel. Requests are grouped, worst status first. **Refresh SLA** reloads the values.

![Jira work item with a Linked SLA panel listing request DEMO-23 with Time to first response and Time to resolution, both On track](../images/portal-suite/portal-suite-linked-sla.png)
*The customer SLA on the work item the developer has open.*

## Tips

- Choose **Specific link types** such as "is blocked by", so unrelated links do not show an SLA.
- The viewer needs **Browse projects** on both items, or the SLA is hidden. No JSM agent licence is needed.
- Up to 10 linked work item keys are processed per request. The rest appears as "+N more".

## Read more

- [Portal Suite: features and use cases](../apps/portal-suite.md)
- [Show SLAs on the customer portal](show-sla-to-customers.md)
- [Portal Suite Extension 3.0](https://moy-apps.com/blog/portal-suite-extension-3-0?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app.
