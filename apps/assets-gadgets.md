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

Expiry dates sit in Assets, and someone has to remember to look. Add the **Expiring soon** gadget, enter the AQL for your licences or devices, choose the date attribute and set three windows, for example 30, 60 and 90 days. The gadget shows overdue objects, one tile per window and the nearest expiries. For contracts with a notice period, the **Asset timeline** gadget draws each contract as a bar with milestones. Full steps: [plan licence and warranty renewals](../use-cases/plan-licence-and-warranty-renewals.md).

![Dashboard with a License seats table and an Expiring soon gadget showing one overdue licence, windows of 30, 60 and 90 days and the nearest expiries](../images/assets-gadgets/lic-hero.png)
*Expiring soon: overdue, upcoming windows and the next dates.*

### Find licences with more users than seats

Add the **License seats** gadget, select the attribute with purchased seats and choose how to count assigned ones: from a numeric attribute, or by counting inbound references to the licence object. The table marks each licence as OK, Near limit or Over-allocated, and three tiles show seats purchased, seats assigned and the over-allocation. Full steps: [find licences with more users than seats](../use-cases/licence-seats-over-allocated.md).

![License seats gadget with tiles for 190 seats purchased, 177 assigned and 5 over-allocation, and a table with utilisation bars and status per licence](../images/assets-gadgets/lic-seats.webp)
*License seats: two licences are over-allocated, three near the limit.*

### Let employees see their own equipment

In **Assets Gadgets — Settings**, open **My Assets (Portal)**, add a table and enter AQL with `currentUser()`. Employees and portal customers open **My Assets** and see only the objects that belong to them. They need no access to the Assets schema. The same view opens from the Jira Apps menu, and the My Assets Assistant answers questions about it in Rovo chat. Full steps: [show employees their assets](../use-cases/show-employees-their-assets.md).

![My Assets window on the portal with tabs for devices, team, licences and contracts, a table of laptops and phones, a details panel with Create request and an Insights column](../images/assets-gadgets/portal-hero.png)
*My Assets on the portal: devices, details and Create request.*

### Clean the inventory before an audit

Add the **Data quality** gadget with **Is empty** and **Duplicates** rules, or use **Add preset rules** for owner, serial number, status and location. Each tile shows how many objects break a rule, and a click lists them with the AQL to copy. Full steps: [find missing owners, serial numbers and duplicates](../use-cases/data-quality-before-asset-audit.md).

![Data quality gadget with tiles for empty serial numbers, empty owners and duplicate serials, and a list of the devices without an owner](../images/assets-gadgets/lic-quality.webp)
*Data quality: 14 of 24 devices have no owner.*

### Show service health on a team dashboard

Put an **AQL counter** with a tile for degraded services, one for outages and one for production servers on top, then a **Results table** of all services with tier, status and SLA, and a **Donut chart** by tier, all from one Assets schema. Full steps: [build a service health dashboard from Jira Assets](../use-cases/service-health-dashboard-from-assets.md).

![Services and support dashboard with counters for degraded, outage and production servers, a table of eight services and a donut chart of services by tier](../images/assets-gadgets/dash-hero.png)
*One dashboard: counters, a services table and a chart by tier.*

### Save an Assets search and export it to CSV

Open **Asset Manager** from the Jira apps menu and search in **Basic** or **AQL** mode. Select **Save**, name the filter and share it with users, groups or the whole organization. **Export** gives the current page, selected rows or up to 10,000 results as a CSV file for Excel. Any gadget can use the filter through **Use saved filter**. Full steps: [save an Assets search and export it to CSV](../use-cases/save-and-export-assets-searches.md).

![Asset Manager with an AQL query for active software licences, a results table with vendor, seats and renewal date, the Export menu and the Save dialog](../images/assets-gadgets/assets-526-asset-manager.png)
*Search, save, share and export from one page.*

## Ready to use

Queries you can paste into a gadget. Replace the names with yours.

| Gadget | AQL |
| --- | --- |
| My Assets table | `objectType = "Laptops" AND Owner = currentUser()` |
| AQL counter: devices without an owner | `objectType = "Laptops" AND Owner IS EMPTY` |
| Expiring soon: licences | `objectType = "Licenses" AND Status = "Active"` |
| Results table: overdue devices still in use | `objectType = "Laptops" AND "Refresh Date" < now() AND "Asset Status" = "In Use"` |
| Asset Manager, saved filter: licences ending in 90 days | `objectType = "Licenses" AND "Expiration date" > now() AND "Expiration date" < now(90d)` |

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
- [Assets Gadgets user guide](https://moy-apps.com/blog/assets-gadgets-user-guide?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Jira Assets reporting apps compared](https://moy-apps.com/blog/jira-assets-reporting-apps-comparison?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Use case: show employees their own equipment](../use-cases/show-employees-their-assets.md)
- [Use case: plan licence and warranty renewals](../use-cases/plan-licence-and-warranty-renewals.md)
- [Use case: find licences with more users than seats](../use-cases/licence-seats-over-allocated.md)
- [Use case: find missing owners, serial numbers and duplicates](../use-cases/data-quality-before-asset-audit.md)
- [Use case: build a service health dashboard from Jira Assets](../use-cases/service-health-dashboard-from-assets.md)
- [Use case: save an Assets search and export it to CSV](../use-cases/save-and-export-assets-searches.md)

MOY Apps makes this app. Questions: [support portal](https://moy-apps.atlassian.net/servicedesk/customer/portal/2). Need something the app does not do? We also build [custom Atlassian apps](../services/custom-development.md). Atlassian, Jira and Confluence are trademarks of Atlassian.
