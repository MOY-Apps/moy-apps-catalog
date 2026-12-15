# Show employees which laptop and licences they have

IT knows who has which device, because it is stored in Jira Assets. The employee does not see it and writes a ticket to ask.

## Without an app

Add an Assets object field to a request form and filter it with `currentUser()`. People then see their own devices when they create a request. The query is in the [AQL cookbook](https://github.com/MOY-Apps/jira-assets-aql-cookbook/blob/main/recipes/my-assets.md). There is no page that simply lists everything a person has.

## With Assets Gadgets

1. Open **Assets Gadgets — Settings** and then **My Assets (Portal)**.
2. Select **Add table**, give it a tab title and enter the AQL for laptops:

   ```
   objectType = "Laptops" AND Owner = currentUser()
   ```

3. Select **Validate / Load columns**, then choose the columns.
4. Add a second table for licences. Under **Access**, limit a table to groups if only some people may see it.
5. Under **Requests**, turn on **Create request**, choose the service desk and up to 5 request types.
6. Employees open **My Assets** in the portal user menu or in the Jira Apps menu. Each table is a tab, and the **Overview** tab shows one card per table. A click on an asset opens its details, the tickets the person reported for it and the asset timeline.

![My Assets overview with sections for laptops, licence management and products, the details of a laptop with reported tickets and timeline, and counters on the right](../images/assets-gadgets/assets-gadgets-02-my-assets-overview.png)
*Overview tab: one card per table, details of the selected asset.*

## Tips

- The owner attribute must be of type User. If your owner is an employee object, use the dot notation from the cookbook.
- Show few columns: name, model, serial number, date.
- Employees with Rovo can ask the **My Assets Assistant** in Rovo chat, for example "Were there any tickets about my laptop?".
- Ask employees once a year to check the list. They find wrong records faster than IT does.

## Read more

- [Assets Gadgets: features and use cases](../apps/assets-gadgets.md)
- [Show users their assigned assets, step by step](https://moy-apps.com/blog/show-users-their-assets?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Plan licence and warranty renewals](plan-licence-and-warranty-renewals.md)

MOY Apps makes this app.
