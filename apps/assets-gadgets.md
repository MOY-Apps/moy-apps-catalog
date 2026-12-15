# Assets Gadgets for Jira & JSM

Assets Gadgets is a Jira Cloud app that shows Jira Assets data as dashboard gadgets, searchable lists and personal "My Assets" pages. It is for asset and licence managers who report on Assets with AQL, and for service desks whose employees or customers need to see the equipment assigned to them.

## At a glance

| | |
| --- | --- |
| Host product | Jira Cloud with Assets. The portal view needs Jira Service Management |
| Hosting | Cloud, built on Atlassian Forge |
| Runs on Atlassian | Yes |
| Languages | 26. The admin settings page is in English only |
| Marketplace | [Assets Gadgets](https://marketplace.atlassian.com/apps/1238168) |
| Docs | [User guide](https://moy-apps.atlassian.net/wiki/spaces/Info/pages/92831752) |
| Last verified | 2026-12-15 |

## Problems it solves

- Asset counts, expiry dates and licence seats are needed on the Jira dashboards a team already opens, next to its work items.
- Employees ask the service desk which laptop or licence is registered to them.
- Several people need the same AQL query, and each keeps their own copy of it.
- Someone needs a CSV of the assets that match a search.

## Features

- **17 dashboard gadgets:** pie, donut, bar, horizontal bar and two stacked charts, AQL counter, assets statistics, results table, date vs date, expiring soon, licence seats, data quality, trend over time, value / TCO, asset timeline and My Assets.
- **Asset Manager:** basic and AQL search, saved filters with viewers and editors, CSV export.
- **My Assets:** a personal view in Jira, on the customer portal and on dashboards. People can raise a request about an asset from it.
- **My Assets Assistant:** a Rovo agent that answers questions about the assets of the person asking. It is part of this app and needs Rovo on the site.

## Use cases

### Plan renewals from a dashboard

Expiry dates sit in Assets and someone has to remember to look. Add the **Expiring soon** gadget, enter the AQL for your licences or devices, choose the date attribute and set three windows, for example 30, 60 and 90 days. The gadget shows overdue objects, one tile per window and the nearest expiries.

### Let employees see their own equipment

Without access to the Assets schema, employees have to ask IT. In **Assets Gadgets — Settings**, open **My Assets (Portal)**, add a table and enter AQL such as `objectType = "Laptops" AND Owner = currentUser()`. Employees and portal customers then open **My Assets** and see only the objects that match them.

### Find licences with more users than seats

Purchased and assigned seats are stored, but nobody compares them. Add the **License seats** gadget, select the attribute with purchased seats and choose how to count assigned ones. The table marks each licence as OK, Near limit or Over-allocated.

### Check the inventory before an audit

Empty owners and duplicate serial numbers usually surface during the audit. Add the **Data quality** gadget with **Is empty** and **Duplicates** rules. Each tile shows how many objects break a rule, and a click lists them.

## Specification

| | |
| --- | --- |
| Modules | Dashboard gadgets, Asset Manager page, portal user menu page, request form panel, admin page, Rovo agent |
| Data source | Jira Assets objects through AQL or a saved filter |
| Access | By default each query runs with the viewer's Assets permissions. An administrator can switch gadgets and Asset Manager to show all data to everyone. My Assets follows its own table and group rules |
| Assets scopes | Read only: `read:cmdb-object:jira`, `read:cmdb-attribute:jira`, `read:cmdb-schema:jira`, `read:cmdb-type:jira`, `read:cmdb-config:jira` |
| Other scopes | `read:jira-user`, `read:user:jira`, `read:servicedesk-request`, `storage:app` |
| Storage | Settings are kept in Atlassian Forge storage |
| Analytics | Usage events go to journy.io with the Atlassian account ID. AQL, asset values, names and email addresses are not sent. [Details](https://moy-apps.atlassian.net/wiki/spaces/Info/pages/92962817) |
| Objects per gadget | 20,000 by default, up to 200,000 |
| CSV export | Up to 10,000 objects or 20 MB |
| Saved filters | 500 per owner, 3,000 per site |
| My Assets | Up to 10 tables with 500 rows each |

## When you do not need this app

- You only need a list of objects now and then. The AQL search in Assets is enough, and our [AQL cookbook](https://github.com/MOY-Apps/jira-assets-aql-cookbook) has ready queries.
- Your readers work in Assets, and your plan includes [Assets dashboards](https://support.atlassian.com/assets/docs/about-assets-dashboards/). Atlassian's dashboards offer bar, line and donut charts and tables.
- You report across several Jira sites. The app works with one site.

## FAQ

**Can portal customers without a Jira licence see their assets?**
Yes. They open **My Assets** from the portal user menu after an administrator has set up the tables.

**Why do two people see different numbers in one gadget?**
By default each query runs with the viewer's own permissions, so different access gives different counts.

**Can the app change assets?**
No. Its Assets scopes are read only.

**Do I have to write AQL?**
Gadgets can use a saved filter instead, and filters can be built in the basic search. My Assets tables need AQL with `currentUser()`.

## Related guides and links

- [Jira Assets AQL cookbook](https://github.com/MOY-Apps/jira-assets-aql-cookbook)
- [How to show users their assigned assets](https://moy-apps.com/blog/show-users-their-assets?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Product page](https://moy-apps.com/apps/assets?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Version history](https://marketplace.atlassian.com/apps/1238168?tab=versions&hosting=cloud) and [support](https://marketplace.atlassian.com/apps/1238168?tab=support)

MOY Apps makes this app. Jira and Jira Service Management are trademarks of Atlassian.
