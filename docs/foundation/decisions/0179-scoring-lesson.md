# 0179 — A lesson of its own for game scoring

- **Status:** Accepted (Abby, Nov 29, 2026: "we also need to add a lesson for scoring"; asked which scoring, she chose "Both": game scoring as a lesson of its own now, and lessons on how the Dragon Index rates players as their own piece of work).
- **Date:** 2026-11-29
- **Number:** first written as 0175; renumbered on Nov 29, 2026, when `main` took 0175 for the paper scroll (and 0176–0178 were taken).
- **Builds on:** decision 0160 (the lessons build: new lessons are admin-only drafts until Abby approves them) and decision 0169 (the ten lessons follow the lesson rules).

## Context

Lesson 9, "Dead hands and scoring", covers both dead hands and who pays what, in nine steps. The lessons spec plans "6.3 Scoring and settling up" as a lesson of its own in module 6, How games end; until now lesson 9 stood in for it. Abby asked for a scoring lesson.

## Decision

- **A new draft core lesson, 6.3 "Scoring and settling up"** (`LESSON_SETTLING_UP` in `apps/web/src/lessons/core-lessons.ts`), in module 6 right after lesson 9 and before "Common mistakes". Fourteen steps: what a hand is worth, the thrower paying double, self-drawn wins paid double by everyone, no Jokers doubling it again (never for Pairs hands, which are all pairs and singles), wall games and dead hands, a game's four hands adding up (a total can go below zero), and who wins the game (most points, then most hands won, then a shared place). Two rule cards.
- **Every number comes from the game's own scoring** (`packages/engine/src/scoring.ts`) and the practice card's printed values; `apps/web/src/lessons/scoring-lesson.test.ts` works each one out with the engine. No number in it was chosen for the lesson (CLAUDE.md rule 13).
- **Lesson 9 stays as it is for now.** Abby's answer said lesson 9 would then cover dead hands only, but lesson 9 is live for testers and new lessons stay drafts until she approves them. So when she approves 6.3, lesson 9's payment steps (5 to 8) come out in the same change, and lesson 9 becomes "Dead hands". Until then the two overlap.
- **The Dragon Index side** (lessons on how the index rates a player, one set per metric) is its own piece of work, in its own session and PR, following the roadmap item "Lessons for each Dragon Index metric, at three levels".

## Consequences

- 33 new draft lessons to review instead of 32; 6.3 is in `docs/specs/lessons-review.md` and its lines in `docs/specs/lesson-audio-lines.csv`.
- Approving 6.3 has a follow-up: trim lesson 9 to dead hands, update its title, review note and rule cards.
