# RegEx Custom Fields for Jira

RegEx Custom Fields adds 14 field types to Jira and Jira Service Management. They check the format of a value, refuse duplicates, show a sensitive value only to chosen people, offer lists up to ten levels deep, and let people pick work items and versions.

| | |
| --- | --- |
| Works with | Jira Cloud and Jira Service Management, including the portal |
| Install | [Atlassian Marketplace](https://marketplace.atlassian.com/apps/1237076) |
| Product page | [moy-apps.com](https://moy-apps.com/apps/regex?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog) |
| User guide | [Documentation](https://moy-apps.atlassian.net/wiki/spaces/Info/pages/55312385) |

## Who it is for

- Finance and procurement teams that match tickets to invoices and orders
- HR, legal and healthcare teams that keep one confidential value on a normal ticket
- Repair centres and IT teams that work with serial numbers
- Logistics and support teams that sort requests by region, country and city

## Problems it solves

- "INV 123", "inv-000123" and "INV-000123" are all in the same field, and search finds only one.
- Two tickets have the same serial number, and nobody notices.
- A salary or contract value is visible to everyone who can open the ticket.
- Jira's cascading list stops at two levels.

## What it does

- **Regex and Number Regex field:** a pattern, your own error message, a test box and templates. Rovo can write the pattern for you.
- **Unique Value field:** refuses a value that is already used in the project, on the site or in a JQL result, and names the ticket that has it.
- **Secured fields:** text, number, date, list and user. You choose who can see and who can edit.
- **Cascading Select List:** up to 10 levels and 1,000 options, with paste from a list and JQL for each level.
- **Color fields, Work Item Picker and Version Picker,** also across projects.

## Use cases

### Keep invoice numbers in one format

Create a **Regex Custom Field**, open **Contexts and default values > Edit custom field config** and enter `^INV-[0-9]{6}$` under **Regular expression**. Write the message people will read, for example "Use the format INV-000123", check a good and a bad value with **Try it** and click **Save**. Other formats are refused on the work item, in the portal, in bulk edit, through REST and in automation. More: [check the format of a Jira field](../use-cases/validate-jira-field-format.md).

![Invoice number field on a Jira work item with a red error message that gives the expected format](../images/regex-custom-fields/regex-autumn26-regex-error.png)
*The admin's own message appears under the field.*

### Allow one work item per contract ID or serial number

Create a **Unique Value Field** and choose the **Scope**: **In the issue's project**, **On the whole site** or **Among issues matching a JQL query**. A second work item with the same value is refused, and the message names the work item that already has it. Upper and lower case and spaces at the ends do not make a value new. The check runs when a person enters the value, not for imports, REST, automation or bulk edit. See [prevent duplicate contract IDs](../use-cases/prevent-duplicate-contract-ids-in-jira.md).

![Contract ID field on a Jira work item with the message that the value is already used in SHOP-15](../images/regex-custom-fields/regex-autumn26-unique-duplicate.png)
*The duplicate is named under the field.*

### Show a contract value only to legal and finance

Create a **Secured Number Field** and fill in **Who can view** and **Who can edit**. Everyone else sees "Restricted" or no field at all. The value does not appear in search, exports or notifications. **Restrict on this issue** narrows access on one work item, and **History** shows who changed the value. See [hide a sensitive value on a work item](../use-cases/hide-a-sensitive-value-on-a-jira-work-item.md).

![Four secured fields on a Jira work item, each with a lock, the buttons Restrict on this issue and History](../images/regex-custom-fields/regex-autumn26-secured-fields.png)
*Each secured field shows who can see it.*

### Region, country and city in one field

Create a **Cascading Select List** and use **Paste a list**: one option per line, indented by level. Optionally switch on **People must choose down to the last level**. Search by level afterwards. Details: [a cascading list with three levels](../use-cases/cascading-select-list-with-three-levels-in-jira.md).

![Delivery region field on a Jira work item with Europe and Germany chosen and the third list open](../images/regex-custom-fields/regex-autumn26-cascade-levels.png)
*People choose level by level.*

### Keep brand colors in an approved format

Create a **Color** or **Multi Color** field. People pick from a palette or type a value, and under **Allowed formats** you tick HEX, RGB, RGBA or CMYK. A Multi Color field holds up to 100 colors. See [color fields in Jira](../use-cases/use-color-fields-in-jira.md).

![Approved colors field on a Jira work item with three colors chosen and a palette with HEX, RGBA and CMYK inputs](../images/regex-custom-fields/regex-autumn26-color-picker.png)
*A palette on the work item, with the code of each color.*

### Pick a release or a related work item from a list

Create a **Version Picker** and choose the projects whose versions can be picked. People can then select only real versions, not type a name. A **Work Item Picker** or **Multi Work Item Picker** works the same way: enter a **Base JQL filter** and **Projects**, and **Resulting filter** shows the combined query. People see only work items they may see.

![Jira work item with fields for invoice number, contract ID, brand colors, a linked work item and a target release](../images/regex-custom-fields/regex-autumn26-work-item.png)
*Depends on and Target release are picker fields.*

## Ready to use

**Patterns**

| Value | Pattern |
| --- | --- |
| Invoice INV-000123 | `^INV-[0-9]{6}$` |
| Asset tag LT-1015 | `^LT-[0-9]{4,6}$` |
| International phone | `^\+[1-9][0-9]{7,14}$` |
| German VAT number | `^DE[0-9]{9}$` |

All 35 patterns with examples: [jira-regex-patterns](https://github.com/MOY-Apps/jira-regex-patterns).

**JQL for the cascading list**

```
"Delivery region.Level2" = Germany
```

**A list to paste into the cascading field**

```
Europe
  Germany
    Berlin
    Hamburg
  France
    Paris
North America
  Canada
    Toronto
```

## When Jira is enough

- The format matters only at one workflow step. Use the built-in **Regular Expression Check** validator.
- The data comes in through a Jira Service Management form. Text questions have **Must match pattern**.
- Two levels are enough. Use Jira's own cascading list.
- The whole ticket is confidential. Use issue security.

## FAQ

**Which regex syntax does it use?**
JavaScript syntax without slashes and flags. Start with `^` and end with `$`, so the whole value has to match.

**Does it work on the customer portal?**
Yes, the fields work in Jira Service Management request forms.

**Can I search the fields with JQL?**
Yes. Regex and unique fields support exact search. Secured fields can only be searched for empty or not empty.

## Related guides

- [jira-regex-patterns: 35 tested expressions](https://github.com/MOY-Apps/jira-regex-patterns)
- [What is new in RegEx Custom Fields, autumn 2026](https://moy-apps.com/blog/regex-custom-fields-release-notes-autumn-2026?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Use case: check the format of a field](../use-cases/validate-jira-field-format.md)
- [Use case: prevent duplicate contract IDs](../use-cases/prevent-duplicate-contract-ids-in-jira.md)
- [Use case: hide a sensitive value on a work item](../use-cases/hide-a-sensitive-value-on-a-jira-work-item.md)
- [Use case: a cascading list with three levels](../use-cases/cascading-select-list-with-three-levels-in-jira.md)
- [Use case: color fields in Jira](../use-cases/use-color-fields-in-jira.md)

MOY Apps makes this app. Questions: [support portal](https://moy-apps.atlassian.net/servicedesk/customer/portal/2). Need something the app does not do? We also build [custom Atlassian apps](../services/custom-development.md). Atlassian, Jira and Confluence are trademarks of Atlassian.
