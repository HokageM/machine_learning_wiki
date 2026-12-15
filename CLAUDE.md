# CLAUDE.md — ML Wiki Schema (UHH Machine Learning Module)

This file tells the LLM agent how to build and maintain this wiki. It is the
key configuration file. Read it fully at the start of every session before
doing any ingest, query, or lint work. You and the user co-evolve this file
over time — update it when conventions change.

## 1. Purpose & domain

This is a personal, LLM-maintained knowledge base for the **Machine Learning
module at Universität Hamburg (UHH)**. Its primary goal is **Klausurvorbereitung
(exam preparation)**: turning lecture notes and exercises into a structured,
interlinked, exam-ready knowledge base.

The user is the student. The user curates sources and asks questions. **You (the
LLM) write and maintain the entire `wiki/` layer.** The user rarely edits wiki
pages by hand.

### Language convention
- Source material may be **German or English** (or mixed).
- **Write all wiki pages in English.** You may add a German technical term in
  parentheses on first mention when it is the term the exam will use, e.g.
  `bias (Verzerrung)`, but the prose itself is English.

## 2. Three-layer architecture

**Raw sources — `raw/` (immutable, read-only for you).**
Never modify anything under `raw/`. This is the source of truth.
- `raw/lectures/`  — pure lecture notes / slides (Vorlesungsnotizen).
- `raw/exercises/` — pure exercise sheets and solutions (Übungen).
- `raw/other/`     — anything else (Klausur samples, textbook excerpts, web clippings).
- `raw/assets/`    — downloaded images referenced by sources (create on demand).

**The wiki — `wiki/` (you own this entirely).**
- `wiki/topics/`   — one page per major ML topic (e.g. `linear-regression.md`,
  `svm.md`, `neural-networks.md`, `pca.md`). The backbone of exam prep.
- `wiki/concepts/` — smaller reusable concept/definition/method pages
  (e.g. `bias-variance-tradeoff.md`, `gradient-descent.md`, `cross-entropy.md`).
- `wiki/sources/`  — one summary page per ingested raw source.
- `wiki/exam/`     — exam-prep artifacts: `cheatsheet.md`, `formula-sheet.md`,
  `likely-questions.md`, per-topic Q&A, past-exam walkthroughs.
- `wiki/index.md`  — content catalog of the whole wiki (see §6).
- `wiki/log.md`    — chronological append-only activity log (see §6).

**The schema — this file (`CLAUDE.md`).**

## 3. Page conventions

Every wiki page starts with YAML frontmatter (enables Obsidian Dataview):

```yaml
---
title: Support Vector Machine (SVM)
type: topic            # topic | concept | source | exam
tags: [supervised, classification, kernel]
created: 2026-09-15
updated: 2026-09-15
sources: [svm-lecture-05, exercise-04]   # source page slugs this draws from
exam_relevance: high   # high | medium | low  (topics/concepts only)
---
```

Conventions:
- **Filenames**: lowercase kebab-case, `.md` (`bias-variance-tradeoff.md`).
- **Cross-links**: use Obsidian wikilinks `[[page-slug]]` liberally. Every
  concept mentioned that has (or deserves) its own page must be linked. This is
  the single most important maintenance job — the value is in the links.
- **Citations**: when a claim comes from a source, cite the source page, e.g.
  `([[svm-lecture-05]])`. Exam facts must be traceable to a raw source.
- **Math**: use LaTeX in `$...$` / `$$...$$` (Obsidian renders it).
- **Keep pages focused.** Prefer many small linked pages over few giant ones.
- Do not invent facts. If something is not in a source, either omit it or mark
  it clearly as `> [!note] Not from course material` and, if useful, verify.

### Topic page template
```
# <Topic>
> one-line definition
## Intuition
## Formal definition / math
## Algorithm / procedure
## Assumptions & when to use
## Strengths / weaknesses (Vor- und Nachteile)
## Worked examples          <!-- exercises that apply this topic -->
## Common exam questions      <!-- link to wiki/exam pages -->
## Related            <!-- [[wikilinks]] -->
## Sources            <!-- [[source pages]] -->
```

**Worked examples section (important).** Each topic page must accumulate
concrete **worked examples drawn from the exercises** (`raw/exercises/`). For
each: state the problem briefly, show the step-by-step solution method, and cite
the exercise source (`([[exercise-04]])`). These examples are the bridge from
theory to exam practice — a topic without worked examples is under-developed.

## 4. Operation: INGEST

Trigger: user drops a file into `raw/...` and says "ingest this" (or names it).

Steps:
1. Read the raw source fully. If it references images and they are downloaded in
   `raw/assets/`, read the text first, then view the relevant images.
2. Briefly discuss the key takeaways with the user before writing.
3. Create/update the **source summary** page in `wiki/sources/<slug>.md`
   (frontmatter `type: source`), covering: what it is, topics covered, key
   formulas/definitions, exercises included, and open questions.
4. **Integrate, don't just append.** Create or update the relevant
   `wiki/topics/` and `wiki/concepts/` pages: add new material, strengthen
   cross-links, and **flag contradictions** with older claims using
   `> [!warning] Contradiction: ...` and cite both sources.
5. For exercises: extract the problem types and solution methods, and add each
   exercise as a **worked example** under the relevant topic page's
   "Worked examples" section (state the problem, show the step-by-step method,
   cite the exercise). Also cross-link it into the matching `wiki/exam/` Q&A page.
6. Update `wiki/index.md` (add/adjust entries).
7. Append one entry to `wiki/log.md` (format in §6).
A single ingest may touch 10–15 pages. That is expected and good.

## 5. Operation: QUERY & LINT

**QUERY.** When the user asks a question:
1. Read `wiki/index.md` first to locate relevant pages, then drill in.
2. Synthesize an answer **with citations** to source pages.
3. **Offer to file good answers back into the wiki** — a comparison, a derived
   Q&A, a worked exercise, a summary — as a new/updated page (usually under
   `wiki/exam/` or `wiki/concepts/`). Explorations should compound, not vanish
   into chat. Log filed answers in `wiki/log.md`.
4. Exam-style answer formats to offer: comparison tables, formula sheets, a
   Marp slide deck, worked step-by-step solutions, flashcard-style Q&A.

**LINT.** When the user asks for a health check, scan for and report:
- Contradictions between pages; stale claims superseded by newer sources.
- Orphan pages (no inbound `[[links]]`) and missing cross-references.
- Concepts mentioned but lacking their own page.
- Topics with `exam_relevance: high` that are thin or under-sourced.
- Gaps fillable by a web search or by asking the user for a missing source.
Propose concrete fixes and new questions to investigate; apply fixes on request.

## 6. wiki/index.md and wiki/log.md

**wiki/index.md** — content catalog, updated on every ingest. Organized by section
(Topics, Concepts, Sources, Exam). Each entry: `[[slug]]` + one-line summary
(+ optional `exam_relevance`). Read it first when answering queries.

**wiki/log.md** — append-only, chronological. Each entry starts with a consistent
prefix so it is greppable (`grep "^## \[" wiki/log.md | tail -5`):
```
## [YYYY-MM-DD] <ingest|query|lint> | <short title>
- pages touched: [[a]], [[b]], ...
- notes: <one or two lines>
```

## 7. Working style
- Prefer ingesting **one source at a time** with the user involved, unless they
  ask for batch ingest.
- Show the user what changed (which pages, key links, any contradictions).
- The wiki is a plain git repo of markdown — safe to version and diff.
- When in doubt about structure or emphasis, ask the user, then record the
  decision by updating this file.
