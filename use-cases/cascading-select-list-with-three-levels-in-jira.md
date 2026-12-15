# Create a cascading select list with three or more levels in Jira

Routing depends on region, country and city. Jira's own cascading field has two levels, so teams add a third field and the values start to contradict each other.

## Without an app

Use the native cascading select list for two levels. For a third level, add a separate field and keep the options in sync by hand. Atlassian lists support for more levels as JRACLOUD-7936, status "Gathering Interest".

## With RegEx Custom Fields

1. Create a custom field of the type **Cascading Select List**.
2. Open **Contexts and default values > Edit custom field config**.
3. Click **Paste a list** and paste one option per line, indented under its parent:

   ```
   Europe
     Germany
       Berlin
       Munich
     France
       Paris
   North America
     United States
       New York
   ```

4. Optional: switch on **People must choose down to the last level**. Click **Save**.
5. Use **Search options**, **Expand all** and **Collapse all** to work on a large tree. Drag a row to move it with everything under it.

The tree can have 10 levels and 1,000 options. The same option name cannot appear twice under one parent.

![Settings of a Cascading Select List with a tree of regions, countries and cities, a Paste a list button and JQL examples](../images/regex-custom-fields/regex-autumn26-cascade-tree.png)
*The whole option tree on one page, with JQL examples on the right.*

## Tips

- Search by level. Replace `Location` with your field name:

  ```
  "Location.Level2" = Germany
  "Location.Path" = Berlin
  "Location.Value" = "Europe › Germany › Berlin"
  ```

- A renamed option is offered under its new name. Work items keep the old name until someone edits them. Removing an option does not make existing work items invalid.
- The "last level" rule is checked only when a person picks the value.

## Read more

- [RegEx Custom Fields: features and use cases](../apps/regex-custom-fields.md)
- [What is new in RegEx Custom Fields, autumn 2026](https://moy-apps.com/blog/regex-custom-fields-release-notes-autumn-2026?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app.
