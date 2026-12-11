# sstack

My agent skills. Small, composable, work with any agent that reads `SKILL.md`
(Claude Code, Cursor, Codex, Copilot, Gemini CLI, ...).

## Install

Every skill at once:

```bash
npx skills add satyasootar/sstack
```

One skill:

```bash
npx skills add satyasootar/sstack --skill grill-me
```

Add `-g` to install globally, `-a claude-code` to target one agent.
Update later with `npx skills update`.

Claude Code plugin (auto-updates):

```bash
/plugin marketplace add satyasootar/sstack
/plugin install sstack@sstack
```

## Skills

| Skill | What it does |
|---|---|
| [grill-me](skills/grill-me/SKILL.md) | Interviews you to sharpen a plan before coding |
| [own-words](skills/own-words/SKILL.md) | Explains your instructions back in plain words and waits for your OK before implementing |
| [discussion](skills/discussion/SKILL.md) | `/discussion <topic>` — research and Q&A on a topic with no development: reads code, docs and the web, separates facts from opinion, asks follow-up questions, ends with a summary. Never edits anything |
| [commit](skills/commit/SKILL.md) | Writes a conventional commit for staged changes |
| [security-review](skills/security-review/SKILL.md) | Maps the codebase, then audits packages (CVEs + reachability), secrets, code, and config/CI; verifies each finding before reporting. Read-only |
| [write-tests](skills/write-tests/SKILL.md) | Works out what you just built from git + the conversation, then writes and runs tests in your repo's own framework and style |
| [jira-explain](skills/jira-explain/SKILL.md) | `/jira-explain <KEY>` — reads the ticket, comments, screenshots and linked tickets, then explains the issue in plain words. No fixing. Needs Atlassian MCP |
| [jira-solve](skills/jira-solve/SKILL.md) | `/jira-solve <KEY>` — reads the ticket and its screenshots, reproduces the issue, writes a plain-language plan (with a diagram when needed), then makes a minimal, comment-free fix on a `bugfix/`/`feature/`/`hotfix/` branch after you approve. Needs Atlassian MCP |
| [jira-commit](skills/jira-commit/SKILL.md) | `/jira-commit <KEY>` — commits relevant changes as `KEY: summary` (never on a protected branch), drafts the PR description, never pushes. Needs Atlassian MCP |
| [jira-pr](skills/jira-pr/SKILL.md) | `/jira-pr <KEY> [base]` — checks the branch (Jira ID, no local-only files, no secrets/PII, size) and writes the PR description in a fixed template from the ticket and diff. Never pushes or opens the PR. Needs Atlassian MCP |
| [jira-log](skills/jira-log/SKILL.md) | `/jira-log <KEY>` — creates subtask(s), assigns you, sets points/versions/component, logs work, marks Done, then moves the parent to Code Review and Integration (to Testing only once you say it is deployed). Needs Atlassian MCP |

## Adding a skill

1. `npx skills init skills/<name>` (or copy an existing folder).
2. Fill in `name` (must equal the folder name) and `description` (say *when* to use it; agents pick skills by this line).
3. Add a row to the table above, commit, push. It's installable immediately.

## License

MIT
