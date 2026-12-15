# Check the format of a Jira field

People enter "INV 123", "inv-000123" and "Invoice 123". Finance searches for INV-000123 and finds nothing.

## Without an app

- In a workflow, add the **Regular Expression Check** validator to a transition.
- In a Jira Service Management form, set **Must match pattern** for a text question.

Both check the value at one moment. Someone can change it later.

## With RegEx Custom Fields

1. Create a **Regex Custom Field**. For numbers, use **Number Regex Custom Field**.
2. Open **Contexts and default values > Edit custom field config**.
3. Under **Regular expression**, enter the pattern `^INV-[0-9]{6}$`. Start with `^` and end with `$`, so the whole value has to match. The syntax is JavaScript, without slashes and flags.
4. Write an **Error message shown to people** with an example: "Use the format INV-000123".
5. Test a good and a bad value in **Try it**, then click **Save**.

Templates for phone numbers, e-mail addresses, dates, URLs and IPv4 addresses are on the same page. **Write it with Rovo** turns a description into a pattern if Rovo is on your site. Nothing is saved until you click **Save**.

![Settings of a Regex Custom Field with the pattern, the error message, the Try it check, the Rovo generator and a list of templates](../images/regex-custom-fields/regex-autumn26-regex-settings.png)
*Pattern, message, test box and templates on one page.*

The field checks the value on the work item, on the portal, in bulk edit, through REST and in automation. An empty value is always allowed. Use Jira's required setting to force a value.

## Tips

- Show the expected format in the error message.
- Do not make the pattern too strict. A supplier may use a format you do not know.
- Clean the old values before you switch the check on.
- A pattern checks the format only. `^\d{4}-\d{2}-\d{2}$` accepts 2026-99-99.
- For the same field in two projects with different rules, add a second context.

## Read more

- [RegEx Custom Fields: features and use cases](../apps/regex-custom-fields.md)
- [Prevent duplicate contract IDs or serial numbers](prevent-duplicate-contract-ids-in-jira.md)
- [35 tested patterns for Jira](https://github.com/MOY-Apps/jira-regex-patterns)

MOY Apps makes this app.
