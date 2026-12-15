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
4. People scan the codes with an iPhone or iPad, also without internet, and press **Send**.
5. Close the audit and download the list of scanned and missing devices.

## Tips

- Count one location at a time.
- Do a test with ten devices to find bad labels.
- Save the audit as a template for next year.

## Read more

- [Scannix: features and use cases](../apps/scannix.md)
- [How to run a physical asset audit in Jira](https://moy-apps.com/blog/how-to-run-physical-asset-audit-in-jira?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [ISO 27001 asset inventory in Jira](https://moy-apps.com/blog/iso-27001-asset-inventory-jira?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [AQL for dates and inventory](https://github.com/MOY-Apps/jira-assets-aql-cookbook/blob/main/recipes/lifecycle.md)

MOY Apps makes this app.
