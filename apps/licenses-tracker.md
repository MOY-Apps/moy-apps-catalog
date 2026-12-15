# Licenses Tracker for Jira

Licenses Tracker shows how many licences are in use for each Jira product and warns when a number gets close to your limit. It works as a page and as a dashboard gadget, also for people who are not admins.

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
- You notice that a limit is reached when a new colleague cannot log in.
- Finance asks for the numbers, and an admin sends a screenshot.

## What it does

- Table with product, current number, warning threshold and status.
- Jira Software, Jira Service Management, Jira Core and Jira Product Discovery.
- A threshold for each product.
- Dashboard gadget and app page, for the people you select.

## Use cases

### Put licence numbers on a dashboard

Edit a dashboard and add **Licenses Tracker Gadget**. Everyone with access to the app sees the numbers.

### See early that a product is almost full

Open **Configure**, set a critical level for each product and save. The product shows **Warning** when it reaches the level.

### Give finance access to the numbers

Open **Configure**, select the people and save. They need no admin rights.

## Ready to use

**A simple rule for thresholds**

| Licences you pay for | Set the warning at |
| --- | --- |
| Up to 50 | 45 |
| 100 | 90 |
| 250 | 235 |
| 500 | 475 |

Leave enough room for the people who start in the next two months.

**Monthly licence review**

1. Write down the number for each product.
2. In Atlassian Administration, export the users and sort by last activity.
3. Ask the managers of people who have not been active for 90 days.
4. Remove product access, not the account, so that history and comments stay.
5. Compare the number with last month.

## When Jira is enough

- Only billing admins need the number. It is on the **Subscriptions** page in Atlassian Administration.
- You want the list of inactive users. An organization admin can export it.

## FAQ

**Which products does it show?**
Jira Software, Jira Service Management, Jira Core and Jira Product Discovery.

**Who can see the numbers?**
The people that an admin selects.

**Does it send an email?**
The app shows the warning on the page and in the gadget.

## Related guides

- [All MOY Apps products](../README.md)
- [Product page](https://moy-apps.com/apps/licenses?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app. Questions: [support portal](https://moy-apps.atlassian.net/servicedesk/customer/portal/2). Need something the app does not do? We also build [custom Atlassian apps](../services/custom-development.md). Atlassian, Jira and Confluence are trademarks of Atlassian.
