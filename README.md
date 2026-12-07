# final-exam-cram

A Claude skill that builds a complete study system for an upcoming exam.

It reads your syllabus, study guide and past or practice papers, detects the exam format (mixed, MCQ-only, essay-only or computational) and confirms it with you. Then it writes:

- a dated day-by-day study schedule
- a shared progress tracker kept in a claude.ai Project
- ready-to-paste prompts for practice chats (by question type, topic or essay theme, plus a mock-exam chat) that all read from and write to the same tracker

Use it when you want to study for a final, a midterm or any other exam.

## Install

1. On this page, click **Code → Download ZIP**.
2. In Claude, open **Settings → Capabilities → Skills**, upload the zip, and turn the skill on.

You can also copy `SKILL.md` into your own skills folder.

Then start a chat (ideally inside a Project for the course) and say something like "help me prep for my final".

## How it works

| Phase | What happens |
|---|---|
| 0 | Basics: exam date, study hours, allowed aids |
| 1 | Gathers materials from uploads, a local folder or the LMS |
| 2 | Detects the exam type and confirms it with you |
| 3 | Breaks the scope into subskills with levels 0–5 |
| 4 | You pick how to split the practice chats |
| 5 | Builds the schedule |
| 6 | Writes the tracker and source docs to the Project |
| 7 | Writes the practice-chat prompts |
| 8 | Extras: calendar study blocks, cheat sheet or recall sheet |
| 9 | Runs the main teaching chat |
