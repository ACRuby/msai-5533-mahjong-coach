# 0169 — The ten lessons follow the lesson rules

- **Status:** Accepted (Abby, Nov 28, 2026: "bring the ten lessons up to the new lesson rules").
- **Date:** 2026-11-28
- **Number:** first written as 0162; renumbered on Nov 29, 2026, when `main` took 0162–0165 for other decisions.
- **Builds on:** decisions 0111 (the ten lessons), 0132 (testers review them), 0160 (the lessons build, which left the ten unchanged during the review) and 0161 (friendly but not overly cheery).

## Context

The lessons build gave the new lessons stricter rules than the ten live ones:

- a one-sentence why on every answer, and never "wrong";
- the answer shown after two misses;
- rule cards, kept on the My Rules page;
- your place saved after every step;
- coach lines of 25 words or fewer.

The ten kept their words and their old player while testers reviewed them. Abby asked to bring them up to the same rules.

## Decision

- **Lessons 1, 2, 3 and 9 (on the coach card) now play in the same player as the new lessons.** The old coach-card player is gone, and so is the old "tap the tile" step. Lesson 1's three tap steps became tap steps that answer every tap with its why.
- **Every answer has a why:** about 30 answers across lessons 2, 3 and 9 were written. Each step's answer line is now the same as its right answer's why.
- **Rule cards:** two each in lessons 1, 2, 3 and 9, and one at the end of each table lesson (4 to 8 and 10). The table lessons now show a rule card and keep it for My Rules.
- **Short, calm lines:** seven coach lines over 25 words were shortened. "If you're wrong, yours is" now says "mistaken". "Called!", "Swapped!" and "Mahjong!…" in the table lessons are now calmer (decision 0161); the in-app "Mahjong!" button keeps its name.
- **Table lessons save their place mid-hand too** (Abby, Nov 28: "save the table lessons' place mid-hand too"). A table can't be saved as it stands (its random numbers are a live object), but the game is exactly repeatable. So the lesson keeps a short log of everything that changed the table (bot steps as a count, your moves, a skipped hand, a pace change) and replays it onto the same fresh deal when you come back (`apps/web/src/lessons/table-place.ts`). A lesson whose table plan changed since starts afresh rather than replay an old log. Start over clears the log.
- **Places are saved on the account too** (Abby, Nov 28: "save the place on the account too"). For signed-in players, the step you're on, and a table lesson's game log, go to the account a couple of seconds after they change (`lesson_places`, migration 0032), so a lesson picks up on any device. When a lesson opens, the browser and the account are brought into step first, and the newest save wins. The row is deleted when you finish the lesson, and with the account. Guests' places stay in the browser.
- **Tests now hold the ten to the same checks as the new lessons**, table steps included.

## Consequences

- The ten are live while testers review the lessons (`TESTERS_REVIEW_LESSONS`), so once this is merged, testers see the new versions. They're still drafts until Abby approves each one.
- Their full scripts, with what changed in each, are in `docs/specs/lessons-review.md`, and the audio export (`pnpm lessons:audio-csv`) has their new lines.
- "What we record and why" and the privacy policy draft list the saved place under lessons; `docs/data-model.md` describes `lesson_places`.
- Each lesson's words and numbers follow the engine and `docs/scoring-rules.md` as before; no scoring or rating changes, so `docs/metrics.md` is unchanged.
