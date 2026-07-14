---
name: reminder-skill
description: Sets time-based reminders for the user and confirms them back through the connected channel. Use this whenever the user asks to be reminded of something, or mentions a deadline/task with a specific time or date.
version: 1.0
triggers:
  - "remind me"
  - "set a reminder"
  - "don't let me forget"
  - "remind me to"
inputs:
  - reminder_text: string   # what the user wants to be reminded about
  - datetime: string        # parsed date/time for the reminder (ISO 8601 preferred)
outputs:
  - confirmation_message: string  # sent back to the user once the reminder is scheduled
  - reminder_fired_message: string # sent back to the user when the reminder triggers
---

# Reminder Skill

## What it does
Parses a natural-language request for a reminder, extracts the reminder text and target
date/time, schedules it, and confirms both when it's set and when it fires.

## When to use it
- The user says things like "remind me to X", "don't let me forget Y", or gives a task with
  an explicit time/date attached.
- If the date/time is missing or ambiguous, ask a clarifying question before scheduling
  (e.g. "What time should I remind you, and for which date?").

## Input needed
- `reminder_text`: the content of the reminder.
- `datetime`: a specific date and time. If the user says something relative ("today",
  "tomorrow at 5"), resolve it to an absolute timestamp before scheduling.

## Output produced
- A confirmation message immediately after scheduling (e.g. "Set for today at 8:27 PM.
  Reminder text: ...").
- A reminder-fired message sent through the same channel at the scheduled time.

## Steps
1. Extract `reminder_text` and `datetime` from the user's message.
2. If `datetime` is missing/ambiguous, ask for clarification. Do not schedule yet.
3. Once both fields are known, call the scheduling tool/API to persist the reminder.
4. Send `confirmation_message` back to the user via the originating channel.
5. At the scheduled time, send `reminder_fired_message` via the originating channel.

## Notes
- This skill only handles scheduling + firing. It does not perform the task itself (e.g. it
  won't submit an assignment for you — it just reminds you to).
- Pair with a persistence tool (local file, SQLite, or a calendar API) so reminders survive
  a restart of the OpenClaw process.
