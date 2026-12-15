# Link AI coding agent sessions to Jira issues

A reviewer opens a work item with a large change and asks: did an AI agent write this, and which one? The sessions ran on a developer's computer. Jira knows nothing about them unless someone writes it into a comment.

## Without an app

Add a label or a comment by hand after each session, or agree on a note in the pull request. Atlassian's agents dashboard lists sessions of agents that were started from Jira ([Atlassian](https://support.atlassian.com/jira-software-cloud/docs/use-the-agents-dashboard/)). It does not cover every local setup.

## With Agent Office

**Set-up, once per project and per computer**

1. A Jira admin opens **Project settings > Permissions**, clicks **Actions > Edit permissions** and grants **Agent Office - View** (for example to the role *Users*) and **Agent Office - Use** (to developers). The permissions are in the group **Other**, and they start granted to nobody.
2. A developer opens the project's **Agent Office** tab and clicks **Connect agent**. Name the machine, choose the scope **This project only**, choose an expiry and click **Create token**. The token is shown once.
3. Click **Copy prompt** and paste it into the agent, or run the commands from the dialog. The computer needs Node.js 18 or newer:

```
npm install -g @moy-apps/agent-office
agent-office connect '<address from the dialog>' --token '<token>'
agent-office install claude
```

Instead of `claude` you can use `codex`, `cursor`, `rovo` or `openclaw`.

**Every day**

4. Create the git branch with the issue key in its name, for example `feature/ABC-123-fix-login`. Start a new agent session on that branch. Agents read their hooks when a session starts.
5. Open ABC-123. In the right-hand column, the **AI Agents** panel (often below **Automation**) lists the sessions, live and ended. Subagents sit under their session. If the panel is not visible, open the **Apps** menu next to **+** under the title and choose **AI Agents**. In newer versions the panel appears as an **Agent Office** card.
6. Click **Open office** to see the project office, **Timeline** and **Analytics**.

## Tips

- Any issue key in the branch name counts. A key with a typo is ignored, and the session stays unlinked.
- Unlinked sessions are shown only to the person who connected the machine and to Jira administrators.
- With a **This project only** token, sessions on issues of another project arrive without an issue.
- Sessions are shown only to people who can see the issue.
- One issue, one branch, one agent session keeps the panel readable.

| Branch | Issue |
| --- | --- |
| `feature/ABC-123-fix-login` | ABC-123 |
| `bugfix/SHOP-77-empty-cart` | SHOP-77 |

## Read more

- [Agent Office: features and use cases](../apps/agent-office.md)
- [Find the AI agent that waits for permission](find-the-ai-agent-waiting-for-permission-in-jira.md)

MOY Apps makes this app.
