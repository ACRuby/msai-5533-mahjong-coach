# 0178 — Dragon Index lessons, and testers open every lesson

- **Status:** Accepted (Abby, Nov 29, 2026). She asked for "a lesson for scoring" and chose "Both": the game-scoring lesson is decision 0179, and this one covers the Dragon Index side. Her answers on Nov 29: the levels are called "What / How / Improve", build "All at once", Speed "Wait until it's scored", and "allow testers to open all lessons, even draft".
- **Date:** 2026-11-29
- **Builds on:** decisions 0111 (the lessons), 0132 (testers review the lessons), 0149 (every signed-in player is a tester), 0160 (the lessons build: drafts, practice card, coach-card lessons), 0161 (the coach's voice) and 0169 (the lesson rules). Roadmap: "Lessons for each Dragon Index metric, at three levels" (`metric-lessons`).

## Context

Players can see their Dragon Index and its eight category cards, and the dashboard names a "best growth lever", but nothing teaches what each category grades or how to do better at it. Abby asked on Nov 21 for lessons on each metric, perhaps at three levels, one set per dashboard category, linked from the growth lever, and kept apart from the lessons spec's Advanced Track (Nov 28).

## Decision

- **22 draft lessons, a new track ("index"):** an intro, "How the Dragon Index sees your game", then Passing, Offense, Defense, Exposures, Joker play, Table reading and Finishing at three levels each:
  - **What it measures:** what the category is, its share of the index, and what never counts (luck).
  - **How it's graded:** which choices count, how a choice is marked, and what the grading weighs.
  - **How to raise it:** practice positions on the practice card.
- **Speed has no lessons yet.** Its score mix is still a placeholder, so its lessons wait until Speed is scored (Abby).
- **Only what `docs/metrics.md` says.** Every claim about the index is from the version 1 section, in its simple words. The shares come from the charter constants (`CATEGORY_SHARES`), so they can't drift, and a test fails on any other percentage. No "typical" score is quoted (they are placeholders), and choices are compared in words ("safer", "closer"), never in made-up points. The other numbers are the card's (Runs is worth 25, Pairs 50) and the game's (4 hands, four copies of each tile), and "about 30 points" for a settled player's normal game, which `docs/metrics.md` states.
- **Every practice position is checked by the engine:** which hands a shown set of groups fits, which tiles could help that player, which hand a rack is closest to, and which tiles it leaves over (`apps/web/src/lessons/index-lessons.test.ts`).
- **Coach-card lessons, not the real table.** The roadmap note suggested planned deals on the table where it helps; decision 0160 makes every new lesson a coach-card lesson, and that wins.
- **The lesson rules hold:** at most 15 screens, coach lines of 25 words or fewer, a why on every answer, never "wrong", the answer after two misses, a rule card in every lesson, practice card only. They're drafts (`status: "draft"`) for account holders (`needsAccount`): the index is theirs.
- **Testers open every lesson, drafts included** (Abby: "allow testers to open all lessons, even draft"). Joining is by invitation, so every signed-in player is a tester (decision 0149). While testers review the lessons (`TESTERS_REVIEW_LESSONS`), signed-in players see and open every draft from Learn to play, the lessons spec's drafts as well as these, each marked Draft with Suggest a fix. The Advanced Track's "Opens after the core lessons" lock is lifted for them during the review. Guests still see only the ten lessons. A draft keeps `audience: "admin"`, which now means "waiting for Abby's approval"; admins still open them from the review page, and a draft's way back leads there only for admins.
- **The growth lever links to its lessons.** The dashboard's "Your best growth lever" card shows "Lessons: What it measures · How it's graded · How to raise it" for its category, when the viewer can open them. Speed shows none.
- **Their own list.** Learn to play lists them under "Dragon Index lessons", after the other lessons. The admin review page and `docs/specs/lessons-review.md` give them their own section.

## Consequences

- Testers can open about 50 draft lessons the moment this is merged, not only the ten. Setting `TESTERS_REVIEW_LESSONS` to false goes back to approved lessons only, for everyone but admins.
- When Abby approves a lesson, removing its admin mark and setting it to "approved" makes it available to every account holder.
- Any change to a category in `docs/metrics.md` should be checked against these lessons' words: the review doc (`pnpm lessons:review-doc`) has every line.
- No scoring or rating change, so `docs/metrics.md` is unchanged.
