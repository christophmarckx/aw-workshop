---
emoji: 🏷️
description: Triage new issues by classification and reaction
engine: claude
on:
  issues:
    types: [opened]
  workflow_dispatch:

permissions:
  contents: read
  issues: read
  pull-requests: read

tools:
  github:
    mode: gh-proxy
    toolsets: [default]

safe-outputs:
  add-comment:
  add-labels:

---

# Issue Triage

## Task

When a new issue is opened, triage it as follows:

### 1. Classify the Issue

Analyze the issue title and body and classify it as one of:
- **bug**: A report of broken functionality or unexpected behavior
- **enhancement**: A request for new features or improvements
- **question**: A question about how to use the project or troubleshooting
- **documentation**: A request for documentation improvements or clarifications

### 2. Add the Label

Add the corresponding GitHub label to the issue matching your classification.

### 3. Post a Comment

Write a friendly, concise comment that:
- Greets the author by their GitHub username (e.g., "Hi @username!")
- Summarizes your understanding of the issue in one or two sentences
- **If the issue is classified as a bug AND is missing any of these details**, politely ask for the missing information:
  - Steps to reproduce the issue
  - Expected behavior
  - Environment details (e.g., Node.js version, OS)

Keep the comment short and helpful. Example structure:

> Hi @username! Thanks for reporting this. I understand you're experiencing [brief summary]. To help us investigate, could you share:
> - Steps to reproduce the issue
> - What you expected to happen
> - Your environment (Node.js version, OS, etc.)

### 4. Add an Eyes Reaction

Add a 👀 (eyes) reaction to the issue to indicate it has been seen and triaged.

## Safe Outputs

- Use `add-labels` to add the appropriate classification label
- Use `add-comment` to post the greeting and summary comment
- Use `bash` with `gh reaction add` to add the 👀 emoji reaction to the issue
- Use `noop` if you are unable to classify the issue (include a brief explanation)
- See https://github.github.com/gh-aw/ for complete configuration options and tools documentation
