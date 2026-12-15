# Collect asset inventory evidence for ISO 27001 or SOC 2

An auditor asks who verified a laptop and when. A spreadsheet with a column "found" cannot answer that.

## Without an app

Jira Assets holds the inventory and the owner of each object, so the list itself is in place. What is missing is proof that someone checked the objects on a schedule. You can add a "last checked" date attribute and update it by hand, but the date does not say who checked, and the history of earlier checks is lost when the value is overwritten.

## With Scannix

1. Create an audit in Jira and choose the schemas, object types and, if needed, a Scope AQL.
2. Assign the people who will scan. Click **Resolve scope** and **Start audit**.
3. They scan the objects with the iPhone app. Each scan stores the object, the person and the time.
4. Close the audit. In **View report**, open **Objects in scope** and click **Download CSV**. The file has one row per object with the scan time and the scanner.
5. Repeat on your control cadence. A series of closed audits shows that the check ran in every cycle and was not rushed before the audit.

![Scannix audit report in Jira listing objects, scan time and scanner, with a Download CSV button](../images/scannix/jira-audit-report.png)
*The report lists each object with the time and the person who scanned it.*

## Tips

- Keep each closed audit and its CSV. One export per cycle is the evidence for the whole period.
- Use **Not scanned only** in the report to list the gaps, and follow up on them before you close the audit.
- Scannix collects evidence. It does not certify you or make you compliant: that stays with your auditor.

## Read more

- [Scannix: features and use cases](../apps/scannix.md)
- [Create audits with a Jira Automation rule](automate-asset-audits-with-jira-automation.md)
- [ISO 27001 asset inventory in Jira](https://moy-apps.com/blog/iso-27001-asset-inventory-jira?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [SOC 2 asset inventory evidence](https://moy-apps.com/blog/soc-2-asset-inventory-evidence?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Asset inventory for GDPR Article 32](https://moy-apps.com/blog/asset-inventory-gdpr-article-32?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app.
