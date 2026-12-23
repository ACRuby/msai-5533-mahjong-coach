# 0170 — Table lessons: Try this step again after a slip

- **Status:** Accepted (Abby, Nov 29, 2026: "Add Try this step again").
- **Date:** 2026-11-29
- **Builds on:** decision 0111 (lessons on the real table) and decision 0169 (the ten lessons follow the lesson rules, including saving a table lesson's place mid-hand).

## Context

Playing lesson 8 (Joker swaps) through showed that a slip could leave a table lesson stuck. On step 2, once you pick your 6 Crak, the most prominent button is "Discard 6 Crak". Pressing it throws the tile the swap needs. The step still said "You hold the real 6 Crak. Swap it for South's Joker.", Next stayed off, nothing explained what had happened, and the only way out was Start over, back to step 1. Lessons 6 and 7 could get stuck the same way: throwing a 5 Bam before the call, letting South's 5 Bam go by, throwing a Dot instead of North, or discarding the winning hand instead of declaring it. Lesson 6 even told players "If it slips by, press Start over."

## Decision

- **A table step can say when it can't be done any more** (`stuck` on a table step: a test of the table, and a plain line). When that's true, the line shows in the place of the step's "done" line, read out to screen readers, with a **Try this step again** button.
- **Try this step again puts the table back to how it was when you arrived at the step.** The table lesson already keeps a log of everything that changed the table, to pick up mid-hand (decision 0169). It now also notes how far into that log the current step began, cuts the log back to there, and replays it onto the same deal. Nothing else is lost: earlier steps stay done, and the rest of the lesson is as before.
- **Where the step began is saved with the game** (`stepStart` in the table log, in the browser and on the account), so the button still works after a reload. An older save without it goes back to where you are.
- **The slips covered:**
  - Lesson 6: throwing a 5 Bam on step 2 ("That was one of your 5 Bams. You'll need both in a moment."); South's 5 Bam going by without a call on step 3 ("The 5 Bam went by without a call."). Step 2 is now done only while you still hold both 5 Bams, and step 3 no longer tells you to press Start over.
  - Lesson 7: throwing a tile of the hand instead of North on step 2 ("That tile was part of your hand, so it can't be finished now."), so step 2 is now done only when North is thrown; and on step 4, discarding instead of declaring, or a false mahjong ("That chance has gone: a win is declared before you discard, with the tiles lined up in the card's order.").
  - Lesson 8: throwing the 6 Crak before the swap ("Your 6 Crak is gone, so there's nothing to swap for the Joker now."). Throwing another tile isn't a slip: the swap can wait for your next turn.
- The lines follow the lesson rules: 25 words or fewer, never "wrong", draft words for Abby's review. They're in the audio lines (`{stepId}.stuck`) and in the review doc.

## Consequences

- A slip costs a moment, not the whole lesson, and the player learns what went wrong.
- Lessons 4, 5 and 10 have no stuck rules: any pass or discard does what their steps ask.
- A new table step that needs a particular tile or move should say when it's stuck. Tests in `apps/web/src/lessons/stuck.test.ts` play each slip on the lesson's real table.
