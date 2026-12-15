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

In Jira, open **Apps > Scannix - Asset Inventory Audits for Jira** and click **Create audit**. Choose the object schemas and object types, pick the people who will scan, then click **Resolve scope** and **Start audit**. Staff open **Audit > Select audit** on the iPhone, scan and press **Send**. At the end, close the audit and download the report. Step by step: [yearly inventory with QR codes](../use-cases/asset-inventory-with-qr-codes.md).

![Scannix new audit form in Jira with object schemes, object types, Scope AQL and a Resolve scope button](../images/scannix/jira-new-audit.png)
*Create an audit: schemas, object types and an optional AQL scope.*

### Count one office at a time

Enter the location in **Scope AQL**, click **Validate AQL**, and assign the person who works in that office. Each office gets its own audit, its own status in the audit list and its own report. Details and queries: [audit the assets of one location](../use-cases/audit-assets-in-one-location.md).

![Scannix audit list in Jira with Draft, Active and Closed audits, object counts, schemas and assignees](../images/scannix/jira-audit-list.png)
*One audit per office, with status, object count and assignees.*

### Check returned equipment at offboarding

Create an audit whose scope is the devices of one person, for example `Owner = "Jane Doe"`, and scan them at handover. After the scan, the phone can show the object attributes, if you allow it. Whatever stays unscanned was not returned.

![Asset details screen in the Scannix iPhone app with the scan time and attributes of one laptop](../images/scannix/asset-details-framed.png)
*After a scan the phone shows the object and its attributes.*

### Repeat the inventory every quarter

Save the audit as a template. Then add a scheduled Jira Automation rule with the action **Scannix: Create audit from template**. A second action, **Scannix: Set audit status**, starts or closes an audit. Details: [create audits with a Jira Automation rule](../use-cases/automate-asset-audits-with-jira-automation.md).

![Jira Automation rule with a weekly schedule and the action Scannix: Create audit from template](../images/scannix/jira-automation.png)
*A scheduled rule creates the next audit from a template.*

### Collect evidence for ISO 27001 or SOC 2

Each scan is recorded with the object, the person and the time, and the report exports to CSV. A series of dated audits shows an auditor that the inventory was checked on schedule. Scannix helps you collect the evidence, it does not certify you. See [asset inventory evidence for ISO 27001 and SOC 2](../use-cases/iso-27001-soc-2-asset-inventory-evidence.md).

![Scannix audit report in Jira listing objects with scan time and the person who scanned them](../images/scannix/jira-audit-report.png)
*The audit report lists who scanned each object and when.*

### Check one device in a storeroom

Under **Configure > Free scan**, tick **Allow free scan in the mobile app** and choose the schemas that may be scanned. A technician then selects **Free Scan** on the phone, scans a device and sees its data. The options **Update scanned date on free scan** and **Show object data in free scan** control what happens next.

![Free scan tab of the Scannix mobile scan settings with the allowed schemas and two options for the scanned date and object data](../images/scannix/jira-scan-settings.png)
*Free scan settings: which schemas may be scanned and what the phone shows.*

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
- [Use case: audit the assets of one location](../use-cases/audit-assets-in-one-location.md)
- [Use case: create audits with a Jira Automation rule](../use-cases/automate-asset-audits-with-jira-automation.md)
- [Use case: asset inventory evidence for ISO 27001 and SOC 2](../use-cases/iso-27001-soc-2-asset-inventory-evidence.md)

MOY Apps makes this app. Questions: [support portal](https://moy-apps.atlassian.net/servicedesk/customer/portal/2). Need something the app does not do? We also build [custom Atlassian apps](../services/custom-development.md). Atlassian, Jira and Confluence are trademarks of Atlassian.
