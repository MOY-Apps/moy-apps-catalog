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
2. Enter the AQL for your licences and choose the date attribute.
3. Set the windows to 30, 60 and 90 days.
4. Add a second gadget for warranties or leasing contracts.

## Tips

- Store the notice period as well. A contract with three months' notice needs an earlier reminder.
- Give each licence an owner who decides about the renewal.
- Check licences without a date. They never appear in a reminder.

## Read more

- [Assets Gadgets: features and use cases](../apps/assets-gadgets.md)
- [AQL recipes for licences](https://github.com/MOY-Apps/jira-assets-aql-cookbook/blob/main/recipes/licences.md)

MOY Apps makes this app.
