# Build a service health dashboard from Jira Assets

The on-call team wants one screen that shows which services are degraded, which are down and what they run on. The data is in Assets, but nobody opens Assets in the morning.

## Without an app

Assets has its own dashboards with bar, donut and line charts and tables on Service Collection Premium and Enterprise. They live inside Assets and not on a Jira dashboard. On other plans, an AQL search such as `objectType = "Services" AND Status != "Operational"` gives the list, one search at a time. Details are in the [Atlassian documentation](https://support.atlassian.com/assets/docs/add-a-chart-in-assets-dashboards/).

## With Assets Gadgets

1. Add an **AQL counter** and create one count per question: degraded services, outages, production servers. Each count has its own AQL.
2. Use **Add highlight** on the outage tile, with a threshold of 1, so it changes colour when something is down.
3. Add a **Results table** for all services. Choose the columns: key, name, tier, status, SLA and the server it runs on.
4. Add a **Donut chart** with the tier as the attribute, and a **Bar chart** for servers by operating system or devices by location.
5. Open **Show values** under a chart, or click the **Total** row of a table, to list the matching objects.

![Services and support dashboard with counters for degraded, outage and production servers, a table of eight services and a donut chart of services by tier](../images/assets-gadgets/dash-hero.png)
*Counters, a services table and a chart by tier on one dashboard.*

## Tips

- Save the service query as a filter in **Asset Manager** and pick it in every gadget with **Use saved filter**. When the query changes, all gadgets follow.
- If the status is an Assets status, the chart takes its status colour. For other values, pick one of eight colours per value in the **Colors** section.
- Use the refresh icon in the gadget header, or **Refresh** on the dashboard, to load current data.

## Read more

- [Assets Gadgets: features and use cases](../apps/assets-gadgets.md)
- [Save an Assets search and export it to CSV](save-and-export-assets-searches.md)
- [Jira Assets reporting apps compared](https://moy-apps.com/blog/jira-assets-reporting-apps-comparison?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app.
