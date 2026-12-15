# Hand over a leaver's Jira filters, dashboards and project lead roles

Deactivating the account takes a minute. The filters, dashboards and projects the person owned stay behind, and boards and gadgets still depend on them.

## Without an app

Jira has no bulk owner change for filters or dashboards, and project settings change the lead of one project at a time. Admins who can script use the REST API: Atlassian publishes a [recipe for filter owners](https://support.atlassian.com/jira/kb/bulk-change-of-filter-owners-in-jira-cloud/).

## With Bulker

1. **Filters Manager:** sort by **Owner**, tick the leaver's filters, click **Change Owner (N)** and pick a real user. After a name search, **Select all matching (N)** ticks every page.
2. **Dashboards Manager:** the same steps. If the leaver was a viewer or editor of shared dashboards, click **Share Dashboards (N)** to change viewers and editors for all selected dashboards.
3. **Project Lead Manager:** type the person's name in **Filter by current project lead name...**, click **Select All by Lead**, then **Change Project Lead (N)**.
4. Open **Logs** and copy the result lines into the offboarding ticket.

![Bulker Filters Manager with five filters selected and the Change Owner and Share Filters buttons active](../images/bulker/filters-manager.png)
*Select the leaver's filters, then change the owner once.*

## Tips

- Note the old owners before you start. The log records the new owner only.
- The filter search works on the name, not on the owner. Sort by **Owner** instead.
- The new lead needs the Administer Projects permission. Jira decides project by project and shows the reason for any refusal.
- Bulker does not deactivate users and does not remove them from project roles. Do that in Jira or in your identity provider.

## Read more

- [Bulker: features and use cases](../apps/bulker.md)
- [Change the project lead in many projects](change-project-lead-in-many-jira-projects.md)
- [Offboarding checklist for Jira admins](https://moy-apps.com/blog/jira-user-left-company-offboarding-admin-checklist?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Change a filter owner in bulk](https://moy-apps.com/blog/how-to-bulk-change-jira-filter-owner-and-sharing?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app.
