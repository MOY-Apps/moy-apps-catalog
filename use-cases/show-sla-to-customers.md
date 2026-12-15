# Show SLAs on the customer portal

Customers ask "any news?" because the portal does not show a deadline. Every question costs an agent a few minutes.

## Without an app

On Jira Service Management Premium and Enterprise, Atlassian offers [support timelines in the portal](https://support.atlassian.com/jira-service-management-cloud/docs/support-timelines-in-the-portal/). On other plans, you can write the target time into the request type description or send it in an automatic comment.

## With Portal Suite Extension

1. In the project settings, open **Apps > Public SLA**.
2. Switch on **Show on portal** for the SLA, for example "Time to first response". New SLAs are hidden until you do.
3. Add a condition in **JQL condition to show on portal** if only some requests should show it, for example `priority in (High, Highest)`.
4. Choose **Portal display**: absolute dates, due-date style, time remaining or elapsed, or the format from your JSM SLA settings. Click **Save**.
5. The customer opens the request from **My requests**. Each SLA is a card with a status (On track, At risk, Paused, Breached or Met), a progress bar and the time. **Refresh SLA** reloads it.

![Customer portal request with an SLA panel showing Time to first response and Time to resolution, both On track, and a Refresh SLA button](../images/portal-suite/portal-suite-public-sla.png)
*What the customer sees on their own request.*

## Tips

- Check the last 90 days before you show an SLA. If you often miss it, change the target first.
- Start with the time to the first response.
- Make sure the clock stops while you wait for the customer.
- Customers need no Jira licence.

## Read more

- [Portal Suite Extension: features and use cases](../apps/portal-suite.md)
- [Show the customer SLA on a linked work item](show-linked-sla-to-developers.md)
- [Let customers edit their portal request](let-customers-edit-their-portal-request.md)
- [Portal Suite Extension 3.0](https://moy-apps.com/blog/portal-suite-extension-3-0?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app.
