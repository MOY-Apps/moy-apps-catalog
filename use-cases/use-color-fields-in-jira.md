# Use color fields in Jira to keep brand colors consistent

A design or marketing team collects colors on work items: brand colors, banner backgrounds, approved palettes. People type "green", "#0d4a42" or "rgb(13,74,66)", and nobody can search for one format.

## Without an app

A text field accepts anything. To check a hex code, add a **Regular Expression Check** validator to one workflow transition (text fields only, see [Atlassian](https://support.atlassian.com/jira/kb/how-to-limit-the-number-of-digits-in-a-custom-field/)). That checks one step, and nobody sees a swatch.

## With RegEx Custom Fields

1. Create a custom field of the type **Color** for one color, or **Multi Color** for several. A Multi Color field holds up to 100 colors.
2. Open **Contexts and default values > Edit custom field config**.
3. Under **Allowed formats**, tick the formats you accept: HEX, RGB, RGBA or CMYK. For a brand book, keep only HEX. Click **Save**.
4. On the work item, people pick a color on the palette (hue, brightness, opacity) or type the value. Each color shows as a swatch with its code.

Jira then rejects colors in other formats from the API and from automation too.

![Allowed formats setting of a color field with checkboxes for HEX, RGB, RGBA and CMYK](../images/regex-custom-fields/regex-autumn26-color-formats.png)
*Allow only the formats you need.*

## Tips

- RGBA is the only format with transparency. A transparent color is always saved as RGBA.
- Search with JQL on `.Hex`, `.Format` or `.Value` of the field. Automation has smart values for each form of the color.
- For plain text that must look like a hex code, a Regex Custom Field with the template "Hex Color" does the check.

## Read more

- [RegEx Custom Fields: features and use cases](../apps/regex-custom-fields.md)
- [Check the format of a Jira field](validate-jira-field-format.md)
- [What is new in RegEx Custom Fields, autumn 2026](https://moy-apps.com/blog/regex-custom-fields-release-notes-autumn-2026?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app.
