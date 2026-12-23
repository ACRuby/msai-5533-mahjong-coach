# 0069 — Lessons, coaching and the after-game review may show card hands

- **Status:** Accepted (decided by Abby, Nov 3)
- **Date:** 2026-11-03
- **Changes:** the README charter line "The real card is never sent to players' browsers" (one exception); fits decision 0044 (no hints at rated and practice tables)

## Decision

- **At most 3 hands at a time.** In lessons and coaching play, the coach may show:
  - the 3 hands the judge rates most likely to finish from the player's current tiles;
  - each with the tiles still needed.

  Never the whole card, and never a list to browse.

- **The after-game review, too, rated games included** (added by Abby, Nov 3):
  - for a moment in the game, the review may show the 3 hands the player was closest to then, with what was missing;
  - nothing is shown during play.
- **Never during play at rated and practice tables.** They stay hint-free (decision 0044).
- **The server chooses.** The server picks the hands and sends only those lines to the browser. This is the one exception to "the real card is never sent to players' browsers".
- **The practice card until the licence is confirmed.** Real-card hands don't ship until the NMJL confirms the licence allows showing lines of the card this way (roadmap: "Confirm the NMJL license allows showing hands in coaching"). Until then:
  - lessons and coaching use the practice card;
  - the review shows hands only for games played on the practice card. Rated games are played on the real card, so their reviews show none yet.

## How it's built

- **The limits are charter constants** (`packages/rating/src/charter.ts`), with guard tests:
  - `COACH_MAX_HANDS = 3`;
  - `SHOW_REAL_CARD_HANDS = false` (one switch for lessons, coaching and the review).
- **`likeliestHands(card, seen)`** (`packages/analysis/src/coach-hands.ts`) works from what the player can see.
  - It ranks the hands by the judge's chance of finishing them, then by higher value, then card order, so the same tiles always give the same lines.
  - It returns at most `COACH_MAX_HANDS` lines: each hand as players write it, its value, the chance, and the tiles still needed (and how many of them may be Jokers).
- **`closestHandsThen(card, seen)`** is the review's version. It works from what the player could see at that moment and ranks by fewest tiles away, then the judge's chance, then value, then card order. It also returns at most `COACH_MAX_HANDS` lines.
- **`coachingCard(real)`** returns the practice card while `SHOW_REAL_CARD_HANDS` is off. **`mayShowHands(card)`** says whether a card's hands may be shown at all: the practice card always, the real card once licensed.
- **Tests** check every decision moment of two whole bot games, from every seat: a coaching view and a review moment never hold more than 3 card lines, each a different hand from the card.

Lessons, coaching play and the after-game review aren't built yet. When they are, their screens get hands only through `likeliestHands` and `closestHandsThen`.

## Consequences

- Turning on real-card hands is a one-line charter change (`SHOW_REAL_CARD_HANDS`), made only after the NMJL confirms. The same check is needed for each new card year.
- The browser never receives the card itself, in coaching or the review, only these lines.
