# Find the AI coding agent that waits for permission

Four developers run Claude Code, Codex or Cursor in parallel. One agent asked "May I run this command?" and has been waiting for an hour, in a terminal on a laptop that is closed or buried under other windows. Nobody sees it. Developers ask for exactly this in the [Claude Code issue tracker](https://github.com/anthropics/claude-code/issues/36885): a notification when the agent waits for input.

## Without an app

Each agent shows its prompt in its own terminal or editor window. Claude Code has its own agent view for background sessions on one machine. Atlassian's agents dashboard covers agents that are started from Jira and, with extra setup, local ones ([Atlassian](https://support.atlassian.com/jira-software-cloud/docs/use-the-agents-dashboard/)). For one developer with one agent this is enough.

## With Agent Office

Set-up once: grant **Agent Office - View** and **Agent Office - Use** in the permission scheme, then connect each computer ([steps](link-ai-agent-sessions-to-jira-issues.md)).

1. Open **Apps > Agent Office** in Jira. The page shows one card per project office you may see. At the top, the total **waiting for a person** turns orange when anyone waits.
2. Set the **Status** filter to **Needs attention**. Only offices with a waiting agent remain, and they come first.
3. Click **Open office** on the card.
4. Look for the character with a **raised hand**. In the session list at the top right, waiting sessions are first and highlighted. Each row shows the agent, the session name, the work item, the branch and the last activity.
5. Answer the prompt in the agent itself. Agent Office shows the state and does not answer for you.

If a subagent waits, the row of its parent session is highlighted. Click **history** on a row to see that session in the **Timeline**.

## Tips

- Keep **Apps > Agent Office** open in a pinned browser tab on a team screen.
- A character that rests on the couch has finished its turn and waits for the next instruction. Only the raised hand means a prompt for you.
- If an agent was killed (terminal closed, computer asleep), its character rests after 2 minutes of silence and leaves after 30 minutes.
- The guide describes no email or push alert. Someone has to look.

## Read more

- [Agent Office: features and use cases](../apps/agent-office.md)
- [Link AI agent sessions to Jira issues](link-ai-agent-sessions-to-jira-issues.md)

MOY Apps makes this app.
