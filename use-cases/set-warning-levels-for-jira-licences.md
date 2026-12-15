# Set a warning level for your Jira licences

You pay for Jira Software and Jira Service Management per user. Nobody looks at the numbers until a new colleague cannot get a licence. You want the table to show "Warning" before that day.

## Without an app

Atlassian emails annual plans at 80% of the user tier, but only for the plans listed on its [User counts page](https://support.atlassian.com/organization-administration/docs/monitor-your-plans-user-counts/). On other plans, someone checks the **Subscriptions** page from time to time.

## With Licenses Tracker

1. Open the gear icon, then **Apps > Manage Apps**.
2. Find **Licenses Tracker** and click **Configure**.
3. Set a critical level for each product: Jira Software, Jira Service Management, Jira Core and Jira Product Discovery.
4. Click **Save**.
5. Open **Licenses Tracker** in the **Apps** menu. Each product has a **Current License Count**, the **Warning Threshold** you entered and a **Warning Level**, which is Ok or Warning.
6. Add **Licenses Tracker Gadget** to a dashboard so that the team sees the level every day ([steps](show-jira-licence-count-on-a-dashboard.md)).

The guide describes no email or other alert. Someone has to look at the page or the gadget.

## Tips

- After you save, compare the **Warning Level** column with a number you know, so that you see how the app reads your value before you rely on it.
- Revisit the levels after every change of the plan.
- Set levels for the products you pay for first.
- Before you ask Atlassian for more licences, look for unused ones: an organization admin can use **Export users** in Atlassian Administration. The CSV has a "Last seen in" column per app.

## Read more

- [Licenses Tracker: features and use cases](../apps/licenses-tracker.md)
- [Show Jira licence counts on a team dashboard](show-jira-licence-count-on-a-dashboard.md)

MOY Apps makes this app.
