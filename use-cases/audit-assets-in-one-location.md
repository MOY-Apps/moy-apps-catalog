# Audit the assets of one office or location in Jira

A company with five offices does not want one list of 2,000 devices on every phone. Each person should count only the devices of their own site.

## Without an app

In Assets, save an AQL query for the location and look at the result list. The count itself happens outside Jira, so the list on the screen and the list of counted devices are two separate things, and you reconcile them by hand.

## With Scannix

1. Open **Apps > Scannix - Asset Inventory Audits for Jira** and click **Create audit**. Name it after the site, for example "Berlin 2026".
2. Choose the object schemas and, if you want, the object types.
3. In **Scope AQL**, narrow the audit to the site and click **Validate AQL**:

   ```
   objectType = "Laptop" AND "Location" = "Berlin Office"
   ```

4. Assign the person who works there. Click **Resolve scope**, then **Start audit**. The audit now has a fixed list of objects.
5. The assignee sees only this audit on the iPhone and scans the devices on site.
6. In the report, filter **Not scanned only** to see what is missing from this office.

![Scannix new audit form with object schemes, object types and the Scope AQL field with a Validate AQL button](../images/scannix/jira-new-audit.png)
*Scope AQL narrows the audit to one location.*

## Tips

- Replace `Location` with the name of your own attribute. Run the query in Assets first to see the count.
- Save the audit as a template for each site and start next year's audit from it.
- One audit can hold up to 10,000 objects. Split a bigger site by object type.

## Read more

- [Scannix: features and use cases](../apps/scannix.md)
- [Run a yearly inventory with QR codes](asset-inventory-with-qr-codes.md)
- [AQL for dates and inventory](https://github.com/MOY-Apps/jira-assets-aql-cookbook/blob/main/recipes/lifecycle.md)
- [How to run a physical asset audit in Jira](https://moy-apps.com/blog/how-to-run-physical-asset-audit-in-jira?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app.
