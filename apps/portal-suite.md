# Portal Suite Extension for Jira Service Management

Portal Suite shows customers how much time is left on their request, shows developers the SLA of a linked customer request, and lets customers correct fields after they have sent a request. On the Marketplace it is called **Portal Suite Extension Free**.

| | |
| --- | --- |
| Works with | Jira Service Management Cloud |
| Languages | 11 |
| Install | [Atlassian Marketplace](https://marketplace.atlassian.com/apps/4013900184) |
| Product page | [moy-apps.com](https://moy-apps.com/apps/portal?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog) |
| User guide | [Documentation](https://moy-apps.atlassian.net/wiki/spaces/Info/pages/276791297) |

## Who it is for

- Support teams with contracts that promise a response time
- Managed service providers and agencies with external customers
- Software companies where developers fix what customers report
- Internal IT, HR and facility service desks

## Problems it solves

- Customers ask "when will I get an answer?" because they cannot see a deadline.
- Developers do not see that a bug has a customer SLA.
- A customer chose the wrong priority and has to write a comment to change it.

## What it does

- **Public SLA:** choose which SLAs the portal shows, with a JQL condition and four ways to display the time. Status: On track, At risk, Paused, Breached or Met.
- **Linked SLA:** the SLA of the customer request appears on linked bugs, stories and tasks.
- **Portal Edit:** customers change the fields you allow, for example summary, description or priority.
- 11 languages. Customers need no Jira licence.

## Use cases

### Answer "when?" before the customer asks

In the project settings open **Apps > Public SLA**, switch on **Show on portal** for the SLA and choose how to show the time. The customer opens the request from **My requests** and sees a card with the status (On track, At risk, Paused, Breached or Met), the progress and the time. **Refresh SLA** updates it. New SLAs stay hidden until you switch them on. Step by step: [show SLAs on the customer portal](../use-cases/show-sla-to-customers.md).

![Customer portal request page with an SLA panel showing Time to first response and Time to resolution, both On track](../images/portal-suite/portal-suite-public-sla.png)
*The customer sees the SLA cards on their own request.*

### Show the SLA only to customers who have one

Enter a JQL condition in **JQL condition to show on portal**, for example `priority in (High, Highest)`. Requests that do not match show no card for that SLA. An invalid JQL cannot be saved.

### Choose how the time is shown

Per SLA, **Portal display** offers absolute dates, a due-date style, time remaining or elapsed, or the format of your JSM SLA settings. A contract that promises a date reads better as a date. A target of four hours reads better as time remaining.

### Show developers the customer deadline

Switch on **Show on linked issues**, click **Configure...** and set **Link scope**: all link types, children, parents or **Specific link types**. The bug, story or task then shows **Linked SLA**, with the worst status first. People need no JSM agent licence, but they need **Browse projects** on both work items. More: [show the customer SLA on a linked work item](../use-cases/show-linked-sla-to-developers.md).

![Jira work item with a Linked SLA panel listing request DEMO-23 with Time to first response and Time to resolution on track](../images/portal-suite/portal-suite-linked-sla.png)
*The customer SLA on the work item the developer has open.*

### Let customers correct a request

Add fields to **Editable fields**, enable them and click **Save**. Customers use **Edit request** on the portal instead of writing a comment. Details: [let customers edit their portal request](../use-cases/let-customers-edit-their-portal-request.md).

![Edit request dialog on the portal with summary, description, priority, labels and due date](../images/portal-suite/portal-suite-portal-edit.png)
*Customers change only the fields the admin has enabled.*

### Keep a trail of customer edits

Under **Editable fields**, the **Audit comment** switch adds an internal comment on every portal edit, so agents see what changed. An admin can also narrow a field by JQL or by user group.

![Public SLA project settings with the SLA table, the Editable fields list and the Audit comment switch](../images/portal-suite/portal-suite-settings.png)
*One settings page: SLAs, display format, editable fields, audit comment.*

## Ready to use

**JQL conditions for the portal**

| Show the SLA for | JQL |
| --- | --- |
| Urgent requests | `priority in (High, Highest)` |
| Incidents only | `issuetype = Incident` |
| One customer organisation | `organizations = "Example Ltd"` |
| Everything that is still open | `statusCategory != Done` |

**A text for your portal announcement**

> You can now see on each request when we will reply or solve it. The time counts during our business hours and pauses while we wait for your answer.

**Before you show an SLA to customers**

1. Check the calendar and the holidays of the SLA.
2. Make sure the clock pauses in "Waiting for customer".
3. Look at the last 90 days: how often was the SLA missed?
4. Start with "Time to first response".
5. Tell the agents before you tell the customers.

## When Jira is enough

- You are on Jira Service Management Premium or Enterprise and want a simple time target. Atlassian offers [support timelines in the portal](https://support.atlassian.com/jira-service-management-cloud/docs/support-timelines-in-the-portal/).
- Only agents need the SLA. Jira shows it on the request.
- Customers only need to change a field now and then. A JSM form linked to Jira fields can stay open for edits, as [Atlassian describes](https://support.atlassian.com/jira/kb/how-to-allow-customers-to-edit-the-jira-fields-of-their-portal-request-using-forms/).

## FAQ

**Do customers need a licence?**
No.

**Which fields can customers edit?**
Only the fields that a project admin selects: summary, description, text, numbers, dates, priority, labels, lists, checkboxes and links.

**Can I hide an SLA for some requests?**
Yes, with a JQL condition.

## Related guides

- [Portal Suite Extension 3.0](https://moy-apps.com/blog/portal-suite-extension-3-0?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Use case: show SLAs to customers](../use-cases/show-sla-to-customers.md)
- [Use case: show the customer SLA on a linked work item](../use-cases/show-linked-sla-to-developers.md)
- [Use case: let customers edit their portal request](../use-cases/let-customers-edit-their-portal-request.md)

MOY Apps makes this app. Questions: [support portal](https://moy-apps.atlassian.net/servicedesk/customer/portal/2). Need something the app does not do? We also build [custom Atlassian apps](../services/custom-development.md). Atlassian, Jira and Confluence are trademarks of Atlassian.
