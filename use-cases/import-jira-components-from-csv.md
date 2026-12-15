# Import Jira components from a CSV file

A migration or a new product brings a long list of components in a spreadsheet. Entering them one by one takes an afternoon. Atlassian Community has questions like "Automatically create components (70+ in one project)".

## Without an app

Jira's component page has no import. The usual ways are the REST API with a script, or an automation rule that creates one component per run. Both need someone who knows how to build them.

## With Components, Versions & Releases Manager

1. Prepare the file in a spreadsheet. Save it as `.csv` with these columns:

```
name,description,leadAccountId,assigneeType
Billing,"Invoices, receipts and taxes",,PROJECT_DEFAULT
Search,"The ""fast"" one",,COMPONENT_LEAD
Web,,,PROJECT_LEAD
Archive,Old files,,UNASSIGNED
```

2. Open the project, then **Apps > Manage Components/Releases**. You need the **Manage Components** permission.
3. On the **Components** tab click **Import CSV** and choose the file.
4. Read the preview: it lists every component that will be created.
5. Confirm the import.

Rules for the file:

- Only `name` is required. The header row is optional.
- `assigneeType` is `PROJECT_DEFAULT`, `COMPONENT_LEAD`, `PROJECT_LEAD` or `UNASSIGNED`.
- `leadAccountId` is the Atlassian account ID of the lead. Leave it empty if you do not know it.
- A value with commas, quotes or line breaks goes in double quotes. A quote inside a value is written twice.

The import is documented for components only. For versions, use a [template](standard-components-and-versions-for-new-jira-projects.md).

## Tips

- Run a test with five rows first.
- Check the preview for typos in names. Teams search by name.
- After the import, set leads for all rows at once: tick the components and click **Edit leads**.
- Find issues that still have no component with `project = ABC AND component IS EMPTY`.

## Read more

- [Components, Versions & Releases Manager: features and use cases](../apps/component-version-manager.md)
- [Let teams manage components without admin rights](manage-components-without-admin.md)

MOY Apps makes this app.
