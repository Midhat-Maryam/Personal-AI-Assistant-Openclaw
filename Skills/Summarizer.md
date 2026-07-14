---
name: summarizer-skill
description: Summarizes documents, papers, or saved URLs into key points. Use when the user asks for a summary of research papers, articles, or notes, or asks "what are the key points of X".
version: 1.0
triggers:
  - "summarize"
  - "give me the key points"
  - "tl;dr"
  - "summarize today's papers"
inputs:
  - source: string       # file path, URL, or pasted text to summarize
  - max_points: integer  # optional, default 5 - how many key points to extract
outputs:
  - summary: string           # short prose summary
  - key_points: list[string]  # bullet list of extracted findings
---

# Summarizer Skill

## What it does
Reads a document, PDF, or URL and produces a short summary plus a bulleted list of key
findings/points.

## When to use it
- User asks to summarize a paper, article, saved link, or set of notes.
- User asks for "key points", "tl;dr", or "what did I save today".

## Input needed
- `source`: a file path, URL, or raw text.
- `max_points` (optional): how many bullet points to return, default 5.

## Output produced
- `summary`: 2-4 sentence prose summary.
- `key_points`: bullet list of the most important findings, each one sentence.

## Steps
1. Retrieve the source content (read local file / fetch URL / use pasted text).
2. Extract the main argument or findings.
3. Produce a short prose summary.
4. Produce a bulleted `key_points` list, capped at `max_points`.
5. Return both to the calling agent (e.g. the Research Agent) for inclusion in a task list
   or report.

## Notes
- Keep summaries short — this skill should reduce reading time, not replace the source.
- Pair with the task-extraction-skill if the user also wants action items pulled from the
  same source in one workflow.
