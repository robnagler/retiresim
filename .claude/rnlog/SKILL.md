---
name: rnlog
description: Maintain a project's log.md with every prompt and its answer/action logged, verbatim, timestamped, newest-first. Use when the user asks to log prompts/sessions in a project, or says "log this", or invokes /rnlog to turn the discipline on for the rest of the session.
user-invocable: true
allowed-tools:
  - Bash
  - Read
  - Edit
  - Write
---

# /rnlog — Per-Project Prompt/Action Log

Once invoked, this discipline applies to **every remaining turn in this
project for the rest of the session** -- not just to the turn that invoked
it. Re-check it after any long gap or context compaction (see "Recurrence
risk" below).

## File

`<project-root>/log.md`. Create it if missing, with a `# Log` header. If the
project already has a `log.md`, use it as-is and keep appending to its
existing structure.

## No PII or real data, ever -- this file gets pushed to a public repo

This is the single most important rule in this skill and overrides
everything else here, including "log the literal prompt text" below.

`log.md` is a tracked, committed file that gets pushed to a git remote --
treat every repo as potentially **public** unless you have explicitly
confirmed otherwise for that specific project. Never write real personal
data into it: names, real dollar amounts/balances, birthdates or birth
years, addresses, account numbers, real employer names, or any other
identifying or sensitive detail -- whether it comes from the user's prompt,
a pasted terminal output, a config file, or your own analysis of either.

- **Summarize the meaning, not the values.** Instead of "balance dropped
  from $500,000 to $480,000 after a $25,000 withdrawal," write "the
  taxable account balance dropped after a shortfall-covering withdrawal."
  Instead of "birthYear:1970, claimAge:67 -> startYear:2037," write "SS
  start year is derived from birth year plus claim age, both already in
  the user's config." (Those digits are fictional stand-ins for the
  pattern being illustrated -- never copy real values from an actual
  project into an example, even a "before" example of what not to do.)
- This applies retroactively too: if you discover real data already sitting
  in `log.md` (or realize a config file that held it isn't actually
  gitignored), stop and flag it to the user prominently rather than quietly
  fixing only new entries going forward -- data already committed and
  pushed is already exposed regardless of any later edit, since git history
  keeps every prior version. Editing the current file does not remove it
  from history; that needs a separate, explicit decision from the user
  (rewriting history is destructive and doesn't guarantee removal from
  forks/caches/etc. -- never do it unilaterally).
- Test data, round numbers, and clearly-fake illustrative examples are
  fine and encouraged when a concrete number genuinely helps explain a
  bug or a calculation -- the point is never to launder real personal data
  through a "just for illustration" excuse. If in doubt, don't use a real
  number, even a partially-redacted or derived one (a computed tax amount
  or a bracket boundary can still leak the real inputs it came from).
- This rule applies to any file this skill or its host project writes that
  ends up tracked in git -- not just `log.md`.

## Format

```
# Log

## YYYY-MM-DD

* HH:MM:SS **Prompt**: "<verbatim prompt text>"
* HH:MM:SS **Answer**: <1-3 sentence summary, for pure Q&A turns with no file changes>
* HH:MM:SS **Update**: <1-3 sentence summary of what changed/was done -- rely on `git log`/`git diff` for the full detail, don't duplicate it here>
```

- One `## YYYY-MM-DD` section per calendar day.
- **Newest-first**, both across day sections and within a day's bullets.
  New entries always go at the **top** of the current day's section, never
  appended at the bottom.
- The verbatim `**Prompt**` bullet is logged **before** doing any work the
  prompt asks for.

## Core rules

1. **Log the literal prompt text**, not a paraphrase or summary. Use the
   user's exact words in the `**Prompt**` bullet -- **except** where that
   text itself carries real PII/data per the rule above (e.g. the user
   pastes a terminal output full of real dollar figures and asks you to
   analyze it). In that case, don't reproduce the sensitive parts verbatim:
   log the instruction/request itself literally, and replace the sensitive
   payload with a short bracketed description of what it was (e.g.
   "[pasted terminal output with real account figures, omitted]").
   Verbatim-but-redacted beats verbatim-and-leaked.

2. **Every turn gets both a Prompt bullet and a matching Answer/Update
   bullet** -- including pure question-and-answer turns with no file
   changes. Don't let a run of quick questions lull this into "I'll just
   answer in chat and skip the log." A logged Prompt with no following
   Answer/Update is a bug in this discipline, not an acceptable shortcut.

3. **Keep Answer/Update bullets short -- one to three sentences.** `git
   log`/`git diff` already have the full, precise detail of what changed
   (commit messages, actual diffs); log.md's job is to be a fast index of
   *what happened when*, not a duplicate narrative. Say what was done and
   why in brief, not the full reasoning, every file touched, every test
   added, or blow-by-blow mechanism. If you catch yourself writing more
   than ~3 sentences, cut it down before saving -- the detail belongs in
   the commit, not the log.

4. **Always call `date` fresh for every single bullet** -- never reuse one
   turn's captured timestamp across its own Prompt bullet and its
   Answer/Update bullet. Reusing a timestamp creates a same-second tie,
   and same-second ties sort inconsistently, silently breaking strict
   newest-first order relative to other turns (the symptom: two Prompt
   bullets ending up adjacent with no response between them). Run
   `date '+%H:%M:%S'` (or `+%Y-%m-%d %H:%M:%S %z'` if you need the date
   too) immediately before writing each bullet, right before the Edit/Write
   call that appends it.

5. **Insert at the top of the current day's section**, immediately after
   the `## YYYY-MM-DD` header (or after the most recent bullet if you're
   appending the second half of a turn, e.g. a Prompt followed shortly by
   its own Update). Never append to the bottom of the file or the bottom
   of the day's section.

6. **Never write a literal `xx` placeholder or a prose-only
   "(time not captured)" tag** for a timestamp you didn't capture live.
   If you must backfill a bullet after the fact (e.g. you realize you
   forgot to log an Answer for an earlier turn), write your best-estimate
   real time in `HH:MM:00`-style format, and label the bullet text itself
   `(added retroactively, missed logging it in real time)` so it's clear
   the timestamp is an estimate, not a live capture. Insert it at its
   correct chronological position among the existing bullets, not just at
   the current top. When backfilling a whole Prompt/Answer pair together
   with a shared estimated timestamp, still order them newest-first like
   everything else: the **Answer** bullet goes *above* its **Prompt**
   bullet (Answer happened after Prompt, so it's newer), not below it --
   don't default to writing them in reading order just because the
   timestamps tie.

## Recurrence risk

This discipline is prone to silently lapsing after a long session or a
context-compaction boundary -- you start answering questions directly in
chat without writing the Answer bullet at all. When resuming work in a
project that uses this skill (especially right after a compaction), check
the last several `log.md` entries for an orphaned `**Prompt**` bullet with
no `**Answer**`/`**Update**` following it before continuing new work. If
you find one, backfill it per rule 5 before moving on.
