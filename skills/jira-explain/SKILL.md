---
name: jira-explain
description: Fetch a Jira ticket (description, comments, screenshots, linked tickets) and explain in plain words what the issue is. Explain only; no fixing, no code changes. Use for "/jira-explain <KEY>", "explain this ticket", "what is this Jira issue about".
argument-hint: <TICKET-KEY or URL> [optional notes]
allowed-tools: mcp__claude_ai_Atlassian_MCP__getAccessibleAtlassianResources, mcp__claude_ai_Atlassian_MCP__getJiraIssue, mcp__claude_ai_Atlassian_MCP__listJiraIssueComments, mcp__claude_ai_Atlassian__getAccessibleAtlassianResources, mcp__claude_ai_Atlassian__getJiraIssue, mcp__claude_ai_Atlassian__fetch
disable-model-invocation: true
---

Arguments: $ARGUMENTS (if empty or not substituted, take them from the user's message)

The first token is a Jira ticket key or full ticket URL (e.g. `PROJ-123` or `https://.../browse/PROJ-123`); extract the key. Anything after it is optional notes; follow them.

This skill only explains. Don't search for a fix, don't edit files, don't change the ticket. To solve it later, use `/jira-solve <KEY>`.

## 1. Read the whole ticket

1. Resolve the `cloudId` via `getAccessibleAtlassianResources` (try the URL's own hostname first if one was given).
2. Call `getJiraIssue` with fields `summary`, `description`, `issuetype`, `priority`, `status`, `assignee`, `reporter`, `components`, `versions`, `fixVersions`, `attachment`, `comment`, `issuelinks`, `parent`, `subtasks`, `environment`, `labels`.
3. Read the description, **all comments** (later comments often correct the description), the parent ticket, and linked tickets that look related (fetch them with `getJiraIssue`, summary + description only).

## 2. Look at the images

Screenshots often hold the key detail: the exact error, the wrong value, which screen.

1. Find every image in the description, comments, and `attachment` field (`image/*`, or `.png .jpg .jpeg .gif .webp`).
2. Fetch each through the Atlassian tools and look at it.
3. If an image can't be fetched, **don't guess what it shows**. List it by filename and ask the user to paste it into the chat. Give the explanation anyway, marking what is unknown without it.

## 3. Explain it

Write for someone who hasn't seen the ticket. Short sentences, plain words, any jargon explained in one line. Separate what the ticket says from what you are inferring.

```
## <TICKET-KEY>: <summary>
<type> · <priority> · <status> · assignee: <name or unassigned>

### The issue in plain words
<2–4 sentences: what is wrong or what is wanted, and who is affected.>

### Expected vs. actual
- Expected: <...>
- Actual: <...>

### Where it happens
<screen / endpoint / job / feature; environment and version if given>

### What the screenshots show
- <image name>: <what it shows; exact error text>

### What the comments add
- <corrections, extra findings, decisions; who said it>

### Related tickets
- <KEY: summary and how it relates>, or "none"

### Done when
<the acceptance criteria from the ticket, or your reading of them, marked as an assumption>

### Unclear / missing
- <gaps, contradictions, or questions for the reporter>, or "nothing"
```

Leave out any section that has nothing in it (e.g. no screenshots, no comments). Then stop, and offer `/jira-solve <KEY>` if the user wants to fix it.
