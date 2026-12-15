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

Open **Apps > Agent Office**, filter by **Needs attention** and open the office. You see the issue, the branch and the person.

### See which agents worked on an issue

Name the branch after the issue, for example `feature/ABC-123-fix-login`. The session then appears on ABC-123.

### Allow only approved agents

In the settings, switch off the agents that your company does not allow. Their sessions no longer appear.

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
2. Put the issue key at the start of the branch name.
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
By the issue key in the branch name.

## Related guides

- [Product page](https://moy-apps.com/apps/agent?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)
- [Plugin for Claude Code](https://github.com/MOY-Apps/agent-office-plugin)

MOY Apps makes this app. Questions: [support portal](https://moy-apps.atlassian.net/servicedesk/customer/portal/2). Need something the app does not do? We also build [custom Atlassian apps](../services/custom-development.md). Atlassian, Jira and Confluence are trademarks of Atlassian.
