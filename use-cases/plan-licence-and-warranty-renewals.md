# Plan licence and warranty renewals

A licence runs out on a Friday, and a team cannot work. The date was in Assets the whole time.

## Without an app

Save this query and look at it once a month:

```
objectType = "Licenses" AND "Expiration date" > now() AND "Expiration date" < now(90d)
```

For reminders, use a scheduled Jira Automation rule that looks up objects and sends an email. More queries are in the [AQL cookbook](https://github.com/MOY-Apps/jira-assets-aql-cookbook/blob/main/recipes/licences.md).

## With Assets Gadgets

1. Add the **Expiring soon** gadget to the team dashboard.
2. Enter the AQL for your licences and choose the **Date attribute**.
3. Set the **Windows (days)**. The default is 30, 60 and 90.
4. Turn on **Show overdue** and choose how many nearest expiries to list: 5, 10 or 20.
5. Add a second gadget for warranties or leasing contracts.
6. For contracts with a notice period, add the **Asset timeline** gadget. Each contract is a bar from start to end, and the notice date can be a milestone.

The gadget shows tiles for **Overdue** and each window. Click a tile to list the objects behind it.

![Dashboard with a License seats table and an Expiring soon gadget showing one overdue licence, windows of 30, 60 and 90 days and the nearest expiries](../images/assets-gadgets/lic-hero.png)
*Expiring soon: overdue, upcoming windows and the next dates.*

## Tips

- Store the notice period as well. A contract with three months' notice needs an earlier reminder.
- Give each licence an owner who decides about the renewal.
- Check licences without a date. They never appear in a reminder.
- Expiring soon is a dashboard view. If someone has to get an email, keep the Automation rule next to it.

## Read more

- [Assets Gadgets: features and use cases](../apps/assets-gadgets.md)
- [Find licences with more users than seats](licence-seats-over-allocated.md)
- [AQL recipes for licences](https://github.com/MOY-Apps/jira-assets-aql-cookbook/blob/main/recipes/licences.md)

MOY Apps makes this app.
