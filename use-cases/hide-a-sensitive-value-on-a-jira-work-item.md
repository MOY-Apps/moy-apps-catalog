# Hide a sensitive value on a Jira work item

A work item should stay open for the team, but one field holds a contract value, a salary or a risk rating that only a few people may read.

## Without an app

Issue security hides the whole work item from people outside the level. There is no native setting that shows one field to some people and not to others. Atlassian tracks this as JRACLOUD-69298, status "Gathering Interest". If the whole work item is confidential, use issue security.

## With RegEx Custom Fields

1. Create a secured field: **Secured Text Field**, **Secured Number Field**, **Secured Date Field**, **Secured Select List** or **Secured User Picker**.
2. Open **Contexts and default values > Edit custom field config**.
3. Under **Who can view**, tick the project permission **View secured fields**, add names under **Also these people**, or both. Do the same under **Who can edit**. If both are empty, everyone who can see the work item can read the field.
4. Under **People without access see**, choose **Restricted** with a lock, or nothing. Click **Save**.
5. Grant **View secured fields** and **Edit secured fields** in **Project settings > Permissions**. Editors also need **Edit issues**, viewers **Browse projects**.

![Settings of a secured field with Who can view, Who can edit, the permissions View secured fields and Edit secured fields, and People without access see](../images/regex-custom-fields/regex-autumn26-secured-access.png)
*Access is set per field: a project permission, named people, or both.*

## Tips

- **Restrict on this issue** narrows access on one work item. It never widens it.
- **History** records who changed the value or the access. Viewing is not recorded. Entries are kept for 365 days.
- Fill in secured fields on the work item itself. Create and transition screens show a note instead of an input.
- The value does not appear in search, exports, webhooks, automation or notifications. JQL can only test `is EMPTY` and `is not EMPTY`.

## Read more

- [RegEx Custom Fields: features and use cases](../apps/regex-custom-fields.md)
- [What is new in RegEx Custom Fields, autumn 2026](https://moy-apps.com/blog/regex-custom-fields-release-notes-autumn-2026?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app.
