# Let customers edit their request on the Jira Service Management portal

A customer picks the wrong priority or makes a typo in the summary. To fix it, they write a comment and wait for an agent to change the field.

## Without an app

Jira Service Management lets agents edit a request. For customers, Atlassian describes a JSM form linked to Jira fields that can stay open for edits ([how to](https://support.atlassian.com/jira/kb/how-to-allow-customers-to-edit-the-jira-fields-of-their-portal-request-using-forms/)). Editing ordinary request fields on the portal is still an open request at Atlassian (JSDCLOUD-93). If a form is enough for you, use it.

## With Portal Suite

1. Open **Project settings > Apps > Public SLA** in the service project and scroll to **Editable fields**.
2. Search for a field and add it: summary, description, priority, labels, due date, dates, numbers, text, selects, checkboxes or links. Fields stay hidden until you enable them and click **Save**.
3. Optional: narrow a field by JQL or by user group, for example to open it only for requests of one type.
4. Keep the **Audit comment** switch on. It adds an internal comment to the request on every portal edit.
5. The customer opens the request on the portal and clicks **Edit request**. The description accepts Markdown.

![Edit request dialog on the portal with summary, description, priority, labels and due date fields and a Save button](../images/portal-suite/portal-suite-portal-edit.png)
*Customers change only the fields you enabled.*

## Tips

- Start with priority, due date and labels. Leave fields that drive your workflow closed.
- Customers can only edit requests they already see on the portal.
- Customers need no Jira licence.

## Read more

- [Portal Suite: features and use cases](../apps/portal-suite.md)
- [Portal Suite Extension 3.0](https://moy-apps.com/blog/portal-suite-extension-3-0?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app.
