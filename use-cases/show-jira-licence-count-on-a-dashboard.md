# Show Jira licence counts on a team dashboard

The IT lead, the Jira admin and the budget owner all ask the same question: "How many licences do we use?" The number is in Atlassian's billing area, and the answer arrives as a screenshot in chat.

## Without an app

Billing admins open the **Subscriptions** page in Atlassian Administration and read the users per product ([Atlassian](https://support.atlassian.com/subscriptions-and-billing/docs/manage-users-and-user-tiers/)). Everyone else asks them. This is fine when two people need the number twice a year.

## With Licenses Tracker

1. A Jira admin opens the gear icon, then **Apps > Manage Apps**, finds **Licenses Tracker** and clicks **Configure**.
2. Under **Select users**, add the people who should see the numbers. Click **Save**.
3. Open the Jira dashboard of the team and click **Edit**.
4. Click **Add gadget** and choose **Licenses Tracker Gadget**.
5. The gadget shows a table with four columns: **Jira Product**, **Current License Count**, **Warning Threshold** and **Warning Level** (Ok or Warning).

The table covers Jira Software, Jira Service Management, Jira Core and Jira Product Discovery. It does not show Confluence or Marketplace app licences.

## Tips

- Put the gadget next to the board or the filter results that the team opens every day.
- Set the critical levels first, so that the **Warning Level** column means something: [set warning levels](set-warning-levels-for-jira-licences.md).
- For an invoice or a quote, use the **Subscriptions** page. Licenses Tracker is a view for daily use.
- The same table is also available as a page in the Jira **Apps** menu.

## Read more

- [Licenses Tracker: features and use cases](../apps/licenses-tracker.md)
- [Let finance see Jira licence numbers without admin rights](let-finance-see-jira-licence-numbers.md)

MOY Apps makes this app.
