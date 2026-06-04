---
name: create-pr
description: Create a GitHub PR using the current branch's Jira ticket for title and description. Usage: /create-pr [base-branch] [--draft]
user_invocable: true
---

Create a GitHub pull request for the current branch by pulling context from the associated Jira ticket.

## Steps

**1. Get current branch and detect target repo**

Run these in parallel:
```bash
git branch --show-current
gh repo view --json nameWithOwner -q .nameWithOwner
```

**2. Extract Jira ticket ID from branch name**

Parse the branch name for a pattern matching `[a-zA-Z]+-\d+` (e.g., `kagbodji.revcap-2734-register-csm-product-codes-2` → `REVCAP-2734`). Uppercase the result.

If no ticket ID is found in the branch name, ask the user to provide one.

**3. Determine base branch**

- Default: `master`
- If the user passed an arg like `/create-pr main`, use that as the base instead

**4. Fetch Jira ticket details**

Use `mcp__ask-mo__get_jira_ticket` with the extracted ticket ID.

Extract:
- `summary` — used for the PR title
- `description` — used to fill Context and Description sections

**5. Get recent commits for additional context**

```bash
git log master..HEAD --oneline
```

**6. Draft the PR title and body**

Title format: `{TICKET-ID}: {summary}`

Body — populate ALL sections using the ticket description, commit log, and the actual diff (`git diff main..HEAD --stat`). Do not leave any section blank:

```
## Jira Ticket
https://justworks.atlassian.net/browse/{TICKET-ID}

## Context
{1-3 sentences explaining WHY this change is being made, inferred from the ticket description}

## Description
{Bullet list of what was changed — inferred from ticket description and commit log}

## Did you add automated tests for your change?
{Yes/No and a 1-2 sentence summary of what the tests cover. If no tests, explain why.}

## Steps to manually QA, if relevant?
{Numbered steps a reviewer could follow to verify the change works. If purely internal/model changes with no UI or API surface, write "No manual QA needed — covered by unit tests."}

## Security
{Note any security implications. If none, write "No security impact — this change is [brief reason, e.g. internal model/data mapping only]."}

## Approval Requirements
{List any required approvals, e.g. "Standard 1 approval required." If unsure, write "Standard approval process."}

## Screenshots
{Include screenshots if there is a UI change. If no UI change, write "N/A — no UI changes."}
```

**7. Show confirmation before creating**

Display to the user:
- **Repo**: `{nameWithOwner}`
- **Branch**: `{current-branch}` → `{base-branch}`
- **Title**: `{TICKET-ID}: {summary}`
- **Body**: (full preview)

Ask the user to confirm before proceeding. If they say no or want changes, apply their edits and ask again.

**8. Create the PR**

Once confirmed:
```bash
gh pr create \
  --title "{TICKET-ID}: {summary}" \
  --body "$(cat <<'EOF'
{constructed body}
EOF
)" \
  --base {base-branch}
```

Add `--draft` if the user passed `--draft` in their invocation.

After creation, output the PR URL.
