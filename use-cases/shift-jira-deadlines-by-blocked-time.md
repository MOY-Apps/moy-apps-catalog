# Shift Jira deadlines by the time a work item was blocked

A work item sits in Blocked for a week, returns to In Progress and shows up as overdue, because its planned end date never moved. Someone fixes the date by hand, again and again.

## Without an app

Two Jira Automation rules do the job, and they run without UPEJ. A rule cannot read the status history (`{{issue.changelog}}` is empty inside a rule), so it must record the start of the pause itself, in a helper field or in an issue entity property. A property adds no field to screens or exports. UPEJ only helps you see and test the stored value.

## With UPEJ

1. **Rule 1.** Trigger **Work item transitioned**, to Blocked and Hold. Add **Create variable** `time` = `{{now.toDays}}`, then **Set entity property** on the Issue: key `pause_start`, value `{{time}}`.
2. **Rule 2.** Trigger **Work item transitioned**, from Blocked and Hold. Condition: **Planned end date is not empty**. Add **Create variable** `formula`:

   ```
   {{issue.customfield_10236.plusBusinessDays(issue.customfield_10236.diff(issue.customfield_10236.plusDays(now.toDays.minus(issue.properties.pause_start))).businessDays)}}
   ```

3. Add **Edit work item fields**: set **Planned end date** to `{{formula}}`.
4. Test with UPEJ: open **Issue properties**, enter the key and click **Load properties**. Check that `pause_start` is a number. Edit it to a date a few days back, move the item out of Blocked and see the new deadline.

![Jira Automation rule with a condition, a variable holding the business-day formula and the action Edit work item fields for Planned end date](../images/upej/upej-rule2-formula.png)
*Rule 2 computes the shift in business days and edits the planned end date.*

## Tips

- `customfield_10236` is the Planned end date field of one site. Look up your own ID under **Settings > Issues > Custom fields**.
- Store the day as a number. A date string written to a property cannot be read back reliably by `.diff()`.
- Weekends do not count. A week in Blocked moves the deadline by five business days.

## Read more

- [Universal Properties Editor: features and use cases](../apps/universal-properties-editor.md)
- [Store a value on a work item for automation](store-a-value-on-a-jira-work-item-for-automation.md)
- [Shift a deadline by the time an issue was blocked](https://moy-apps.com/blog/how-to-shift-deadlines-by-blocked-time-jira?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app.
