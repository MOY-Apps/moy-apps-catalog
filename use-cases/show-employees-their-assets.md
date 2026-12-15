# Show employees which laptop and licences they have

IT knows who has which device, because it is stored in Jira Assets. The employee does not see it and writes a ticket to ask.

## Without an app

Add an Assets object field to a request form and filter it with `currentUser()`. People then see their own devices when they create a request. The query is in the [AQL cookbook](https://github.com/MOY-Apps/jira-assets-aql-cookbook/blob/main/recipes/my-assets.md). There is no page that simply lists everything a person has.

## With Assets Gadgets

1. Open **Assets Gadgets — Settings** and then **My Assets (Portal)**.
2. Add a table for laptops:

   ```
   objectType = "Laptops" AND Owner = currentUser()
   ```

3. Add a second table for licences and choose the columns.
4. Employees open **My Assets** in the portal user menu. From there, they can also create a request for a device.

## Tips

- The owner has to be a Jira user. If your owner is an employee object, use the dot notation from the cookbook.
- Show few columns: name, model, serial number, date.
- Ask employees once a year to check the list. They find wrong records faster than IT does.

## Read more

- [Assets Gadgets: features and use cases](../apps/assets-gadgets.md)
- [Show users their assigned assets, step by step](https://moy-apps.com/blog/show-users-their-assets?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app.
