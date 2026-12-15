# Find licences with more users than seats in Jira Assets

A vendor audit asks how many seats you use, and the spreadsheet says one number while the team uses another. Seat counts drift when people join and nobody updates the licence.

## Without an app

Store purchased and assigned seats as numeric attributes of the licence object. Show both as columns in an Assets search and compare them by eye. This is fine for a handful of licences. To find licences that expired but are still marked active, or licences linked to devices in use, use the queries in the [AQL cookbook](https://github.com/MOY-Apps/jira-assets-aql-cookbook/blob/main/recipes/licences.md).

## With Assets Gadgets

1. Add the **License seats** gadget to a dashboard.
2. Enter the AQL for your licences, for example `objectType = "Licenses" AND Status = "Active"`.
3. Under **Seats purchased (numeric attribute)**, select the attribute with the bought seats.
4. Under **How to count assigned seats**, choose **From a numeric attribute**, or **Count inbound references to the licence object** if devices or people point to the licence.
5. Set the **Near-limit threshold**. The default is 90%.

Three tiles show seats purchased, seats assigned and the over-allocation. The table lists each licence with utilisation and a status: **OK**, **Near limit**, **Over-allocated** or **No data**.

![License seats gadget with tiles for 190 seats purchased, 177 assigned and 5 over-allocation, and a table with utilisation bars and status per licence](../images/assets-gadgets/lic-seats.webp)
*Two licences are over-allocated, three are near the limit.*

## Tips

- Licences without seat values show a dash and are left out of the totals. Fill them in first.
- Counting by references covers the first 50 licences and loads more slowly. For a larger list, keep a numeric attribute up to date.
- Put **Expiring soon** next to this gadget: a licence that is over its seats and ends next month is the first one to talk about with the vendor.

## Read more

- [Assets Gadgets: features and use cases](../apps/assets-gadgets.md)
- [Plan licence and warranty renewals](plan-licence-and-warranty-renewals.md)
- [AQL recipes for licences](https://github.com/MOY-Apps/jira-assets-aql-cookbook/blob/main/recipes/licences.md)

MOY Apps makes this app.
