# Agent Office for Jira

Agent Office shows the AI coding agents of your team inside Jira. You see who is working on which issue, which agent is waiting for an answer, and what was done. It supports Claude Code, Codex CLI, Cursor, Rovo CLI and OpenClaw.

| | |
| --- | --- |
| Works with | Jira Cloud |
| Install | [Atlassian Marketplace](https://marketplace.atlassian.com/apps/837547658) |
| Product page | [moy-apps.com](https://moy-apps.com/apps/agent?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog) |
| User guide | [Documentation](https://moy-apps.atlassian.net/wiki/spaces/Info/pages/410845185) |

## Who it is for

- Software teams where several developers use coding agents
- Team leads who want to know what the agents are doing
- Companies that allow only certain agents
- Agencies that document AI work for their customers

## Problems it solves

- Jira does not know that an agent is working on an issue on a developer's computer.
- An agent asks for permission and waits for an hour, because nobody sees it.
- During a code review, nobody knows which agent made the change.

## What it does

- **Office for each project:** a 3D room with one character for each session. A raised hand means that the agent is waiting.
- **Panel on the issue:** current and finished sessions.
- **Timeline and analytics** for the last 7 or 30 days.
- **Rules for admins:** allowed agents, token lifetime, connected machines.

## Use cases

### Find the agent that is waiting

Open **Apps > Agent Office**, set the **Status** filter to **Needs attention** and click **Open office** on the card. A character with a raised hand is an agent that waits for you. The session list shows waiting sessions first, with the work item, the branch and the last activity. You answer in the agent itself. Walk-through: [find the AI agent that waits for permission](../use-cases/find-the-ai-agent-waiting-for-permission-in-jira.md).

### See which agents worked on an issue

Name the branch after the issue, for example `feature/ABC-123-fix-login`. Open ABC-123 and look at the **AI Agents** panel: live and ended sessions are listed, and **Open office** leads to the project office. Details: [link AI agent sessions to Jira issues](../use-cases/link-ai-agent-sessions-to-jira-issues.md).

### Allow only approved agents

Open **Jira settings > Apps > Agent Office** and go to the **Agents** tab. Choose a switch per agent: Claude Code, Codex CLI, Cursor, Rovo CLI, OpenClaw. Events from agents that are off are dropped when they arrive. A project manager can narrow the list further in **Project settings > Agent Office**, never widen it. This does not stop anyone from running the agent locally.

### Connect machines with an expiry date

On the **Machines and tokens** tab set **Maximum token lifetime** to 30, 90, 180 or 365 days. Longer tokens and *Never* are then refused. In the office panel, **Machines** shows when each token expires. From 14 days before, the row offers **renew**, which creates a new token. **Revoke** disconnects a machine at once.

### Review what the agents did last week

In a project office click **Timeline** in the panel head to see every event, newest first. Filter by agent, event type or work item key. **Analytics** shows the last 7 or 30 days: sessions per day per agent, events, tool calls, errors, active time and waiting time. A value that an agent does not report reads *not measured*, not zero.

### Try it with the demo first

The **Welcome** dialog offers **Show demo**. It fills the room with simulated agents in your browser only. Press **Turn off demo** to see your real agents. Reopen the dialog with the ? button.

## Ready to use

**Set-up**

1. In the permission scheme, grant **Agent Office - View** and **Agent Office - Use**.
2. In the project, open **Agent Office**, click **Connect agent** and **Create token**.
3. Run the commands on your computer. The app shows the full `connect` command with your token.

```
npm install -g @moy-apps/agent-office
agent-office install claude
```

Instead of `claude` you can use `codex`, `cursor`, `rovo` or `openclaw`.

**Branch names that connect a session to an issue**

| Branch | Issue |
| --- | --- |
| `feature/ABC-123-fix-login` | ABC-123 |
| `bugfix/SHOP-77-empty-cart` | SHOP-77 |

**Team rules that help**

1. One issue, one branch, one agent session.
2. Put the issue key in the branch name.
3. Answer waiting agents before you start a new one.
4. A person reviews every change before the merge.

## When Jira is enough

- Your agents are started in Jira, for example Rovo agents. Jira has its own agents dashboard.
- One developer works with one agent. The terminal shows everything.

## FAQ

**Which agents work with it?**
Claude Code, Codex CLI, Cursor, Rovo CLI and OpenClaw. Other tools can send events through the Agent Office Protocol.

**Does it start or control agents?**
No. It shows what they are doing. You answer in the agent itself.

**How does a session find its issue?**
By the issue key in the branch name. A key with a typo is ignored, and the session stays unlinked.

**Who can open an office?**
People who hold **Agent Office - View** in the project. The three project permissions start granted to nobody, so grant at least View to a role. Browsing the project is not enough.

**Who sees a session?**
Only people who can see its work item in Jira.

## Related guides

- [Find the AI agent that waits for permission](../use-cases/find-the-ai-agent-waiting-for-permission-in-jira.md)
- [Link AI agent sessions to Jira issues](../use-cases/link-ai-agent-sessions-to-jira-issues.md)
- [Product page](https://moy-apps.com/apps/agent?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Plugin for Claude Code](https://github.com/MOY-Apps/agent-office-plugin)

MOY Apps makes this app. Questions: [support portal](https://moy-apps.atlassian.net/servicedesk/customer/portal/2). Need something the app does not do? We also build [custom Atlassian apps](../services/custom-development.md). Atlassian, Jira and Confluence are trademarks of Atlassian.
