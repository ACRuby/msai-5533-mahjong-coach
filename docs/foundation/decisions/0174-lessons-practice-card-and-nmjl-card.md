# 0174 — Lessons: print or save the practice card, and buy this year's NMJL card

- **Status:** Accepted (Abby, Nov 29, 2026: "if someone is doing lessons recommend that they print or save a practice card and recommend that they purchase a NMJL card to allow for easier play with others". Asked where it shows, she picked the lessons list plus the end of lesson 2; asked about a link, she picked a plain link to the NMJL's own site.)
- **Date:** 2026-11-29
- **Builds on:** decision 0069 (the real card never reaches the browser; the practice card is ours and may be shown anywhere), 0111 (Learn to play), the quick reference recommendation on the lessons list (lessons build 10, decision 0169's pull request), and the Charter's ad rules.

## Context

People learning in the app use our practice card: the lessons and practice games are built on it. Having it on paper beside them while they learn helps, as the quick reference already does for the rules. There was no way to see the whole practice card at once, let alone print it.

Learners also need to know that the practice card is only for learning. Real American mahjong tables play the official National Mah Jongg League card, which has different hands and is new every year, so anyone who wants to play with others needs to buy that card.

## Decision

- **A printable practice card.** A new window, **Open the practice card**, shows every line of our practice card, grouped by section in the card's order, drawn the same way the lessons draw lines (suit colours, X or C, value). Print prints just the card on one Letter page, black on white, the same way the quick reference prints (it reuses the quick reference's print helper). To save a copy, players choose Save as PDF in the print window, and the window says so.
- **Only our practice card can be printed.** It's drawn straight from `PRACTICE_CARD` in `@dragon/engine`, a card with no year. The NMJL card is never in the browser, so it can't be shown or printed here, and the sheet says plainly that it isn't the NMJL card. A test checks this.
- **Where it shows (Abby's choice):**
  - **The lessons list**, in the "Before you start" box with the quick reference: save or print the quick reference and the practice card, with a button for each, then **Playing with others?** and why to buy this year's NMJL card.
  - **The end of lesson 2, Reading the card**, while the card is fresh in mind: a short box with **Open the practice card** and the same NMJL line. No other lesson's end shows it, and nothing interrupts a lesson's steps.
- **The why, in plain words:** "Real American mahjong games use the official card from the National Mah Jongg League (NMJL). Its hands are different from our practice card, and a new card comes out every year." Then: buy this year's card from the National Mah Jongg League.
- **A plain link to the NMJL's own site** (`https://www.nationalmahjonggleague.org/`), opening in a new tab, with no tracking, affiliate code or referral, and nothing paid to us. It isn't an ad: nobody pays for it and we earn nothing from it, so the Charter's rule that ads appear only on the social board is unchanged. A test checks the link has no query string.

## Consequences

- No data is recorded and nothing is scored, so `docs/metrics.md` and "What we record and why" are unchanged.
- The practice card window isn't in the menu yet; it opens from the lessons list and the end of lesson 2. Adding it to Menu → Help, next to the quick reference, is a small follow-up if Abby wants it.
- If the NMJL's site address changes, `NMJL_URL` in `apps/web/src/components/PracticeCard.tsx` is the one place to update.
- Built on the lessons build 10 pull request, which adds the "Before you start" box, so this merges after it.
