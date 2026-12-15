# Assets Gadgets for Jira & JSM

Assets Gadgets puts Jira Assets data on Jira dashboards and shows every employee or customer the equipment that is registered to them. It has 17 gadgets, a search with saved filters, and a **My Assets** page for Jira and the customer portal.

| | |
| --- | --- |
| Works with | Jira Cloud with Assets. The portal view needs Jira Service Management |
| Languages | 26 |
| Install | [Atlassian Marketplace](https://marketplace.atlassian.com/apps/1238168) |
| Product page | [moy-apps.com](https://moy-apps.com/apps/assets?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog) |
| User guide | [Documentation](https://moy-apps.atlassian.net/wiki/spaces/Info/pages/92831752) |

## Who it is for

- IT departments that track laptops, phones and licences in Jira Assets
- Service desks whose employees keep asking "which device do I have?"
- Service providers that show customers their own equipment on the portal
- Asset and licence managers who report every month to finance or management

## Problems it solves

- Asset counts, expiry dates and licence seats are not on the dashboards the team opens every day.
- Employees write tickets to find out which laptop or licence they have.
- Several people keep their own copy of the same AQL query.
- Someone needs a CSV of the assets that match a search.

## What it does

- **17 dashboard gadgets:** pie, donut, bar, horizontal bar and two stacked charts, AQL counter, assets statistics, results table, date vs date, expiring soon, licence seats, data quality, trend over time, value / TCO, asset timeline and My Assets.
- **Asset Manager:** basic and AQL search, saved filters that you can share, CSV export.
- **My Assets:** a personal view in Jira, on the customer portal and on dashboards. People can raise a request about an asset from it.
- **My Assets Assistant:** a Rovo agent that answers questions about your own assets. It needs Rovo on the site.

## Use cases

### Plan renewals from a dashboard

Expiry dates sit in Assets, and someone has to remember to look. Add the **Expiring soon** gadget, enter the AQL for your licences or devices, choose the date attribute and set three windows, for example 30, 60 and 90 days. The gadget shows overdue objects, one tile per window and the nearest expiries.

### Let employees see their own equipment

In **Assets Gadgets — Settings**, open **My Assets (Portal)**, add a table and enter AQL with `currentUser()`. Employees and portal customers open **My Assets** and see only the objects that belong to them. They need no access to the Assets schema.

### Find licences with more users than seats

Add the **License seats** gadget, select the attribute with purchased seats and choose how to count assigned ones. The table marks each licence as OK, Near limit or Over-allocated.

### Clean the inventory before an audit

Add the **Data quality** gadget with **Is empty** and **Duplicates** rules. Each tile shows how many objects break a rule, and a click lists them.

## Ready to use

Queries you can paste into a gadget. Replace the names with yours.

| Gadget | AQL |
| --- | --- |
| My Assets table | `objectType = "Laptops" AND Owner = currentUser()` |
| AQL counter: devices without an owner | `objectType = "Laptops" AND Owner IS EMPTY` |
| Expiring soon: licences | `objectType = "Licenses" AND Status = "Active"` |
| Results table: overdue devices still in use | `objectType = "Laptops" AND "Refresh Date" < now() AND "Asset Status" = "In Use"` |

**A dashboard for an IT asset manager:** AQL counter for all devices, donut by status, bar by model, Expiring soon with 30, 60 and 90 days, and Data quality for owner, model and serial number.

More queries: [Jira Assets AQL cookbook](https://github.com/MOY-Apps/jira-assets-aql-cookbook).

## When Jira is enough

- You need a list of objects now and then. The AQL search in Assets does that.
- Your readers work in Assets and your plan includes [Assets dashboards](https://support.atlassian.com/assets/docs/about-assets-dashboards/). They offer bar, line and donut charts and tables.

## FAQ

**Can portal customers without a Jira licence see their assets?**
Yes. They open **My Assets** from the portal user menu after an administrator has set up the tables.

**Do I have to write AQL?**
Gadgets can use a saved filter, and filters can be built in the basic search. My Assets tables need AQL with `currentUser()`.

**How many objects can a gadget show?**
20,000 by default. An administrator can raise the limit to 200,000.

## Related guides

- [Jira Assets AQL cookbook](https://github.com/MOY-Apps/jira-assets-aql-cookbook)
- [Show users their assigned assets](https://moy-apps.com/blog/show-users-their-assets?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Jira Assets reporting apps compared](https://moy-apps.com/blog/jira-assets-reporting-apps-comparison?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Use case: show employees their own equipment](../use-cases/show-employees-their-assets.md)

MOY Apps makes this app. Questions: [support portal](https://moy-apps.atlassian.net/servicedesk/customer/portal/2). Need something the app does not do? We also build [custom Atlassian apps](../services/custom-development.md). Atlassian, Jira and Confluence are trademarks of Atlassian.
