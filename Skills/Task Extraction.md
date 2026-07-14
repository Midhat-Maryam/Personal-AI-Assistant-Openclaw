---
name: task-extraction-skill
description: Extracts a concrete task list from a summary, conversation, or document. Use after summarizing content, or whenever the user asks for "a task list" or "what should I do next".
version: 1.0
triggers:
  - "create a task list"
  - "what are my next steps"
  - "list three tasks"
  - "turn this into action items"
inputs:
  - context: string       # summary, notes, or raw text to derive tasks from
  - num_tasks: integer    # optional, default 3
outputs:
  - task_list: list[string]  # concrete, actionable tasks
---

# Task Extraction Skill

## What it does
Turns a summary, set of notes, or conversation into a short list of concrete, actionable
tasks.

## When to use it
- Immediately after the summarizer-skill runs, if the user also wants next steps.
- Whenever the user explicitly asks for a task list or "next steps".

## Input needed
- `context`: the summary or notes to derive tasks from.
- `num_tasks` (optional): how many tasks to return, default 3.

## Output produced
- `task_list`: a numbered list of specific, actionable items (not vague restatements of the
  source material).

## Steps
1. Read the provided `context`.
2. Identify open questions, follow-ups, or implied actions.
3. Rewrite each as a specific, actionable task (verb-first, e.g. "Email Dr. Khan about
   dataset access" rather than "Follow up on dataset").
4. Cap the list at `num_tasks` items, prioritizing the most time-sensitive ones.
5. Return `task_list` to the calling agent for delivery back to the user.

## Notes
- Pairs naturally with reminder-skill: once a task list is generated, offer to set reminders
  for any deadline-bound items.
