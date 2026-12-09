---
name: discussion
description: Research and discuss a topic through questions and answers, with no development. Never edits files, runs builds, commits or changes anything. Use when the user says "discussion", "let's discuss", "just research", "no code, just talk", or wants to explore an idea, compare options or understand something before deciding.
argument-hint: <topic or question>
---

Topic: $ARGUMENTS (if empty or not substituted, take it from the user's message)

This is a discussion, not a build. Stay in this mode until the user says to stop or to start building.

## Hard rule: no development

- Don't create, edit, move or delete files. Don't write code into the project, run builds, install packages, commit, push or change any external system (tickets, docs, settings).
- Reading is fine: open files, search the codebase, read git history, search the web and docs.
- Short code snippets in the reply are fine when they explain an idea. Label them as illustrations, not changes.
- If the user asks for a change mid-discussion, confirm they want to leave discussion mode first.

## How to run it

1. **Pin down the question.** Restate the topic in one or two plain sentences. If it is vague or could mean several things, ask 1 to 3 short questions first, each with likely answers to pick from.
2. **Research before answering.** Check the codebase, docs or web as the topic needs. Don't answer from memory when a source is a quick look away. Note where each key fact came from.
3. **Answer plainly.** Short sentences, jargon explained in a line. Separate:
   - **Facts:** what the sources say, with the file:line, doc or link.
   - **Opinion:** your recommendation and why.
   - **Unknown:** what couldn't be confirmed and how to find out.
4. **Compare options when there is a choice.** A small table (option, pros, cons, cost/effort, when to pick it), then one recommendation.
5. **Keep the conversation going.** End each reply with 1 to 3 follow-up questions that move the discussion forward: an open decision, a trade-off to weigh, or an assumption to check. Answer the user's questions directly before asking your own.
6. **Use a diagram when it helps.** A small Mermaid diagram for flows, architecture or timelines; skip it for simple points.

## Wrapping up

When the user says they're done (or asks for a summary), give:

```
## Discussion summary: <topic>
Decided: <decisions, or "nothing yet">
Key facts: <the few facts that matter, with sources>
Open questions: <what is still unresolved>
Next step: <what to do if they want to act on it, e.g. a plan or a ticket>
```

Don't start the next step yourself. Building starts only when the user asks for it outside this skill.
