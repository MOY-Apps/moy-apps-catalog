# Licenses Tracker for Jira

Licenses Tracker shows how many licences are in use for each Jira product and marks each product against a warning level that you set. It works as a page and as a dashboard gadget, also for people who are not admins.

| | |
| --- | --- |
| Works with | Jira Cloud |
| Install | [Atlassian Marketplace](https://marketplace.atlassian.com/apps/1237720) |
| Product page | [moy-apps.com](https://moy-apps.com/apps/licenses?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog) |
| User guide | [Documentation](https://moy-apps.atlassian.net/wiki/spaces/Info/pages/75169823) |

## Who it is for

- Companies that pay for several Jira products
- IT budget owners who do not have admin access
- Jira admins who are asked for the number every month

## Problems it solves

- Only billing admins can see how many licences are used.
- Nobody looks at the numbers until a colleague cannot get a licence.
- Finance asks for the numbers, and an admin sends a screenshot.

## What it does

- Table with product, current number, warning threshold and status.
- Jira Software, Jira Service Management, Jira Core and Jira Product Discovery.
- A threshold for each product.
- Dashboard gadget and app page, for the people you select.

## Use cases

### Put licence numbers on a dashboard

Open a Jira dashboard, click **Edit**, then **Add gadget**, and add **Licenses Tracker Gadget**. The gadget shows the same table as the app page: **Jira Product**, **Current License Count**, **Warning Threshold** and **Warning Level** (Ok or Warning). Everyone with access to the app sees the numbers. Details: [show licence counts on a team dashboard](../use-cases/show-jira-licence-count-on-a-dashboard.md).

### See early that a product is almost full

Open **Manage Apps > Licenses Tracker > Configure**, set a critical level for Jira Software, Jira Service Management, Jira Core and Jira Product Discovery, and click **Save**. The table then shows **Ok** or **Warning** per product. The guide describes no email, so someone has to look at the page or the gadget. See [set warning levels for Jira licences](../use-cases/set-warning-levels-for-jira-licences.md).

### Give finance access to the numbers

Open **Configure**, choose the people under **Select users** and click **Save**. They open **Licenses Tracker** from the **Apps** menu and need no billing or admin rights. Steps: [let finance see licence numbers](../use-cases/let-finance-see-jira-licence-numbers.md).

### Prepare the monthly licence figure

Open the app page on the same day each month and write down **Current License Count** per product in a sheet. The sheet then shows the change from month to month. For invoices and exact billing, use the **Subscriptions** page in Atlassian Administration.

### Find unused licences together with Atlassian's export

Licenses Tracker shows how many licences, and no names. To find the people, an organization admin opens Atlassian Administration and uses **Export users**: the CSV has a "Last seen in" column per app. Sort it, ask the managers and remove product access for people who no longer need it. Then check the numbers in the app.

## Ready to use

**Set-up**

1. Open the gear icon, then **Apps > Manage Apps**.
2. Find **Licenses Tracker** and click **Configure**.
3. Under **Select users**, add the people who may see the numbers.
4. Set the critical level for each of the four products.
5. Click **Save**, then add **Licenses Tracker Gadget** to a dashboard.

**Monthly licence sheet**

| Month | Jira Software | Jira Service Management | Jira Core | Jira Product Discovery | Note |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

**Monthly licence review**

1. Write down **Current License Count** for each product.
2. In Atlassian Administration, use **Export users** and sort by "Last seen in".
3. Ask the managers of people who have not been active for a period you choose.
4. Remove product access, not the account, so that history and comments stay.
5. Compare the number with last month.

Steps 2 to 4 use Atlassian's export. The documentation describes no list of inactive users in the app.

## When Jira is enough

- Only billing admins need the number. It is on the **Subscriptions** page in Atlassian Administration.
- You want the list of inactive users. An organization admin can export it.

## FAQ

**Which products does it show?**
Jira Software, Jira Service Management, Jira Core and Jira Product Discovery.

**Who can see the numbers?**
The people that an admin selects.

**Does it send an email?**
The guide describes no email. The warning shows in the table on the page and in the gadget.

**Does it show who is inactive?**
The guide and the listing describe counts per product, not names. Use **Export users** in Atlassian Administration for names.

## Related guides

- [Show licence counts on a team dashboard](../use-cases/show-jira-licence-count-on-a-dashboard.md)
- [Set warning levels for Jira licences](../use-cases/set-warning-levels-for-jira-licences.md)
- [Let finance see Jira licence numbers without admin rights](../use-cases/let-finance-see-jira-licence-numbers.md)
- [All MOY Apps products](../README.md)
- [Product page](https://moy-apps.com/apps/licenses?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app. Questions: [support portal](https://moy-apps.atlassian.net/servicedesk/customer/portal/2). Need something the app does not do? We also build [custom Atlassian apps](../services/custom-development.md). Atlassian, Jira and Confluence are trademarks of Atlassian.
