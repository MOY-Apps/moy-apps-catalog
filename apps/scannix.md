# Scannix: asset inventory for Jira

Scannix is a stocktaking app for Jira Assets. You plan an inventory in Jira, your colleagues scan QR codes with an iPhone or iPad, and Jira shows what was found and what is missing.

| | |
| --- | --- |
| Works with | Jira Cloud with Assets, iPhone and iPad |
| Languages | iOS app in English, German, Russian and Spanish |
| Install | [Atlassian Marketplace](https://marketplace.atlassian.com/apps/3571975732) |
| Product page | [moy-apps.com](https://moy-apps.com/apps/scannix?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog) |
| User guide | [Documentation](https://moy-apps.atlassian.net/wiki/spaces/Info/pages/295075842) |

## Who it is for

- Companies that count IT equipment once a year
- Businesses with several offices, shops or warehouses
- Schools, hospitals and public bodies with shared devices
- Teams that collect evidence for an ISO 27001 or SOC 2 audit

## Problems it solves

- The inventory is in Jira Assets, but the count happens in a spreadsheet.
- A cell that says "found" does not show who checked the device or when.
- Devices stay in the system after someone has left the company.
- The next count starts from zero again.

## What it does

- **Audits:** choose schemas, object types and an AQL scope, assign people and start.
- **iPhone and iPad app:** scan QR codes or type an object key. Works offline and sends later. In English, German, Russian and Spanish.
- **Report:** coverage, scanned and missing objects, CSV export and ready AQL.
- **Scan date in Assets:** each scan updates a date attribute that you choose.
- **Templates and Jira Automation:** repeat the same inventory every quarter.
- **Free scan:** check a single device in a storeroom without an audit.

## Use cases

### Count all IT equipment once a year

Create an audit, choose the object types, pick the people, click **Resolve scope** and **Start audit**. Staff scan and press **Send**. At the end, close the audit and download the report.

### Count one office at a time

Use the location in the scope: each office gets its own audit and its own report.

### Check returned equipment at offboarding

Create an audit with the devices of one person and scan them at handover. Whatever is not scanned was not returned.

### Repeat the inventory every quarter

Save the audit as a template and create the next one from a scheduled automation rule.

## Ready to use

**AQL for the audit scope**

| Inventory | Scope AQL |
| --- | --- |
| One office | `Location = "Berlin" AND "Asset Status" = "In Use"` |
| One person's devices | `Owner = "Jane Doe"` |
| Not checked for a year | `Scanned IS EMPTY OR Scanned < now(-365d)` |
| Storeroom | `"Asset Status" = "In Stock"` |

More: [AQL for dates and inventory](https://github.com/MOY-Apps/jira-assets-aql-cookbook/blob/main/recipes/lifecycle.md).

**Plan for a stocktake**

1. Two weeks before: clean the data. Every device needs an owner, a location and a status.
2. One week before: print QR codes in Assets (**Bulk actions > Print QR codes**) and label what has no code.
3. Choose one person per location and do a test with ten devices.
4. On the day: scan, send, and put devices without a record aside.
5. The day after: look for the missing devices and ask their owners.
6. Close the audit, export the report and correct Assets.

## When Jira is enough

- You have a few dozen devices. Open each one and change a "last checked" date.
- You only want to open an object from a label. Assets prints QR codes, and the Jira mobile app can open them.

## FAQ

**Do I need a special scanner?**
No. The camera of an iPhone or iPad with iOS 18.6 or later is enough.

**Does it work without internet?**
Yes. Scans stay on the device and are sent when it is online again.

**How many objects can one audit have?**
Up to 10,000.

## Related guides

- [How to run a physical asset audit in Jira](https://moy-apps.com/blog/how-to-run-physical-asset-audit-in-jira?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [ISO 27001 asset inventory in Jira](https://moy-apps.com/blog/iso-27001-asset-inventory-jira?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [SOC 2 asset inventory evidence](https://moy-apps.com/blog/soc-2-asset-inventory-evidence?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [App Store](https://apps.apple.com/us/app/scannix-assets-inventory-jira/id6784275393)
- [Use case: yearly inventory with QR codes](../use-cases/asset-inventory-with-qr-codes.md)

MOY Apps makes this app. Questions: [support portal](https://moy-apps.atlassian.net/servicedesk/customer/portal/2). Need something the app does not do? We also build [custom Atlassian apps](../services/custom-development.md). Atlassian, Jira and Confluence are trademarks of Atlassian.
