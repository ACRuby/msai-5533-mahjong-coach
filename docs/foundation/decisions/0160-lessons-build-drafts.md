# 0160 — Building the lessons spec as drafts, on our practice card

- **Status:** Accepted (Abby, Nov 28, 2026: "Build the lesson plan in the spec as DRAFT lessons, so I can review all of them at once at the end. Nothing goes live until I approve it.")
- **Date:** 2026-11-28
- **Builds on:** decisions 0069 (lessons show only the practice card until the NMJL licence is confirmed), 0111 (the ten lessons; Abby signs off each one) and 0132 (testers review the lessons).
- **Plan:** [`docs/specs/lessons-build-plan.md`](../specs/lessons-build-plan.md), from the spec [`docs/specs/lessons-build-spec.md`](../specs/lessons-build-spec.md).

## Context

The lessons spec (exported from claude.ai, Nov 28) plans about 55 lessons: four Guided Hands that follow one deal from the deal to mahjong, the missing core lessons, and an Advanced Track. It was written before anyone checked the repo, so it invents its own 6-hand practice card, its own tiles-away function and its own components, and asks to record time, tries and hints on every screen.

## Decision

- **Our practice card, everywhere.** The spec's invented card isn't built. Every answer key is worked out by the engine, not counted by hand.
- **Tiles away comes from the engine.** `handProgress` already counts tiles away (the coaching table and the judge use it). A thin, pure lesson helper (`apps/web/src/lessons/tiles-away.ts`) pins a version ("in Dots", "starting at 3") and says which tiles fit. The spec's test cases are rewritten for our card.
- **A new Guided Hands deal.** Our card has no Evens section, so the spec's deal can't teach its idea. An engine search found a deal that teaches the same four things (a clear main plan, a backup that shares tiles, a tempting trap, exactly three loners): 3 Dot ×2, 4 Dot ×3, 5 Dot ×3, 9 Crak, North, Red Dragon, Flower, Joker. Runs is the main plan (5 away), Flowers the backup (6), Pairs the trap (7). The practice deal follows the same idea in Bams, with Like numbers as the backup.
- **New lessons are admin only until Abby approves them.** While testers review the ten lessons (`TESTERS_REVIEW_LESSONS`), any lesson in the list is shown to every player. So each new lesson carries an admin-only mark: it's left out of the lessons list and won't open for players. Abby opens it from an admin review page. Approving it means removing the mark (and setting `status` to "approved").
- **The ten live lessons don't change during the review.** New player features (a why on every option, the answer after two misses, saving the screen) switch on for the new lessons only.
- **No timing.** Abby, Nov 28: "I do not care how long the lessons take, I do not want to record them, I just want the content bite sized." Lessons stay bite-sized by tests: at most 15 screens, coach lines of 25 words or fewer.
- **Lesson visit counts instead.** Abby: "I would like to know how many users, unique IPs are hitting the lessons." The server counts opens per lesson, unique connections and unique signed-in players. It keeps only keyed hashes of IP addresses and account ids, never the addresses or ids themselves, and deletes each record after 90 days (Abby's answer).
- **Core lessons are for everyone; Advanced lessons need an account.** Abby: "Non account holders can see the advanced lessons but they should be grayed out with a message that says for account holders." For account holders they open after the core lessons.
- **The Advanced Track stays separate** from the roadmap's "Lessons for each Dragon Index metric" (Abby's answer).
- **Guided Hands 2–4 are coach-card lessons**, like lessons 1–3, showing the same hand at each moment of a scripted hand. On the real table the player's own passes and discards would pull the hand away from the script. Tests check the script with the engine: no Joker is ever passed, no tile appears more often than the set has it, every "N away" is what the engine counts, each call finishes a group of the hand, and the end really is mahjong.

## Consequences

- Built in stacked pull requests, in the plan's order, and none merged until Abby has reviewed the drafts together.
- No badges are added: the spec's "Hand Picker" badge waits for Abby, like the lessons badge (decision 0111).
- When new lessons go live, the help chat's knowledge base gets their names (decision 0139), and "What we record and why" already lists the visit counts.
- No scoring or rating changes, so `docs/metrics.md` is unchanged.
