# Find missing owners, serial numbers and duplicates in Jira Assets

An auditor picks ten devices from your inventory. Three have no owner, one has no serial number, and two records share the same serial number.

## Without an app

AQL finds empty attributes. Save one query per attribute and run them before the audit:

```
objectType = "Laptops" AND (Owner IS EMPTY OR "Serial Number" IS EMPTY)
```

The query does not say which attribute is blank, so show both as columns. AQL has no function that finds duplicate values. Atlassian has a [knowledge base article on duplicates](https://support.atlassian.com/jira/kb/find-duplicate-assets-using-aql/), and it works with values you already know. More queries are in the [AQL cookbook](https://github.com/MOY-Apps/jira-assets-aql-cookbook/blob/main/recipes/data-quality.md).

## With Assets Gadgets

1. Add the **Data quality** gadget and enter the AQL for the objects to check, for example `objectType = "Laptops"`.
2. Select **Add preset rules** to get rules for owner, serial number, status and location, or **Add rule** and choose **Is empty** or **Duplicates**.
3. Set **Critical from (violations)**. Tiles are green at 0, yellow below the threshold and red at or above it.
4. Click a red tile. The gadget shows the AQL to copy and the matching objects. For duplicates, open **Duplicate values**, then **Show objects**.

![Data quality gadget with tiles for empty serial numbers, empty owners and duplicate serials, and a list of the devices without an owner](../images/assets-gadgets/lic-quality.webp)
*14 of 24 devices have no owner, and one serial number appears twice.*

## Tips

- A gadget holds up to 12 rules. A rule on an attribute that does not exist shows **Could not check**.
- Keep the gadget on the team dashboard, not only before the audit. The tiles turn red when records slip.
- After the clean-up, count the devices on site with [Scannix](asset-inventory-with-qr-codes.md).

## Read more

- [Assets Gadgets: features and use cases](../apps/assets-gadgets.md)
- [SOC 2 asset inventory evidence: what auditors ask for](https://moy-apps.com/blog/soc-2-asset-inventory-evidence?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Asset inventory for GDPR Article 32](https://moy-apps.com/blog/asset-inventory-gdpr-article-32?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app.
