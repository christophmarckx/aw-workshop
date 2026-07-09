---
# Trigger - when should this workflow run?
on:
  schedule: daily on weekdays  # Monday-Friday mornings
  workflow_dispatch:  # Manual trigger for testing

# Permissions - what can this workflow access?
# Write operations (creating issues, PRs, comments, etc.) are handled
# automatically by the safe-outputs job with its own scoped permissions.
permissions:
  contents: read
  issues: read
  pull-requests: read

# Tools - GitHub API access via gh CLI
tools:
  github:
    mode: gh-proxy
    toolsets: [default]

# Network access
network: defaults

# Outputs - what APIs and tools can the AI use?
safe-outputs:
  mentions: false
  allowed-github-references: []
  create-issue:
    title-prefix: "Daily Digest –"
    labels: [digest, report]
    close-older-issues: true
    expires: 7

---

# Daily Digest

Generate a daily summary of all open issues and pull requests in this repository.

## Task

Create a comprehensive daily digest issue that provides an overview of the repository's current state.

## Instructions

1. **Set the reporting window**: Use the last 24 hours ending at workflow start (UTC) for determining "new" items, but include ALL open issues and PRs regardless of age.

2. **Gather data**:
   - Fetch all open issues using `gh issue list --repo ${{ github.repository }} --state open --json number,title,author,labels,createdAt --limit 1000`
   - Fetch all open pull requests using `gh pr list --repo ${{ github.repository }} --state open --json number,title,author,labels,createdAt --limit 1000`

3. **Calculate age**: For each item, calculate how long it has been open (in days) from `createdAt` to now.

4. **Group items by label**:
   - Create sections for each unique label found across issues and PRs
   - Sort labels alphabetically
   - Items without any labels go in an "Untriaged" section at the end
   - If an item has multiple labels, include it in each relevant label section

5. **Generate the summary**: Start with a one-paragraph overview that includes:
   - Total count of open issues
   - Total count of open pull requests
   - Number of untriaged items (no labels)
   - Notable trends (e.g., oldest items, most common labels, recent activity patterns)

6. **Format each item**: For each issue/PR, include:
   - Type indicator (`Issue` or `PR`)
   - Link: `#<number>` format
   - Title
   - Author: `@<username>`
   - Age: `<X> days old` (or `<X> hours old` if less than 24 hours)

7. **Structure the output**:
   ```markdown
   ### Summary
   [One-paragraph overview of the repo state]

   ### Issues and Pull Requests by Label

   #### Label: <label-name>
   - [Issue|PR] #<number> — <title> (by @<author>, <age>)

   #### Untriaged
   - [Issue|PR] #<number> — <title> (by @<author>, <age>)
   ```

8. **Title format**: Use exactly: `Daily Digest – <date>` where date is in format `YYYY-MM-DD` (e.g., "Daily Digest – 2026-07-09")

9. **Handle empty state**: If there are zero open issues and zero open PRs, call `noop` with message: `"No open issues or pull requests to report for <date>"`

## Safe Outputs

- Use `create-issue` to publish the daily digest
- The digest will automatically close previous digest issues (via `close-older-issues`)
- Mentions are escaped to avoid notifications
- Use `noop` when there are no open items to report
