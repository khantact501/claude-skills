# claude-skills

Shared [Claude Code](https://claude.ai/code) skills for Justworks engineering.

## What are skills?

Skills are custom slash commands for Claude Code. Drop a `skill.md` file into `.claude/skills/<skill-name>/` and Claude Code picks it up as `/<skill-name>`.

## Installation

### Personal (all your projects)

Copy any skill folder into your home-level Claude skills directory:

```bash
cp -r .claude/skills/create-pr ~/.claude/skills/
```

### Project-scoped (shared with your team)

Copy the skill folder into the repo you want it available in:

```bash
cp -r .claude/skills/create-pr /path/to/your-repo/.claude/skills/
```

Then commit and push — anyone who clones the repo gets the skill automatically.

## Available Skills

### `/create-pr`

Creates a GitHub PR for the current branch by pulling context from the associated Jira ticket.

**Requirements**
- [`gh`](https://cli.github.com/) — GitHub CLI, authenticated (`gh auth login`)
- **Ask Mo MCP server** — provides the `mcp__ask-mo__get_jira_ticket` tool used to fetch Jira ticket details. Ask your team admin for access and setup instructions.

**Usage**

```
/create-pr               # targets main by default
/create-pr master        # use a different base branch
/create-pr main --draft  # open as draft
```

**What it does**
- Extracts the Jira ticket ID from your branch name
- Fetches the ticket summary and description via the Ask Mo MCP server
- Drafts a full PR body (context, description, test notes, QA steps, security, screenshots)
- Shows a preview and asks for confirmation before creating
