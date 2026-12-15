# Let finance see Jira licence numbers without admin rights

The person who owns the Jira budget asks for the number of licences before each renewal. To see it in Atlassian's billing area, they would need billing or organization admin rights, so a Jira admin sends the number by message.

## Without an app

Give the person billing admin rights, which is more access than the task needs, or ask an admin each time ([Atlassian](https://support.atlassian.com/subscriptions-and-billing/docs/manage-users-and-user-tiers/)). Billing admins see the users per app on the **Subscriptions** page.

## With Licenses Tracker

1. A Jira admin opens the gear icon, then **Apps > Manage Apps**.
2. Find **Licenses Tracker** and click **Configure**.
3. Under **Select users**, add the budget owner and anybody else who needs the numbers.
4. Click **Save**.
5. The person opens **Apps > Licenses Tracker** in Jira. They see **Jira Product**, **Current License Count**, **Warning Threshold** and **Warning Level** for each product.
6. Optionally, add **Licenses Tracker Gadget** to a dashboard that the person already opens.

The person needs no Jira admin and no billing rights for this. The app shows counts. It does not change users or licences.

## Tips

- Add people by name instead of sharing one login.
- Agree on a day of the month for the number, so that the sheet of the budget owner compares like with like.
- For the invoice amount, the finance team still needs Atlassian's billing documents.
- Repeat step 3 when the budget owner changes.

## Read more

- [Licenses Tracker: features and use cases](../apps/licenses-tracker.md)
- [Set a warning level for your Jira licences](set-warning-levels-for-jira-licences.md)

MOY Apps makes this app.
