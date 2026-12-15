# Run a yearly inventory with QR codes

Once a year, someone walks through the office with a printed list. Afterwards, another person types the result into Jira.

## Without an app

Print QR codes in Assets with **Bulk actions > Print QR codes**. Open each object with the Jira mobile app and change a "last checked" date. After the count, this query finds what is missing:

```
objectType = "Laptops" AND ("Last checked" IS EMPTY OR "Last checked" < now(-30d))
```

This works well for a few dozen devices.

## With Scannix

1. Create an audit in Jira, choose the object types and limit it to one location.
2. Assign the people who will scan.
3. Click **Resolve scope** and **Start audit**.
4. People open **Audit > Select audit** on an iPhone or iPad, scan the codes, also without internet, and press **Send**. The phone shows how many objects are sent, pending and left.
5. Close the audit, click **View report** and download the list of scanned and missing devices with **Download CSV**.

![Scannix iPhone app showing an audit with 2 of 4 objects sent, a list of devices and the Send and Add manually buttons](../images/scannix/audit-progress-framed.png)
*The audit on the phone: sent, pending and left counters.*

## Tips

- Count one location at a time.
- Do a test with ten devices to find bad labels.
- Save the audit as a template for next year, or [create it by rule](automate-asset-audits-with-jira-automation.md).
- A label that does not scan can be entered with **Add manually** and the object key, for example `PREFIX-123`.

## Read more

- [Scannix: features and use cases](../apps/scannix.md)
- [Audit the assets of one office or location](audit-assets-in-one-location.md)
- [Collect asset inventory evidence for ISO 27001 or SOC 2](iso-27001-soc-2-asset-inventory-evidence.md)
- [How to run a physical asset audit in Jira](https://moy-apps.com/blog/how-to-run-physical-asset-audit-in-jira?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [ISO 27001 asset inventory in Jira](https://moy-apps.com/blog/iso-27001-asset-inventory-jira?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [AQL for dates and inventory](https://github.com/MOY-Apps/jira-assets-aql-cookbook/blob/main/recipes/lifecycle.md)

MOY Apps makes this app.
