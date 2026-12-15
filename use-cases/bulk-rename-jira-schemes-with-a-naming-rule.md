# How to bulk rename Jira schemes, screens and filters with a naming rule

The admin screens are full of "Copy of Default Screen Scheme" and schemes nobody can place. You want every name to start with its project key.

## Without an app

Open each scheme, screen or filter in its own admin page and edit the name. Jira has no bulk rename and no way to check names against a rule.

## With Bulker

1. Open **Settings > Apps > Bulker > Rename** and choose the **Object type**: issue type, issue type screen, notification, issue security or permission schemes, screens, screen schemes, or filters.
2. In **Naming policy** enter a pattern such as `{key}: *` and a fallback token, then **Save policy**. The card shows how many objects are off policy.
3. Click **Select the N off policy**, then **Build a rule from this policy** and **Continue**.
4. Check the preview. Rows can be marked **Name taken**, **Duplicate** or **Too long**; fix those first.
5. Click **Rename N**.

![Rename preview in Bulker for four filters with their current names and the new names with a SUP prefix](../images/bulker/rename-preview.png)
*Current name and new name, nothing changes until you confirm.*

## Tips

| Object | Policy | Result |
| --- | --- | --- |
| Scheme of one project | `{key}: *` | `CP: Kanban Issue Type Scheme` |
| Scheme used by many projects | `GLOBAL: *` | `GLOBAL: Standard Permission Scheme` |

- Find and replace is literal text, not a regular expression. It removes `Copy of ` from many names in one run.
- The policy counter is not available for filters. Use a prefix or find-and-replace rule there.
- Workflows, boards, field configurations and dashboards cannot be renamed here.
- Undo covers the last three runs per object type for 30 days.

## Read more

- [Bulker: features and use cases](../apps/bulker.md)
- [How to bulk rename schemes, screens and filters](https://moy-apps.com/blog/how-to-bulk-rename-jira-schemes-screens-and-filters?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Naming convention for schemes, screens and filters](https://moy-apps.com/blog/jira-naming-convention-for-schemes-screens-and-filters?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app.
