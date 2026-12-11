---
name: jira-pr
description: Write the pull request description for the current branch from its Jira ticket and diff, in a fixed review template — never pushes or opens the PR
argument-hint: <TICKET-KEY or URL> [optional: base branch, notes]
allowed-tools: Bash(git status:*), Bash(git diff:*), Bash(git log:*), Bash(git branch:*), Bash(git rev-parse:*), Bash(git merge-base:*), Bash(git fetch:*), Bash(git rev-list:*), Bash(git show:*), mcp__claude_ai_Atlassian__getAccessibleAtlassianResources, mcp__claude_ai_Atlassian__getJiraIssue
disable-model-invocation: true
---

Arguments: $ARGUMENTS (if empty or not substituted, take them from the user's message)

The first token is a Jira ticket key or a full ticket URL (e.g. `PROJ-123` or `https://.../browse/PROJ-123`) — extract the key. Anything after it is optional: a base branch (e.g. `release/v2.3`), or notes to include. If no key is given, take it from the branch name (`feature/PROJ-123-...`).

This skill only writes text. Never push, never open or edit a PR, never change the ticket.

## 1. Work out what the PR contains

1. `git branch --show-current`. If it is protected (`main`, `dev`, `development`, `develop`, `release/*`, `staging*`), stop: PRs come from a `feature/`, `bugfix/` or `hotfix/` branch with the Jira ID in its name.
2. Find the base (the branch the PR will target): the one given in the arguments; otherwise the branch this one was cut from (`git merge-base` against the likely candidates: the `origin/release/*` the work started from, `origin/dev`, `origin/development`). If it is unclear, ask.
3. `git fetch origin <base>`, then read `git log --oneline origin/<base>..HEAD`, `git diff --stat origin/<base>...HEAD` and the diff itself.
4. Read the Jira ticket (`getJiraIssue`: summary, description) to understand why the change was made.

## 2. Check before writing (report any failure first)

- Every commit message and the branch name carry the Jira ID; no `Co-Authored-By` or "Generated with" lines.
- No local-only commits or files in the diff: `.env` / `.env.local`, local settings, local DB, auth, CORS or pool tweaks.
- No secrets, keys, passwords, tokens or real customer data (PII) in the diff.
- One ticket only, ideally under ~400 changed lines (generated bundles aside). If larger or mixed, say so and suggest splitting.
- Tests were added or updated for the change. If none, say so in "How it was tested" rather than claiming them.

## 3. Write the description

Use exactly this structure: the first line without a dash, every other field as a `- ` bullet on one line. Plain sentences, no nested lists, no tick marks, no headings, no attribution line.

```
Jira ticket: <KEY>
- What changed: <what the change does and why, in 2-4 sentences; name generated files that were rebuilt>
- Customer / environment impact: <which customers and environments are affected and what they will notice, or "none">
- DB / schema / config / env var changes: <each change with migration steps, or "none"; mention PRs in other repos this one depends on>
- How it was tested: <unit tests (file, count, suite result), typecheck/lint, manual or browser cases, backward-compatibility checks>
- Checklist: builds locally / tests added or updated / no secrets / no PII
```

Rules for the content:
- Only claim what actually happened in this session or what the diff shows; write `<fill in>` for anything unknown.
- Name the affected customers or environments when known; otherwise say "all customers using <feature>".
- Keep the checklist line exactly as written above.

Example:

```
Jira ticket: PROJ-123
- What changed: The signup form now saves a draft after each step and restores it when the user comes back, so a page reload no longer loses their answers. Also fixes the step counter showing "4 of 3" after the optional step is skipped. Rebuilt public/assets/signup.js.
- Customer / environment impact: All customers using self-service signup. Users with an unfinished signup see their saved answers on the next visit; nothing changes for completed accounts.
- DB / schema / config / env var changes: New table signup_drafts (migration 0042, run before deploy); drafts older than 30 days are deleted by the nightly job. Needs the API PR for PROJ-123.
- How it was tested: Unit tests in tests/signupDraft.test.ts (12), suite 210/210, typecheck and lint clean; manual run of reload, skip and resume cases in the local app.
- Checklist: builds locally / tests added or updated / no secrets / no PII
```

## 4. Report

Give the filled description in one code block, then one line each for: branch → base, commit count and diff size, and any check from step 2 that failed. If the branch is pushed, add the host's "create PR" link (e.g. Bitbucket `https://bitbucket.org/<workspace>/<repo>/pull-requests/new?source=<branch>&t=1`, GitHub `https://github.com/<owner>/<repo>/compare/<base>...<branch>`), and remind the user who is allowed to merge into protected branches if the team restricts it.
