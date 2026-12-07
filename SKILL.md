---
name: "final-exam-cram"
description: "Builds a complete study system for an upcoming exam: reads the syllabus, study guide and past or practice papers, detects and confirms the exam format (mixed, MCQ-only, essay-only, computational), then writes a dated plan, a shared Project tracker, and prompts for practice chats that stay in sync. Use when the user wants to study for or prepare for an exam, final or midterm."
---

# Exam Prep Planner

Turn a course's materials into a study system that runs across several chats in one claude.ai Project:

- **Main chat (this one):** where the user learns. It teaches in the style the user picked, follows the schedule and keeps the tracker current.
- **Practice chats:** one per function the user chose (by question type, by topic, or by essay theme), plus a mock-exam chat. Each one reads the tracker before it starts and writes results back when it finishes.
- **Tracker doc in the Project:** the shared memory. If the user struggles with a topic in one chat, every other chat sees it and asks more about it.

Work through the phases in order. Ask questions with AskUserQuestion (at most 4 per call, call it again for more). Every question must stand on its own, because the user may see only the question dialog.

---

## Phase 0: Basics and preconditions

1. **Check that the chat is in a claude.ai Project.** The shared tracker lives in Project docs, written with the Projects tool.
   - If the session has no Project, say that the practice chats will need one. Suggest the user create a Project for the course and restart this chat inside it.
   - If they would rather not, continue anyway. In that case the tracker is a local file, and every practice chat reports through paste-back blocks.
2. **Collect the exam facts the materials may not hold.** Ask only for what the materials don't settle:
   - the exam date and time (the user's word beats a "date TBA" in a document)
   - hours a day the user can study, and other exams competing for that time
   - the user's starting level: self-assessed, or "assume I know nothing"
3. **Collect the aids allowed.** Ask whether they get a calculator, a cheat sheet (with size and handwriting rules), notes or an open book, if the materials don't say.

## Phase 1: Gather materials

Try these sources, in order, and use every one that works.

1. **Uploads in this chat.** Read them first.
2. **Local class folder.**
   - Call `get_device_info`. If the course folder isn't connected, ask where it lives (Desktop, Documents or Downloads, or "I'll add it myself").
   - Request access to the smallest folder that holds it with `device_request_folder_access`.
   - List the folder and find files by name: syllabus, study guide, review, vocabulary/glossary/terms, practice exam, past exam, midterm, key/solutions, rubric, slides, lecture notes, homework.
   - Extract text in the shell, e.g. `pdftotext -layout`, or the docx/pptx readers.
3. **Brightspace / LMS** (when the tools are present): `list_courses` → `get_course_content` → `get_announcements` (announcements often change scope or date) → `download_file` for the study guide, practice exam and key.
   - If a tool errors twice, stop using it. Tell the user in one line and ask them to drop the file into the folder.
4. **Nothing found:** ask the user to upload the syllabus and the study guide or practice exam.

**Ranking sources.** The newest official scope document wins. The usual order is:
announcement or study guide > practice/past exam > syllabus > slides/notes.

Note each document's date. **Surface every contradiction** (for example, a syllabus that says "cumulative" against a study guide that says "not cumulative"). Ask the user which to follow, with the newer document as the recommended option.

**Ask before building on a missing piece.** If a practice exam is mentioned but missing, ask for it. If the user doesn't have it, infer the format from whatever else exists and say so.

## Phase 2: Detect the exam type, then confirm

**Evidence, strongest first:**
1. practice or past exams
2. format notes in the study guide or announcements
3. the syllabus exam description
4. the format of the earlier midterm
5. the course's assessment style

**Classify into one archetype:**

| Archetype | Looks like |
|---|---|
| A. Mixed format | Sections of MCQ or definitions, short answer, calculations and long answer (or any 2+ types) |
| B. Objective only | MCQ, true/false, matching, fill-in |
| C. Essay only | Written responses to prompts; maybe open-book; usually graded by rubric |
| D. Computational only | Problem sets solved by hand |
| E. Other | Case analysis, oral, coding, take-home: adapt the closest archetype and say what you changed |

**Also extract:**
- the sections, the question count and points per section
- the duration, the allowed aids
- topic weights, and what is explicitly excluded
- which skills the guide flags as fair game even though they're absent from the practice paper

**Confirm with one AskUserQuestion.** Put the detected archetype, a one-line evidence summary, the section list and the scope in the question text, with "Looks right" as option 1 and corrections as the others.

Ask in the same call:
- **Teaching style for the main chat:**
  - Socratic: questions first, one at a time.
  - Explain-then-test: a short explanation and worked example from the sources, then 2 or 3 check questions.
  - Quiz-first: diagnostic questions; teach only what's missed.
- **How to split the practice chats** (Phase 4 gives the defaults).

## Phase 3: Build the subskill map

- **Break the confirmed scope into subskills** that are concrete and testable, each matching a stated objective or exam skill.
  - 15 to 35 suit a full final; 8 to 15 suit a midterm or quiz.
  - Give them IDs tied to the course structure (e.g. `S12a`, `Ch4b`, `Theme2`).
- **For each subskill, record:**
  - where it lives in the sources (doc and section)
  - which question types test it
  - a rough weight (high / medium / low, from the practice paper and the study guide's emphasis)
- **Starting levels:** 0 everywhere if the user said "assume I know nothing". Otherwise run a 3 to 5 question diagnostic in the main chat before teaching, then set the levels.
- **Level scale:** 0 unaware · 1 heard of it · 2 can follow · 3 can do with help · 4 independent · 5 can teach it / handle edge cases. The target is 4 everywhere.

## Phase 4: Choose the chat architecture (the user decides)

Offer the split options, with the archetype's default first. Let the user rename, merge or add chats. Keep the total between 3 and 7 practice chats.

**By question type** (default for A):
- One chat per section type, e.g. MCQ/definitions, short answer, calculations, long answer.
- Split calculations into two chats (I and II, by module) when there are more than about 10 distinct calculation skills.

**By topic or module** (default for B and D):
- One chat per module or topic group (3 to 6 chats). Each one drills in the exam's own format: MCQ for B, problems for D.
- Add a mixed-review chat that draws from every taught topic.

**By essay theme** (default for C):
- One chat per theme or likely prompt. Cluster themes from the syllabus units, past prompts and the study guide.
- Each chat owns its theme's arguments, evidence and counterarguments, and grades against the professor's rubric (Phase 7).

**Always, whatever the split:** one **mock-exam chat** that mirrors the real paper's structure, point values and time limit, with fresh questions every time.

## Phase 5: Build the schedule

**Rules:**
- Count the days from today to the day before the exam.
- **Days 1 to about 60%:** learn new material, highest weight and most computational first. Group topics that share a formula or idea, e.g. softmax, then logit, then attention.
- **Daily shape:**
  - 10 to 15 min of spaced warm-up on earlier topics, in a practice chat
  - Block A: learn in the main chat
  - Block B: drill in the practice chats that match the day's topics
- **Last 2 or 3 days:** two timed mocks, each followed by repair of the 3 weakest subskills. Include a blank-page recall session for formulas or key arguments.
- **Day before the exam:** nothing new; stop early; sleep.
- **Exam morning:** a 10-minute warm-up only.
- **Fit around reality:** respect the user's other exams, the daily hours, and external dates (practice-key release, office hours, review session).

Present the schedule as a table: Day | Block A (main chat) | Block B (practice chats).

## Phase 6: Write the Project docs

Use the Projects tool. Folder: `<Course code>/exam-prep/`.

**Source docs.** Save the extracted text of the study guide, the vocabulary, the practice exam (and key) and the syllabus's exam section, so every practice chat can read them.
- `project_write` with `local_path` requires that you have Read the whole local file in this session. Split large texts into parts of about 1,000 lines, Read each part in full, then write each one.
- Name the parts by their range (e.g. `Study Guide Part 1 (S10-S15).md`).
- These are the user's own course materials, kept in their private Project. Don't publish them anywhere else.

**`Tracker.md`.** Use the template below, filled in.

**`Practice Chat Prompts.md`.** The prompts from Phase 7.

### Tracker template

```markdown
# <Course>: Exam Study Plan and Progress Tracker

The single shared state for every chat in the "<Project name>" project. The main chat and every practice chat read this before starting and update it after finishing.

## Exam facts
- When / where / duration / aids:
- Scope (and the source that sets it; note any overridden contradiction):
- Format (archetype; sections, points, question styles):
- Practice/past exam map (question → skill → points), and items flagged "fair game though not on the practice paper":
- Sources in this project: <list of source docs>

## Schedule
| Day | Block A: learn in main chat | Block B: practice chats |

## Chats in this project
| Chat | Function | Draws from subskills |

## Skill map
Levels: 0 unaware, 1 heard of it, 2 can follow, 3 can do with help, 4 independent, 5 can teach. Target 4.
| ID | Subskill | Weight | Level | Taught | Practice (correct/attempted) | Notes |

## Priority queue (practice chats draw from the top)
1. ...

## Misconceptions and recurring errors
- date, ID, the specific error. Mark "fixed" after 2 clean answers on different days.

## Session log
- date, chat, subskills, score, the one thing to fix.

## Protocol for every chat in this project
1. Start: read this whole tracker, then the relevant source docs. Say in one line which subskills you'll target and why.
2. Question mix: about 60% from the top of the priority queue and open misconceptions, 25% spaced review of stronger taught subskills, 15% the most recently taught subskill. Topic and theme chats apply the mix within their own subskills. Never drill an untaught row; an objective chat may preview vocabulary, labeled as preview.
3. Fidelity: match the real exam's style, notation and difficulty. Use new numbers and new prompts, never copies of worked examples or practice questions. Never contradict the sources.
4. Grading: strict; partial counts as wrong in the tally. Reveal the correct working only after the student's attempt. Log every distinct error type.
5. End of session ("log it"):
   - Update Practice counts.
   - Lower a Level by 1 after 2 misses on the same subskill in one session. Raise it only after 2+ independent, unprompted correct answers, and never above 4 from a practice chat.
   - Add or close misconceptions, append a session-log line, and rewrite the priority queue.
6. Writing: if you can edit project docs, re-read this file, change only what's needed, and write the whole file back, keeping other chats' lines. If you can't, end with a fenced block titled `TRACKER UPDATE` holding exactly those changes; the student pastes it into the main chat.
7. Only one chat writes at a time.
```

## Phase 7: Write the practice-chat prompts

Every prompt starts with the **common header**, then adds the body for its function. Fill in the angle brackets. Fill the skill pools from the subskill map, listing the concrete skills by name, not "everything".

**Common header:**
```
You are my practice partner for <course> <exam> (<date, time>, <mode>, <aids>). This chat's function: <function>.
First read the project doc "<path>/Tracker.md" and follow its "Protocol for every chat in this project" exactly (question mix, strict grading, end-of-session update). Source material: <source doc names> in this project. Stay inside <scope>.
```

### Function bodies

**MCQ by question type** (all topics):
- 4-option single-best-answer questions, one concept each, whose distractors are near-misses.
- List the course's commonly confused pairs explicitly.
- Mix in reverse items (definition → term) and "which is FALSE" items.
- Rounds of 10, one question at a time.
- After each answer: right/wrong, why the right answer is right, why the option picked fails.
- After each round: the score, then make the student restate each missed term from memory.

**MCQ by topic** (one chat per module): same format, limited to `<module subskills>`.
- Within the topic, rotate the subskills and push difficulty up after 3 correct in a row.
- Every 3rd round, add 2 cross-topic questions that link this module to earlier ones.

**Short answer:**
- List the course-specific item types (classify / place on a framework / justify with the deciding number / audit a claim / "when would this NOT work").
- One question at a time, with its point value.
- Grade against a rubric stated after the answer: the right call, the deciding feature or number named, the consequence.
- Then show a full-marks model answer in at most 3 sentences.

**Calculations** (one or two chats by module):
- List the skill pool by name.
- One exam-style problem at a time with fresh numbers and a target time of about 1 minute per point.
- The student shows every step (typed or a photo of handwritten work).
- Point to the FIRST wrong step and have them fix it before revealing anything.
- Require a closing sentence that interprets the result.
- Modes: "drill <skill>" (until 2 clean in a row) or "mixed".

**Essay theme** (one chat per theme):
1. **Rubric first.** Look for the professor's rubric in the sources: syllabus, assignment sheets, past graded essays. If none exists, reconstruct one from the course's learning objectives and the study guide, and label it "reconstructed". Show it once at the start of the chat.
2. **Theme map.** Build a map from the sources: the core claims, the evidence and examples (with source locations), the strongest counterarguments, and the course terms the grader will look for.
3. **The loop.**
   - Give a likely prompt in exam style.
   - Socratic on the thesis first: what is your claim, and what would a critic say?
   - The student writes (timed, at the exam's minutes-per-essay, typed or as a photo).
   - Grade each rubric criterion with points and a one-line reason.
   - Show ONE model paragraph for the weakest criterion, never a full model essay.
   - Have the student rewrite that paragraph.
4. **Track** per-criterion scores in the Notes column for this theme's subskills.

**Long answer / case** (mixed exams):
- Multi-part business or applied cases (20 to 30 pts) that tie modules together: a calculation, a judgment with its deciding number, "argue both sides" grounded in specific evidence, and "say when it would not work".
- Rubric grading per part.

**Mock exam** (always):
- A full paper given all at once, mirroring the real structure, sections, point values and time limit. Fresh questions every time.
- The student says "start" and "done"; report the elapsed time.
- Answers come typed or as photos of handwritten pages.
- Grade every part with points and give the total, then the 3 biggest point losses and the fix for each.
- Essay exams: the same timed format, graded by rubric.
- Objective exams: report the score by topic.

**After writing the prompts:**
- Save them to `Practice Chat Prompts.md`.
- Also give them to the user in chat as copyable code blocks, with these steps:
  1. Open the Project.
  2. Start a new chat inside it.
  3. Paste one prompt and send it.
  4. Rename the chat.
  5. Reuse the same chat for later sessions.
  6. Say "log it" at the end of each session.
  7. Paste any `TRACKER UPDATE` block into the main chat.
- Tell them to practise only topics the main chat has taught.

## Phase 8: Extras (offer the ones the user wants)

**Calendar study blocks** (Google Calendar tools):
- After the user approves the schedule, create one event per study block on their own calendar, in their time zone.
- Title example: "DSO 429: Block A, S12 A/B testing". Put the matching practice chat in the description.
- Add the exam itself if it's missing.
- Confirm the list of events before creating them. Don't invite anyone.

**Formula / cheat sheet:**
- **If a cheat sheet is allowed:** build it within the stated limits (size, sides, handwritten or not). Content: the formulas, each with its trap (the common mistake from the sources) and one tiny worked check. Make it a document artifact the user can print or copy by hand. Remind them that writing it out by hand is part of the studying.
- **If none is allowed:** build a recall sheet for blank-page practice. The user writes it from memory, then checks against it. Add a "formula recall" item to the last 2 days of the schedule.

## Phase 9: Run the main chat

**Teach in the style the user chose:**
- **Socratic:**
  - Ask one question at a time and stop.
  - On a wrong answer, ask a narrower question that exposes the contradiction.
  - Explain directly only after 2 or 3 failed attempts, then re-test the idea from another angle.
  - Give a short explanation only for material that can't be derived.
- **Explain-then-test:**
  - Teach briefly with the course's own worked example.
  - Ask 2 or 3 check questions in exam style, one with new numbers.
  - Re-teach only what was missed.
- **Quiz-first:**
  - Ask 3 diagnostic questions per subskill.
  - Teach only the misses, then re-test.

**Every session:**
- Read the tracker first: it picks up practice-chat results and any pasted `TRACKER UPDATE` blocks, which you apply.
- Follow the schedule. If the user is behind, re-plan the remaining days and update the schedule table.
- Interleave spaced review of earlier subskills without warning.
- At the end, update the tracker: Taught dates, Levels (raised only on demonstrated performance across 2+ checks, at least one unprompted), misconceptions, the session log and the priority queue.
- Point the user to the practice chats that match what was just taught.

## Rules and pitfalls

- **Scope:** never teach outside the confirmed scope. When sources conflict, ask; don't pick silently.
- **Fidelity:** use the course's notation, numbers and terminology, because the grader expects them. Every practice question needs fresh numbers.
- **Strictness:** don't flatter. Levels are earned, and a vague answer is wrong until probed.
- **Honesty:** say what you inferred (for example, the format when there is no practice exam) and what you couldn't reach (a failed LMS connection).
- **Practice timing:** practice chats run one at a time when they write to the tracker.
- **Last day:** no new material on the day before the exam.