# Save an Assets search and export it to CSV

Someone writes a good AQL query, and a month later nobody remembers it. Another person needs the same list in Excel for finance.

## Without an app

The Assets search runs AQL and lists objects. If one person needs a list now and then, that is enough. The same two questions come back on the Atlassian Community every year: how to save an AQL filter, and how to export Assets data.

## With Assets Gadgets

1. Open **Asset Manager** from the Jira apps menu and go to the **Search** tab.
2. Choose **Basic** to build the search with chips and **More filters**, or **AQL** to type a query. The editor suggests attributes, operators and values.
3. Use **Choose columns** to show vendor, seats, renewal date or any other attribute.
4. Select **Save**, enter a name and an optional description.
5. Select **Share** and add viewers and editors: users, groups or the whole organization. An empty list means the filter is private.
6. Select **Export** and choose **Current page**, **Selected rows** (up to 1,000) or **All results** (up to 10,000, prepared in the background). Select **Download** when it is ready.

The file is UTF-8 and opens in Excel.

![Asset Manager with an AQL query for active software licences, a results table with vendor, seats and renewal date, the Export menu and the Save dialog](../images/assets-gadgets/assets-526-asset-manager.png)
*Search, save, share and export from one page.*

## Tips

- The **Filters** tab lists **Starred**, **My filters**, **Shared with me** and **All**, with the number of gadgets that use each filter.
- Pick the filter in any dashboard gadget with **Use saved filter**. Edit the query once, and every gadget shows the new result after a refresh.
- Each search has its own link, so you can send it in a chat.
- With more than 10,000 matches, narrow the search and export in parts.

## Read more

- [Assets Gadgets: features and use cases](../apps/assets-gadgets.md)
- [Assets Gadgets user guide](https://moy-apps.com/blog/assets-gadgets-user-guide?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [AQL cookbook](https://github.com/MOY-Apps/jira-assets-aql-cookbook)

MOY Apps makes this app.
