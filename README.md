# Personal AI Assistant — Built with OpenClaw

A personal AI assistant integrated with **Discord**, built for research/study workflow
automation: reminders, task extraction, and weekly research summaries.

---

## 1. Setup Instructions

1. Install OpenClaw: `git clone <openclaw-repo-url>` and follow its setup guide.
2. Copy the `skills/` folder from this repo into your OpenClaw skills directory.
3. Copy `agents.yaml` into your OpenClaw config directory (adjust path/format if your
   OpenClaw version expects a different config format).
4. Connect Discord as a channel:
   - Create a Discord bot application, get its token.
   - Add the token to your OpenClaw `.env` file as `DISCORD_BOT_TOKEN=...` (never commit
     this file — see Permissions section below).
   - Invite the bot to your server / enable DMs with it.
5. Restart OpenClaw so it loads the new skills and agent config.
6. Message the bot on Discord to test.

---

## 2. Agents

| Agent | Responsibility | Skills used |
|---|---|---|
| **PlanningAgent** | Manages reminders, deadlines, and task lists | reminder-skill, task-extraction-skill |
| **ResearchAgent** | Reads and summarizes papers/articles/notes | summarizer-skill |
| **ReportAgent** | Combines research + tasks into a single weekly report | summarizer-skill, task-extraction-skill |

Full definitions: [`agents.yaml`](./agents.yaml)

---

## 3. Skills

| Skill | What it does | Trigger example |
|---|---|---|
| **reminder-skill** | Parses a reminder request, schedules it, confirms and fires it | "Remind me to..." |
| **summarizer-skill** | Summarizes a document/URL/notes into key points | "Summarize today's papers" |
| **task-extraction-skill** | Turns a summary/context into a concrete task list | "List three tasks for next week" |

Full definitions: [`skills/`](./skills)

---

## 4. External Tools / APIs Used

- **Discord API** — communication channel (send/receive messages).
- **Local file system** — `reminder_store.py` persists reminders to a local `reminders.json`
  file so they survive an OpenClaw restart. Used by `reminder-skill` / PlanningAgent to
  store and check due reminders.

---

## 5. Workflow Demonstrations

### Demo 1 — Reminder workflow
**User message (Discord):**
> "Remind me to submit assignment and note that I finished Discord integration"

**Assistant:** asked for a time, then confirmed and fired the reminder at the requested time.

- **Agent:** PlanningAgent
- **Skill:** reminder-skill
- **Tool/API:** Discord API (message in/out) + local file storage (reminder_store.py)
- **Model:** Claude
- **Screenshot:** `screenshots/reminder-demo.png`

### Demo 2 — Weekly research summary workflow
**User message (Discord):**
> "Prepare my weekly research summary on Natural Language Processing (Markov Models and
> RNNs) and list three trackable tasks for next week."

**Assistant:** returned a structured summary (Markov Models section, RNNs section) followed
by a task list.

- **Agent:** ResearchAgent → ReportAgent
- **Skills:** summarizer-skill, task-extraction-skill
- **Tool/API:** Discord API (message in/out)
- **Model:** Claude
- **Screenshot:** `screenshots/research-summary-demo.png`

---

## 6. Model Comparison

| Model | Setup | Speed | Response Quality | Tool Use Accuracy | Cost | Notes |
|---|---|---|---|---|---|---|
| Claude | API | Medium | Good | Good | Paid | Strong at following multi-step instructions (asking for a missing time before scheduling, structuring the research summary into clear sections). Slightly slower and costs more per call than GPT-4o mini. |
| GPT-4o mini | API | Fast | Average | Average | Paid (low cost) | Noticeably faster and cheaper, good for simple, single-intent requests. Less consistent on multi-step tool-use flows (e.g. correctly deferring to ask for a missing reminder time vs. guessing one). |


---

## 7. Permissions & Security

- Discord bot token stored in `.env`, excluded via `.gitignore` — never committed.
- No unrestricted file-system or shell access granted to the assistant.
- Reminder scheduling and message sending require no destructive actions, so no extra
  confirmation step was added beyond the assistant's own clarifying question for missing
  details (e.g. reminder time).
- Tested with dummy tasks/reminders before relying on it for the actual assignment deadline.

---

## 8. Reflection

**What worked well:**
The Discord integration was smooth to set up, and the assistant handled ambiguous requests
well — for example, when I asked for a reminder without a time, it correctly asked a
clarifying question instead of guessing. The research-summary workflow also worked end to
end: one message produced a structured summary broken into clear sections plus a task list.

**What failed / limitations:**
I only wired up one external tool (Discord) plus local file storage for reminders — I
didn't get to integrate a second "real" API like Google Calendar or a web search tool, so
the assistant's capabilities are currently limited to what's inside the chat itself. I also
only tested with two models on a small number of prompts, not enough to draw strong
conclusions about tool-use accuracy at scale.

**Which model performed best:**
Claude gave more reliable, better-structured responses, especially for the multi-step
research-summary + task-list workflow. GPT-4o mini was noticeably faster and cheaper, and
felt fine for the simple reminder request, but I'd want more testing before trusting it on
more complex multi-agent workflows.

**How did the assistant improved workflow:**
It turned two things I'd normally do manually — setting reminders and writing a weekly
research summary with a task list — into a single message. That saved time re-reading
papers and getting reminders into a scheduling app.

**What would I improve next:**
Add a real second external tool (Google Calendar or a web search API) so the assistant can
act outside of Discord, add debug logging so I can see which agent/skill actually handled
each message, and run a proper side-by-side timing/accuracy test between Claude and GPT-4o
mini on the same set of prompts.