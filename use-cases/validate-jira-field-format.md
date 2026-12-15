# Check the format of a Jira field

People enter "INV 123", "inv-000123" and "Invoice 123". Finance searches for INV-000123 and finds nothing.

## Without an app

- In a workflow, add the **Regular Expression Check** validator to a transition.
- In a Jira Service Management form, set **Must match pattern** for a text question.

Both check the value at one moment. Someone can change it later.

## With RegEx Custom Fields

1. Create a **Regex Custom Field**.
2. Enter the pattern `^INV-[0-9]{6}$`.
3. Write an error message with an example: "Use the format INV-000123".
4. Test a good and a bad value and save.

The field checks the value on the issue, on the portal, in bulk edit, through REST and in automation.

## Tips

- Show the expected format in the error message.
- Do not make the pattern too strict. A supplier may use a format you do not know.
- Clean the old values before you switch the check on.

## Read more

- [RegEx Custom Fields: features and use cases](../apps/regex-custom-fields.md)
- [35 tested patterns for Jira](https://github.com/MOY-Apps/jira-regex-patterns)

MOY Apps makes this app.
