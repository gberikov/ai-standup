# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

`ai-standup` is a content repository, not a software project. It holds notes and write-ups from AI-community standup meetups (currently in Almaty). There is no build, lint, or test tooling — work here is editing Markdown.

## Structure

Notes are organized by city and date:

```
meetups/<city>/<YYYY-MM-DD>/README.md
```

Each `README.md` is a self-contained recap of one meetup. To add a new meetup, create `meetups/<city>/<date>/README.md` following the existing file's conventions.

## Document conventions

The existing recap (`meetups/almaty/2026-05-17/README.md`) sets the template for new entries:

- Written in Russian.
- Starts with an `# H1` title and a `>` blockquote summarizing the meetup format.
- A numbered table of contents with anchor links to each `## H2` section.
- Sections are numbered (`## 1. ...`, `## 2. ...`) and end with two recurring closing sections: "Ключевые ссылки и термины" (key links/terms) and "Сквозные тезисы встречи" (cross-cutting takeaways).
- Speaker quotes use `>` blockquotes; warnings/asides use the `⚠️` emoji.
- Participant names are anonymized where the recap does so (e.g. "Участник 1", "Даниэль") — preserve that level of anonymity when editing.
