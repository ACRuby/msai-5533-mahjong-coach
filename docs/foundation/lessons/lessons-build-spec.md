> _Copied from the private app's repository for this course. The competitor review and the product roadmap are left out._

# Dragon Index Lessons: Build Spec

Nov 28, 2026 · @Abby

**How this fits Dragon Index.** This spec builds on what's already live: the ten lessons, the lesson player with its coach card and planned deals, the coaching table, the help chat, Large display, easy-read tiles, and the app's own practice card (decision 0111 and the [Dragon Index Roadmap](https://claude.ai/artifact/WK943Gx333mniF5VPi3jqk)). Where this doc and the repo disagree, the repo and its decisions win. Use the app's practice card, tile codes, lesson format, and components. The invented Practice Card and schema below show the _shape_ of the content, not something to build alongside what exists.

## Overview

By the end of this lesson, the player can look at 13 tiles and pick a main hand and a backup hand from the card, then point to their "loner" tiles. The whole lesson takes about 4 minutes and has 13 short screens, plus one practice deal.

- **Who it's for:** anyone from age 8 to 88. Assume they know what the tiles look like (from earlier lessons) and nothing else about strategy.
- **Game:** American mahjong (14-tile hands, jokers, a card of hands, the Charleston).
- **Where it sits:** first in a 4-lesson "Guided Hands" series, added alongside the existing ten lessons (it fits right after lesson 2, reading the card). All four lessons follow **the same deal**, so the player watches one hand grow from the deal to Mahjong:
  1. Picking your hand (this spec)
  2. The Charleston: trading away your loners
  3. Playing to Mahjong: drawing, jokers, exposing, switching
  4. Defense: holding the tile your neighbor needs
- **Teaching method:** the coach explains one small idea, then the player does it right away by tapping tiles. Every answer, right or wrong, gets a one-sentence "why."

## Design rules (apply to every Guided Hand lesson)

The test for every screen: could an 8-year-old and an 80-year-old both get it without help?

**Content**

- One idea per screen. If a screen needs two ideas, split it into two screens.
- Coach lines are 25 words or fewer. Use short words and short sentences.
- Use friendly words first, and add the real term in parentheses once: "three of a kind (a pung)."
- Use the same words everywhere: **friends** = tiles that help your hand; **loners** = tiles that don't; **tiles away** = how many more tiles you need.
- Every "why" is one sentence and starts with the reason, not with "Correct!"

**Feedback tone**

- Never say "Wrong." Say "Not quite," then the reason, then "Try again."
- After 2 misses on the same question, show the answer with the right tiles glowing, and explain it. Then move on. Nobody gets stuck.
- Right answers get a short cheer that changes ("Nice!", "You got it!", "Exactly!"), then the why.
- No scores, timers, or lives in guided lessons.

**Accessibility**

- Tiles are at least 56 px wide on a phone, and buttons are at least 48 px tall.
- Body text is at least 18 px, with high contrast.
- Use the app's existing Large display, easy-read tiles (big corner index, R/G/W on dragons), magnifier, and screen-reader tile names. Don't add new settings that do the same job.
- Right and wrong never depend on color alone. Always add an icon (check or circle-arrow) and words.
- Voice narration (text-to-speech of the coach line) has an on/off switch and a replay button on every screen.
- Every tap target also works with a keyboard and screen reader. Tile labels are read out as "2 Dot," "Joker," and so on.
- Reduced-motion setting: glows become steady outlines, and slides become fades.

**Navigation**

- Big **Next** button. Back is always allowed.
- A progress bar shows the screen number ("Step 4 of 12").
- "Take a break" saves progress, and the lesson reopens on the same screen.

**Lesson length (hard rule for every lesson, core and advanced)**

- Every lesson takes **under 5 minutes**, aiming for 3–4. A rough budget: about 15–20 seconds per screen, so **no more than 15 screens**.
- If a topic doesn't fit, split it into two lessons. Never cram.
- Practice deals are a separate optional mini-lesson (under 2 minutes), not part of the 5 minutes.
- Progress saves after **every screen**, automatically. Closing the app mid-lesson reopens on the same screen with a one-line reminder ("Last time: you found your joker. Let's keep going!").
- If someone returns after 7+ days, offer a 20-second "Quick refresher" (the lesson's rule cards) before continuing.
- Every lesson ends on a clear stopping point (a recap and a rule card), so stopping after any lesson feels finished.
- Track real completion times in analytics. Any lesson whose median goes over 5 minutes gets split.

## Tile notation and the Practice Card

**Swap in the app's own practice card.** Dragon Index already has a practice card, used by lessons 1–10 and the coaching table. The six hands below were invented for this spec before that was known. Before building, replace them with the app's practice card, then recompute every answer key in this doc with the tiles-away logic and its tests. The lesson screens stay the same: only the hand names, patterns, and numbers change. Real NMJL card hands follow the license rules (see Feature roadmap, Card license).

**Tile codes**

| Code       | Tile                | Notes                              |
| ---------- | ------------------- | ---------------------------------- |
| 1B–9B      | Bams 1–9            | Suit                               |
| 1C–9C      | Craks 1–9           | Suit                               |
| 1D–9D      | Dots 1–9            | Suit                               |
| N, E, S, W | Winds               |                                    |
| R          | Red Dragon          | Goes with Craks                    |
| G          | Green Dragon        | Goes with Bams                     |
| Wh         | White Dragon (Soap) | Goes with Dots; can also be a zero |
| F          | Flower              | Any flower counts as F             |
| J          | Joker               | Wild, with limits (below)          |

**Group words**

| Size | Real term | Friendly word   | Joker allowed? |
| ---- | --------- | --------------- | -------------- |
| 1    | single    | one tile        | No             |
| 2    | pair      | two of a kind   | No             |
| 3    | pung      | three of a kind | Yes            |
| 4    | kong      | four of a kind  | Yes            |
| 5    | quint     | five of a kind  | Yes            |

The kid-friendly joker rule, used in every lesson: **"Jokers can only join groups of three or more."**

**The Practice Card (6 hands)**

Every hand is 14 tiles. The `pattern` field below is what the code parses.

| ID           | Section | Name         | Pattern               | Rules                                                                                               |
| ------------ | ------- | ------------ | --------------------- | --------------------------------------------------------------------------------------------------- |
| even-steps   | Evens   | Even Steps   | FF 222 44 666 8888    | All number tiles in one suit                                                                        |
| odd-ladder   | Odds    | Odd Ladder   | 111 33 555 77 9999    | One suit                                                                                            |
| run-along    | Runs    | Run Along    | FF 11 222 333 4444    | Any 4 numbers in a row, one suit (1-2-3-4 up to 6-7-8-9)                                            |
| wind-rose    | Winds   | Wind Rose    | FF NNN EEE WWW SSS    |                                                                                                     |
| dragon-party | Dragons | Dragon Party | 11 RRRR GGGG WhWhWhWh | The pair can be any number in any suit                                                              |
| pairs-party  | Pairs   | Pairs Party  | 11 22 33 44 55 66 77  | One suit; **concealed** (you can't call discards); no jokers possible because every group is a pair |

Show the card as a scrollable panel that slides up from the bottom. Group each hand's tiles with small gaps, the way a real card does. Sections have colored headers, plus the section name in words.

## The deal

The player is not the dealer, so they get 13 tiles. This exact deal is reused in Guided Hands 2–4, and is built with the engine's planned deals (as lessons 4–10 are). The answer key below is for the spec's placeholder Practice Card; recompute it against the app's practice card, and adjust the deal if needed so it still teaches the same idea (a clear main plan, a backup that shares tiles, a tempting trap, and exactly three loners). Tiles are referred to by **index** (0–12) because some tiles repeat.

**Deal as dealt (unsorted, the order shown on screen 1):** `8D, N, 2D, J, 4D, 7C, 2D, R, 6D, F, 4D, 3D, 8D`

**Sorted (the order after screen 2, and the indexes used everywhere below):**

| Index | 0   | 1   | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   | 10  | 11  | 12  |
| ----- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Tile  | 2D  | 2D  | 3D  | 4D  | 4D  | 6D  | 8D  | 8D  | 7C  | N   | R   | F   | J   |

The sort order is: suits (Dots, then Bams, then Craks, low to high), then winds, dragons, flowers, jokers.

**Answer key**

| Card hand                  | Tiles that fit (indexes)    | Tiles away               | Role in lesson    |
| -------------------------- | --------------------------- | ------------------------ | ----------------- |
| Even Steps (Dots)          | 0, 1, 3, 4, 5, 6, 7, 11, 12 | **5**                    | Main plan         |
| Run Along (Dots, 2-3-4-5)  | 0, 1, 2, 3, 4, 11, 12       | **7**                    | Backup plan       |
| Pairs Party (Dots)         | 0, 1, 2, 3, 4, 5            | **8** (joker can't help) | The tempting trap |
| Dragon Party               | 0, 1, 10, 12                | 10                       | Not shown         |
| Wind Rose                  | 9, 11, 12                   | 11                       | Not shown         |
| Odd Ladder (Dots or Craks) | 2 + 12, or 8 + 12           | 12                       | Not shown         |

**Loners** (fit neither the main plan nor the backup): index 8 (7C), 9 (N), 10 (R). There are exactly three, which sets up the first Charleston pass in Guided Hand 2.

**Why Even Steps wins:** it uses 9 of 13 tiles, and the joker has three places it can go (222, 666, 8888). **Why Run Along is the backup:** it shares 2D, 2D, 4D, 4D, F and J with the main plan, so the player doesn't have to give up anything yet to keep it open.

## Step-by-step script

There are 13 screens. Each one lists its **kind** (the component from the schema section), the coach line (also read aloud), what the player does, and the exact feedback. Tile references use the sorted indexes from the deal.

### Screen 1 — Meet your tiles

- **Kind:** `narrate`
- **Rack:** unsorted deal
- **Coach:** "These are your 13 tiles. Your job today: pick ONE hand from the card to build. Think of the card like a menu."
- **Player:** taps Next.

### Screen 2 — Tidy up

- **Kind:** `sort`
- **Coach:** "Messy tiles hide patterns. Tap **Sort** to line them up."
- **Player:** taps the Sort button. Tiles slide into sorted order (600 ms).
- **After sorting:** "Now tiles of the same kind sit together, so patterns are easier to see."
- **Optional "Do it myself" mode:** the player drags tiles into 4 bins: Dots, Other suits, Winds & Dragons, Specials. Then the rack sorts.

### Screen 3 — Find your joker

- **Kind:** `tapTiles` (single answer)
- **Coach:** "Every hand has special tiles. Tap your **joker**."
- **Correct:** index 12
- **Correct feedback:** "That's your joker! It's a wild tile, but it can only join groups of three or more."
- **Wrong tap:** "That's the {tileName}. Look for the tile that says JOKER."
- **Hint:** the joker gently pulses.

### Screen 4 — Spot the pattern

- **Kind:** `choice`
- **Rack:** the 8 Dot tiles (indexes 0–7) are highlighted
- **Coach:** "Look at your Dot tiles: 2, 2, 3, 4, 4, 6, 8, 8. What do you notice?"
- **Options:**
  - **Mostly even numbers** (correct): "Exactly! 7 of your 8 Dots are even: 2, 2, 4, 4, 6, 8, 8."
  - **Mostly odd numbers:** "Not quite. Odd numbers are 1, 3, 5, 7, 9, and you only have one: the 3. Try again."
  - **All in a row:** "Close! 2, 3, 4 are in a row, but 6 and 8 skip ahead. Hold on to that idea, we'll use it soon. Try again."
- **Hint:** "Even numbers are 2, 4, 6, 8. Count how many you have."

### Screen 5 — Find the right section

- **Kind:** `tapCardSection`
- **Card:** slides up
- **Coach:** "The card is split into sections. Which section goes with lots of even numbers?"
- **Correct:** Evens — "Yes! When most of your tiles are even, start in the Evens section."
- **Wrong feedback:**
  - Odds: "Odds uses 1, 3, 5, 7, 9. Most of your tiles are even."
  - Runs: "Good thinking, we'll check Runs soon. Look for evens first."
  - Winds: "You only have one wind, the North. Not enough to build on."
  - Dragons: "You only have one dragon, the Red. Not enough to build on."
  - Pairs: "Pairs needs lots of pairs. Look for evens first."
- **Hint:** the Evens section header pulses.

### Screen 6 — Which tiles fit Even Steps?

- **Kind:** `tapTiles` (multi-answer, with a Done button)
- **Card strip:** Even Steps pattern pinned above the rack: FF 222 44 666 8888 (in Dots)
- **Coach:** "Tap every tile that fits **Even Steps**. Look for 2s, 4s, 6s, 8s, and don't forget your specials!"
- **Correct set:** 0, 1, 3, 4, 5, 6, 7, 11, 12 (each correct tap gets a check and stays lifted)
- **Per-tile feedback for correct taps:**
  - Flower (11): "Yes! Even Steps starts with two flowers."
  - Joker (12): "Yes! Your joker can fill in for a missing tile."
  - Others: "Yes! That {number} fits."
- **Per-tile feedback for wrong taps:**
  - 3D (2): "3 is odd, and Even Steps only uses even numbers."
  - 7C (8): "7 is odd, and it's a Crak. Even Steps needs one suit."
  - N (9): "Even Steps has no winds."
  - R (10): "Even Steps has no dragons."
- **Done too early:** "There are still {n} friends hiding. Look again!"
- **On completion, show the tiles-away meter (14 slots, 9 filled):** "9 of your tiles fit. A full hand is 14. So you're **5 tiles away**."

### Screen 7 — Where can the joker go?

- **Kind:** `tapPatternGroups` (multi-answer)
- **Shows:** Even Steps split into tappable groups: FF · 222 · 44 · 666 · 8888
- **Coach:** "Your joker can't go just anywhere. Tap every group where it's allowed."
- **Correct set:** 222, 666, 8888
- **Correct tap:** "Yes, that's a group of {size}, so a joker can join."
- **Wrong tap (FF or 44):** "That's a pair. Jokers can only join groups of three or more."
- **On completion:** "Your joker has **three** places it could go. That's a big reason Even Steps is a strong choice."

### Screen 8 — Check a second hand

- **Kind:** `tapTiles` (multi-answer)
- **Card strip:** Run Along as 2-3-4-5 in Dots: FF 22 333 444 5555
- **Coach:** "Good players always check a second hand. Your 2, 3, 4 are in a row, so try **Run Along** with 2-3-4-5. Tap every tile that fits."
- **Correct set:** 0, 1, 2, 3, 4, 11, 12
- **Wrong taps:** 6D (5): "6 isn't part of 2-3-4-5." · 8D (6, 7): "8 isn't part of 2-3-4-5." · 7C, N, R: same lines as screen 6
- **On completion, meter (7 filled):** "7 tiles fit, so you're **7 away**. Not as close as Even Steps, but worth remembering."

### Screen 9 — The tempting trap

- **Kind:** `choice`, then a `narrate` line
- **Card strip:** Pairs Party: 11 22 33 44 55 66 77 (Dots)
- **Coach:** "This one looks tempting. You already have two pairs! But will your joker help with **Pairs Party**?"
- **Options:**
  - **No** (correct): "Right! Every group here is a pair, so your joker is stuck."
  - **Yes:** "Not quite. Pairs Party is all pairs, and jokers only join groups of three or more. Try again."
- **Follow-up line + meter (6 filled):** "Also, Pairs Party is _concealed_. You can't grab tiles other players throw. You're 8 away, and your joker can't help."

### Screen 10 — Pick your main plan

- **Kind:** `meterCompare` + `choice`
- **Shows:** three meters side by side — Even Steps 5 away, Run Along 7 away, Pairs Party 8 away
- **Coach:** "Which hand should be your main plan?"
- **Options:**
  - **Even Steps** (correct): "Yes! It's the closest, and your joker has three places to go."
  - **Run Along:** "Run Along makes a great backup, but Even Steps is 2 tiles closer. Try again."
  - **Pairs Party:** "It's the farthest away, and your joker can't help. Try again."
- **Rule card (appears after the correct answer):** "**Pick the hand you're closest to.** If two are close, pick the one where your jokers help."

### Screen 11 — Pick a backup

- **Kind:** `choice`
- **Coach:** "Tiles don't always come the way you want. Smart players keep a backup. Which is the best backup?"
- **Options:**
  - **Run Along** (correct): "Yes! It uses the same 2s, 4s, flower, and joker as Even Steps. You don't give anything up to keep it." (Shared tiles 0, 1, 3, 4, 11, 12 glow.)
  - **Pairs Party:** "It needs different tiles, and your joker can't help. Try again."
  - **Wind Rose:** "You only have one wind. That's 11 tiles away. Try again."
- **Rule card:** "**The best backup shares tiles with your main plan.**"

### Screen 12 — Find your loners

- **Kind:** `tapTiles` (multi-answer)
- **Coach:** "Now find your **loners**: tiles that don't help Even Steps _or_ Run Along."
- **Correct set:** 8 (7C), 9 (N), 10 (R)
- **Correct tap:** "Yes, the {tileName} doesn't help either plan."
- **Wrong taps:**
  - 3D (2): "That 3 helps Run Along, your backup. Keep it for now."
  - 6D, 8D (5, 6, 7): "That helps Even Steps, your main plan."
  - 2D, 4D, F, J (0, 1, 3, 4, 11, 12): "That helps both plans! Definitely keep it."
- **On completion:** "These three are your loners. In the next lesson, you'll trade them away in the Charleston!"

### Screen 13 — Recap

- **Kind:** `recap`
- **Coach:** "You picked a hand like a pro! Here's what you did:"
- **Bullets (each with a tiny tile picture):**
  1. Sort your tiles.
  2. Find the section where most of your tiles fit.
  3. Pick a main plan, a backup, and spot your loners.
- **Reward:** "Hand Picker" badge.
- **Buttons:** **Try one yourself** (practice deal) · **Next lesson: The Charleston**

## Try it yourself: practice deal

The player repeats the skill on a new deal with less help: 3 screens, and hints only when asked. Same suit pattern, different suit and a different backup, so they can't just copy the lesson.

**Deal (sorted indexes):**

| Index | 0   | 1   | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   | 10  | 11  | 12  |
| ----- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Tile  | 2B  | 2B  | 4B  | 6B  | 6B  | 7B  | 8B  | 8B  | 9B  | 3C  | W   | F   | J   |

Show it unsorted first, in this order: `8B, W, 2B, 6B, J, 9B, 4B, 3C, 6B, F, 2B, 7B, 8B`. The Sort button is available but not required.

**Answer key**

| Card hand                           | Fits (indexes)              | Tiles away | Answer                           |
| ----------------------------------- | --------------------------- | ---------- | -------------------------------- |
| Even Steps (Bams)                   | 0, 1, 2, 3, 4, 6, 7, 11, 12 | **5**      | Main plan                        |
| Run Along (Bams, 6-7-8-9)           | 3, 4, 5, 6, 7, 8, 11, 12    | **6**      | Backup                           |
| Run Along (Bams, 5-6-7-8)           | 3, 4, 5, 6, 7, 11, 12       | 7          | Accept, but nudge toward 6-7-8-9 |
| Pairs Party (Bams)                  | 0, 1, 2, 3, 4, 5            | 8          | Trap                             |
| Odd Ladder, Wind Rose, Dragon Party | —                           | 11         | No                               |

**Loners:** 9 (3C), 10 (W).

**Screens**

1. **Pick your main plan** (`tapCardHand`). Coach: "Your turn! Look at your tiles and tap the hand you'd build." Correct: Even Steps — "Great pick! 9 tiles fit, so you're 5 away." Run Along — "Close! It's 6 away. Even Steps is just one tile closer. Try again." Pairs Party — "Remember, your joker can't help there. Try again." Anything else — "You only have {n} tiles for that one. Try again."
2. **Pick a backup** (`tapCardHand`). Correct: Run Along — "Yes! The best version is 6-7-8-9, which shares your 6s, 8s, flower, and joker." Wrong answers use the same lines as screen 11 of the lesson.
3. **Find your loners** (`tapTiles`, correct set 9, 10). On completion: "Only two loners this time. That's a really good deal!"

**Hint button (works on every practice screen), in order:**

1. Sorts the rack if it isn't sorted.
2. "Count your even numbers."
3. Shows the tiles-away meters for the three closest hands.

No badge for practice, just a cheer and a "Next lesson" button. Track hint use for analytics (see schema).

## Components and data schema

Build lessons as **data, not code**: Dragon Index already has a lesson player, a coach card (Show me, Read it again, glowing tiles), planned deals and a lesson table (decision 0111). Extend those rather than building the components below from scratch: the table and types here describe what Guided Hands and the newer lesson kinds need, so map each one onto the existing code and add only what's missing (likely the tiles-away meter, tapping groups in a card hand, and side-by-side choices).

**Reusable components**

| Component        | What it does                                                                                        |
| ---------------- | --------------------------------------------------------------------------------------------------- |
| `TileRack`       | Shows up to 14 tiles; supports highlight, lift, pulse, check/retry badges, and optional name labels |
| `CoachBubble`    | Coach avatar + line; a speaker button replays text-to-speech                                        |
| `CardPanel`      | Slide-up Practice Card; sections and hands are tappable when the step asks                          |
| `PatternStrip`   | One card hand pinned above the rack, optionally split into tappable groups                          |
| `TilesAwayMeter` | 14 slots, N filled, with the label "N away"; animates filling                                       |
| `ChoiceButtons`  | 2–4 big answer buttons                                                                              |
| `FeedbackToast`  | Icon + cheer or "Not quite" + the why; stays until dismissed or the next tap                        |
| `RuleCard`       | A highlighted takeaway that's also collected on a "My Rules" page                                   |
| `LessonPlayer`   | Runs the steps, tracks tries, handles hints, the 2-miss reveal, progress, and resume                |

**Lesson JSON types**

```typescript
type TileCode = string; // "2D", "7C", "N", "R", "Wh", "F", "J" ...

interface Lesson {
  id: string; // "guided-hand-1"
  title: string; // "Picking Your Hand"
  deal: { unsorted: TileCode[]; sorted: TileCode[] }; // indexes refer to sorted
  steps: Step[];
  practice?: { deal: Lesson["deal"]; steps: Step[] };
  reward?: { badge: string };
}

type Step =
  | { kind: "narrate"; id: string; coach: string; highlight?: number[]; meter?: Meter }
  | { kind: "sort"; id: string; coach: string; after: string; allowManual?: boolean }
  | {
      kind: "tapTiles";
      id: string;
      coach: string;
      pattern?: PatternRef;
      correct: number[]; // one item = single answer
      feedbackCorrect: Record<number, string> | string;
      feedbackWrong: Record<number, string> | string; // string may use {tileName}
      doneTooEarly?: string;
      onComplete?: string;
      meter?: Meter;
      hint: Hint;
    }
  | {
      kind: "tapPatternGroups";
      id: string;
      coach: string;
      pattern: PatternRef;
      correctGroups: number[];
      feedbackCorrect: string;
      feedbackWrong: string;
      onComplete: string;
    }
  | {
      kind: "tapCardSection" | "tapCardHand";
      id: string;
      coach: string;
      correct: string;
      feedback: Record<string, string>;
      hint: Hint;
    }
  | {
      kind: "choice";
      id: string;
      coach: string;
      highlight?: number[];
      options: { label: string; correct: boolean; feedback: string; glow?: number[] }[];
      hint?: Hint;
      followUp?: { coach: string; meter?: Meter };
      rule?: string;
    }
  | { kind: "meterCompare"; id: string; meters: Meter[]; thenChoice: Step }
  | { kind: "recap"; id: string; coach: string; bullets: string[]; buttons: string[] };

interface PatternRef {
  handId: string;
  suit?: "B" | "C" | "D";
  start?: number;
} // start = first number of a run
interface Meter {
  label: string;
  filled: number;
} // shows "14 - filled away"
type Hint = { text?: string; pulse?: number[] | string };
```

**Example: screen 7 as JSON**

```json
{
  "kind": "tapPatternGroups",
  "id": "gh1-07-joker-spots",
  "coach": "Your joker can't go just anywhere. Tap every group where it's allowed.",
  "pattern": { "handId": "even-steps", "suit": "D" },
  "correctGroups": [1, 3, 4],
  "feedbackCorrect": "Yes, that's a group of {size}, so a joker can join.",
  "feedbackWrong": "That's a pair. Jokers can only join groups of three or more.",
  "onComplete": "Your joker has three places it could go. That's a big reason Even Steps is a strong choice."
}
```

**Progress and analytics (stored per player)**

- `lessonId`, `currentStepId`, `completedAt`
- per step: `tries`, `hintsUsed`, `revealed` (true if the 2-miss reveal fired)
- This shows which screens confuse people, so the wording can be improved over time.

## Voice and audio (ElevenLabs)

Today the lessons read aloud with the browser's built-in voice. All lesson voice lines will be generated with ElevenLabs once the content is final (roadmap: "Replace the app's spoken audio with ElevenLabs voices" and "A friendlier lesson voice"). Generate them **ahead of time** as audio files bundled with the content, not live in the app. That way narration works offline, sounds the same every time, keeps the API key out of the app, and is paid for once. Only Ask the Coach would ever need live speech.

**What the lesson data must support**

- **Every spoken line has a stable ID.** Coach lines and feedback lines become objects instead of plain strings: `{ "id": "gh1-06-wrong-3D", "text": "...", "spoken": "..." }`. Audio lives at `audio/{lessonId}/{lineId}.mp3`.
- **`spoken` is optional.** It overrides `text` when the ear needs different words. Tile codes never appear in spoken text: "3D" on screen is spoken as "three dot" and "Wh" as "white dragon."
- **No live fill-in blanks.** Pre-made audio can't fill in `{tileName}`, `{n}` or `{size}`. A build script expands every template into its finite set of variants (for example, one clip per tile name), or the line is rewritten to need no blank. The Guided Hand 1 script has about 6 templated lines.
- **Text hashes.** The build stores a hash of each line's spoken text, and only changed lines get regenerated. Editing one sentence never means re-recording a lesson.
- **Captions always match.** The on-screen coach text is exactly what's spoken (or the `spoken` version shown on request), which matters for hard-of-hearing players.

**Voice settings**

- **One coach voice** across the whole app, picked once the coach character is decided. Test the top 2–3 candidates with a few kids and a few seniors before committing.
- **Speed:** ElevenLabs' speed setting [ranges from 0.7 to 1.2](https://help.elevenlabs.io/hc/en-us/articles/13416271012497-Can-I-change-the-pace-of-the-voice). Start around 0.9 for clarity. Separately, the app's player offers 0.8×, 1× and 1.2× playback, so players choose their own pace.
- **Pronunciation dictionary:** ElevenLabs supports [pronunciation dictionaries through the API](https://elevenlabs.io/docs/eleven-api/guides/how-to/text-to-speech/pronunciation-dictionaries.md), using aliases (replacement spellings) or phonetic rules. Lock in how to say: Mah Jongg, Mahj, Crak, Bam, pung, kong, quint, Charleston, soap, Siamese, and NMJL. Have the instructor reviewer confirm the pronunciations players will hear at real tables.
- **Plan check:** confirm the ElevenLabs plan allows commercial use in an app before generating final audio.

**Workflow**

1. Content freeze for a module, after the instructor review.
2. A script exports every line to a CSV: lessonId, lineId, text, spoken, status.
3. A batch script calls the API with the chosen voice, speed and pronunciation dictionary, and saves the files.
4. A person listens to every clip and flags any to redo (mispronunciations, odd emphasis).
5. The clips ship with that module.

**Size**

There are roughly 60–80 clips per lesson, and about 4,000 across \~55 lessons. At speech quality (mono, about 48 kbps), that's around 100 MB in total. Bundle Module 1 with the app and download each later module the first time it's opened, then keep it for offline use.

## Tiles-away logic and test cases

Tiles away = 14 minus the most tiles of the player's hand that can be placed into the card hand. Compute it in code from the pattern, so meters stay correct for any deal and future lessons don't need hand-counted numbers. It's a teaching simplification: it ignores tiles already thrown away and the fact that concealed hands can't call.

**Algorithm**

1. **Expand the pattern** into every concrete version: each suit for "one suit" hands, each run start (1–6) for Run Along, and each number and suit for Dragon Party's "any" pair.
2. **For each version:** `natural = Σ min(count(tile), groupSize)` over its groups. In the Practice Card, no tile appears in two groups of the same hand, so this is exact.
3. **Joker slots** = `Σ (groupSize − min(count, groupSize))` over groups with size ≥ 3 only.
4. `placed = natural + min(jokers, jokerSlots)`; `away = 14 − placed`.
5. Return the version with the smallest `away`. If it's a tie, return the version named in the step's `PatternRef`, or else the first one found.
6. Also return which hand indexes were placed. `tapTiles` steps can use that as the correct set, and tests can check it against the answer keys.

If a future card hand reuses a tile across groups (for example, 222 and 2222 in two suits of the same number), switch step 2 to a small exhaustive assignment. Hands are only 14 tiles, so that's still instant.

**Test cases (write these as unit tests)**

| Hand          | Card hand                             | Expected away | Notes                                                |
| ------------- | ------------------------------------- | ------------- | ---------------------------------------------------- |
| Lesson deal   | Even Steps                            | 5             | Best suit: Dots                                      |
| Lesson deal   | Run Along                             | 7             | Starts 1 and 2 both give 7; the lesson shows start 2 |
| Lesson deal   | Run Along, start 3                    | 8             |                                                      |
| Lesson deal   | Pairs Party                           | 8             | Joker unused                                         |
| Lesson deal   | Dragon Party                          | 10            | 2D pair + R + J                                      |
| Lesson deal   | Wind Rose                             | 11            | F + N + J                                            |
| Lesson deal   | Odd Ladder                            | 12            |                                                      |
| Practice deal | Even Steps                            | 5             | Best suit: Bams                                      |
| Practice deal | Run Along                             | 6             | Start 6                                              |
| Practice deal | Run Along, start 5                    | 7             |                                                      |
| Practice deal | Pairs Party                           | 8             |                                                      |
| Practice deal | Odd Ladder / Wind Rose / Dragon Party | 11 each       |                                                      |
| `F, J` only   | Even Steps                            | 12            | Joker goes in 222, 666 or 8888                       |
| `J` × 4       | Pairs Party                           | 14            | Jokers can never fill pairs                          |
| `J` × 4       | Even Steps                            | 10            | 4 joker slots available out of 10                    |

## What's next: Guided Hands 2–4

Each of these continues the same deal and will get its own spec in this format.

- **Hand 2: The Charleston.** The first pass to the right is the three loners (7C, N, R). The coach explains what never to pass (jokers) and how to read what neighbors pass back. Incoming tiles are scripted so Even Steps gets closer and the backup stays alive.
- **Hand 3: Playing to Mahjong.** Scripted draws and discards. Key moments: placing the joker, deciding whether to call a discarded 6D and expose 666, one tough "switch to the backup?" decision, then declaring Mahjong.
- **Hand 4: Defense.** A neighbor's exposures show they need a tile the player is holding. The coach keeps it and explains that sometimes not feeding the table beats chasing your own hand.

Open question for you: should the coach be a named character (for example, a friendly grandparent figure), or a neutral voice? A character helps kids, and a warm one tends to work for seniors too.

## Full lesson map

The full curriculum has about 55 lessons, all under 5 minutes. It follows the order most courses use: tiles, card, setup, Charleston, play, game end. Then it goes on to strategy, variations, and the yearly new card. The four Guided Hands work as **capstones**: each one ends a module and uses the skills the player just learned. Existing lessons in the app should be mapped onto this list rather than rebuilt.

**Already built.** The ten live lessons map roughly like this (check each against what it actually covers): 1 the tiles → 1.1–1.4 · 2 reading the card → 2.1, 2.2, 2.5 · 3 Jokers → 1.3, 5.5 · 4 the Charleston → 4.1, 4.3 · 5 your turn → 5.1 · 6 calling a discard → 5.2, 5.4 · 7 declaring mahjong → 5.6 · 8 Joker swaps → 5.5 · 9 dead hands and scoring → 6.1, 6.3 · 10 a first coached game → Your First Full Game. **Probably new:** 1.5 the tile drill, 2.3 colors on the card, 2.4 exposed vs. concealed, Module 3 (setting up), 4.2 blind passing, 4.4 the courtesy pass, 5.3 calling priority, 6.2 wall games, 6.4 common mistakes, Module 7 (table life), the Guided Hands, the Advanced Track, Variations and New Card Day.

**Core track (learning to play)**

| Module              | Lessons                                                                                                                                                                                | Capstone                                                                       |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| 1. Meet the Tiles   | 1.1 The three suits · 1.2 Winds and dragons (which dragon goes with which suit) · 1.3 Flowers and jokers · 1.4 Groups: single, pair, pung, kong, quint · 1.5 "What's That Tile?" drill | —                                                                              |
| 2. Reading the Card | 2.1 The card is a menu · 2.2 Sections and families · 2.3 Colors on the card (same color = same suit) · 2.4 Exposed vs. concealed hands · 2.5 Reading a hand drill                      | **Guided Hand 1: Picking Your Hand**                                           |
| 3. Setting Up       | 3.1 Seats, East, and the dice · 3.2 Building the wall (animated) · 3.3 Dealing and racking                                                                                             | —                                                                              |
| 4. The Charleston   | 4.1 The first Charleston: right, across, left · 4.2 Blind passing · 4.3 The optional second Charleston · 4.4 The courtesy pass                                                         | **Guided Hand 2: The Charleston**                                              |
| 5. Playing a Turn   | 5.1 Pick and discard · 5.2 Calling a discard · 5.3 Who gets the tile (calling priority) · 5.4 Making an exposure · 5.5 Joker rules and joker exchanges · 5.6 Declaring Mahjong         | **Guided Hand 3: Playing to Mahjong**                                          |
| 6. How Games End    | 6.1 Dead hands · 6.2 Wall games (nobody wins) · 6.3 Scoring and settling up · 6.4 Oops! Common mistakes and how tables fix them                                                        | **Guided Hand 4: Defense**                                                     |
| 7. Table Life       | 7.1 Etiquette and table talk · 7.2 House rules · 7.3 First Game Night checklist                                                                                                        | **Your First Full Game:** a bot game with the coach on; saves after every turn |

**Advanced track (separate; unlocks after Module 5)**

- Groups A–F as described in the Advanced Track section (14 lessons), each with an optional Expert Corner.
- **Group G — Strategic mistakes (2 lessons):** G1 "Five beginner traps" (chasing too many hands, exposing too early, passing your friends, ignoring the wall, never switching). G2 "Five table traps" (missing a joker exchange, feeding a hot tile, calling the wrong tile, misreading the card, giving away your hand with your face).

**Variations (unlocks after Module 7)**

- V1 Three-player mahjong · V2 Two-player (Siamese) mahjong · V3 Popular house variations (quick tour)

**New Card Day (unlocks every April)**

- N1 How to learn a new card in 5 minutes (find what changed, spot new families) · N2 First-week drills using the player's own card (they enter or photograph hands for personal use; the app doesn't ship NMJL hands)

**Quality check:** before launch, have a certified American mahjong instructor review every rules lesson. At least one competing app credits a volunteer reviewer from a big mahjong community, and it builds trust.

## Advanced Track

The Advanced Track is 14 bite-size lessons, each 8–12 screens and under 5 minutes. It unlocks after Module 5 of the core track, and is separate from learning how to play. It overlaps with the roadmap's "Lessons for each Dragon Index metric, at three levels": decide whether these become one set, linked from the dashboard's growth lever, so each lesson helps a player raise a specific category. Groups can be taken in any order. Inside a group, lessons go in order. Every lesson uses the Practice Card, the same components, and the same design rules as the core lessons. Each one ends with its rule card, which goes into the player's "My Rules" page.

**Group A — The Charleston system**

| #   | Lesson                   | Goal                                     | Rule card (plain words)                                                                                     | Main drill                                                     |
| --- | ------------------------ | ---------------------------------------- | ----------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| A1  | Pairs & Friends          | Choose a direction from your pairs       | "Count your jokers, then find your pairs. Pairs that fit the same hand are friends. Keep friends together." | Tap your pairs, then tap the card hand that uses them both     |
| A2  | Highs, Lows, Odds, Evens | Find a direction when there are no pairs | "No pairs? Count highs vs. lows, then odds vs. evens. Go with the bigger pile."                             | Drag number tiles into two bins, pick a side, choose 3 to pass |
| A3  | Stop or Keep Passing?    | Decide on the second Charleston          | "Keep passing only if you have 3 tiles you really don't need. Watch what your neighbors pass you."          | Yes/no on 5 quick racks                                        |

**Group B — Joker mastery**

| #   | Lesson                      | Goal                                 | Rule card                                                                                                                                  | Main drill                                                                        |
| --- | --------------------------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------- |
| B1  | Swapping for Jokers         | Spot every joker you can take        | "On your turn, if you have the real tile, swap it for an exposed joker, even if you don't need it. That keeps it away from everyone else." | Tap the exposed jokers you can swap for                                           |
| B2  | Joker Bait                  | Use a spare pair to lure out a joker | "Throw one tile from a spare pair. If someone grabs it using a joker, swap for that joker on your turn."                                   | Pick which tile makes the best bait, and see the risk if someone else swaps first |
| B3  | When Someone Throws a Joker | Read a thrown joker as a warning     | "A thrown joker can mean that player is close to winning. Play safer."                                                                     | Pick a safe or risky discard right after a joker is thrown                        |

**Group C — Detective mode**

| #   | Lesson               | Goal                                | Rule card                                                                                       | Main drill                                |
| --- | -------------------- | ----------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------- |
| C1  | Reading One Exposure | List the hands an exposure could be | "An exposure is a big clue. Find every card hand it could fit."                                 | Tap every Practice Card hand that matches |
| C2  | Hot Tiles            | Name the tiles an opponent needs    | "Two exposures usually tell you the hand. The tiles they still need are hot. Don't throw them." | Tap the hot tiles in your own rack        |
| C3  | Clues From Discards  | Weigh discard clues correctly       | "Discards are hints, not proof. One throw doesn't mean they have none left."                    | Sort clues into "strong" and "weak"       |

**Group D — Dead hands**

| #   | Lesson               | Goal                            | Rule card                                                                            | Main drill                                                                                                                                |
| --- | -------------------- | ------------------------------- | ------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| D1  | Spotting a Dead Hand | Know when an opponent can't win | "If the tiles a hand needs are all gone, that hand can't win. You can call it dead." | Count the visible key tiles, then choose "dead" or "still alive." Bonus: an exposure while chasing Pairs Party (concealed) is always dead |

**Group E — The wall clock**

| #   | Lesson           | Goal                         | Rule card                                                                      | Main drill                                                                   |
| --- | ---------------- | ---------------------------- | ------------------------------------------------------------------------------ | ---------------------------------------------------------------------------- |
| E1  | Turns Left       | Estimate the turns remaining | "Tiles left in the wall ÷ 4 = about how many turns you have."                  | A wall meter shows tiles left; compare turns left with your tiles-away meter |
| E2  | Going on Defense | Know when to stop chasing    | "Near the end, if you're still far away, stop chasing. Throw only safe tiles." | Choose "keep going" or "play safe" at 3 points in a game                     |

**Group F — Exposing and switching**

| #   | Lesson          | Goal                                 | Rule card                                                                        | Main drill                                               |
| --- | --------------- | ------------------------------------ | -------------------------------------------------------------------------------- | -------------------------------------------------------- |
| F1  | When to Expose  | Weigh speed against secrecy          | "Exposing shows everyone your plan. Wait until you're about halfway to Mahjong." | Call or pass on 5 discards at different points in a game |
| F2  | Switch or Stay? | Change plans at the right time, once | "Switch to your backup if your key tiles are gone. Don't keep switching."        | Stay or switch, given what's gone on the table           |

**Build notes for new components**

- `TableView`: shows opponents' exposures and a discard pile. It's needed for B, C, D, E and F.
- `WallMeter`: shows tiles left in the wall plus estimated turns left (the count is approximate, because calls change turn order).
- `BinSort`: drag tiles into two labeled bins (used in A2, C3).

## Expert Corner: where the experts disagree

The Expert Corner is a short closing section on Advanced lessons (2–3 screens, under 1 minute, still inside the 5-minute limit). It shows a choice where good players and teachers disagree, explains both sides, and names what the choice **depends on**. It teaches judgment, not just rules, and shows players there's often more than one good move.

**Screen pattern**

1. **The question:** "Should you pass your flower in the Charleston?"
2. **Two sides:** two cards side by side (stacked on small phones). Each has a one-line view and a one-sentence why.
3. **It depends on…:** the deciding factor in one sentence, then "Which would you do?" The player taps a side. Optionally, show how other players voted. There's no right or wrong here, so no check mark.

**How to present sources**

- In the lesson, say "Some teachers say… Others say…" rather than naming people. It's simpler for kids and avoids putting words in a real person's mouth.
- A small "Where this comes from" link opens the source list for curious players.
- Write every view in your own words, and check that it fairly matches what the source actually says. If you ever want to quote or name an expert in the lesson itself, get their permission first.

**Five real disagreements from the sources**

| Lesson | The question                                      | Side 1                                                                                                                                                                                                                                             | Side 2                                                                                                                                                                                                                                                                                | It depends on                                                                                                |
| ------ | ------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| A1     | Pass flowers and White Dragons in the Charleston? | **Keep them.** They fit many hands, and passing them can help a neighbor. ([I Love Mahj](https://ilovemahj.com/american-mahjong-strategy))                                                                                                         | **Pass them if they don't fit you.** In the Charleston, building your own hand matters more than worrying about neighbors. ([Sloper, col. 633](https://sloperama.com/mahjongg/column2/column633.html))                                                                                | Whether they fit your main plan or backup                                                                    |
| A2     | Pass winds right away?                            | **Pass them.** Winds and dragons fit fewer hands, so they're easy to let go. ([Sloper, col. 527](https://www.sloperama.com/mahjongg/column527a.html))                                                                                              | **Sometimes collect them.** Winds tend to get passed around a lot, so collecting them early can pay off. ([Sloper, col. 764](https://sloperama.com/mahjongg/column2/column764.html))                                                                                                  | How many winds you start with. Fun fact for players: the same expert gives both answers for different deals. |
| B1     | Always swap for an exposed joker?                 | **Yes, almost always.** Even if you don't need it, it keeps the joker away from opponents. ([I Love Mahj](https://ilovemahj.com/american-mahjong-strategy); [Mahjong 4 Friends](https://mahjong4friends.com/guides/advanced-mah-jongg-strategies)) | **Not always.** Late in the game, swapping can hand an opponent a win, for example when what she still needs is a pair. And if you only need a pair yourself, the joker can't help you. ([Jewish Journal](https://jewishjournal.com/?p=92155))                                        | How late it is and what the opponent still needs                                                             |
| F1     | When should you expose?                           | **Count your tiles.** Don't rush; wait until you're about halfway to Mahjong. ([I Love Mahj](https://ilovemahj.com/american-mahjong-strategy))                                                                                                     | **Watch the clock.** Weigh what you gain against what you reveal, and call key tiles more readily as the wall gets short. ([Mahjong 4 Friends](https://mahjong4friends.com/guides/advanced-mah-jongg-strategies))                                                                     | How close you are and how much time is left; both matter                                                     |
| D1     | Should you call an opponent dead?                 | **Yes.** If her hand can't be made, call it. It stops her picks and helps your odds. ([Sloper, col. 722](https://sloperama.com/mahjongg/column2/column722.html); [I Love Mahj](https://ilovemahj.com/american-mahjong-strategy))                   | **Check your table first.** Some groups have a house rule against calling anyone dead. And only tiles everyone can see count as proof. ([Sloper, col. 722](https://sloperama.com/mahjongg/column2/column722.html), [col. 607](https://sloperama.com/mahjongg/column2/column607.html)) | Your group's house rules                                                                                     |

**Schema addition**

```typescript
| { kind: "expertCorner"; id: string; question: string;
    sides: { label: string; view: string; why: string; sourceIds: string[] }[]; // exactly 2
    dependsOn: string;
    showVotes?: boolean }
```

Keep a central `sources.json` (id, title, url, dateChecked) so links can be fixed in one place. Re-check each source once a year, when the new NMJL card comes out.

## Daily puzzle and sources

The daily "What would you do?" puzzle takes 1–2 minutes. It's 3 screens, it reuses the Advanced Track skills, and it is the best way to keep people coming back between lessons.

1. **The situation:** a rack, plus the table if needed, and one question ("What would you pass?", "Which tile is hot?", "Call it or not?").
2. **The choice:** the player taps an answer.
3. **The reveal:** the coach's answer and a one-sentence why, plus a link to the matching lesson. When there are two good answers, show both: "Some players would keep the flower. Here's why both work." Experts really do disagree on some choices, such as whether to pass flowers in the Charleston.

Puzzles are data in the same lesson format (`kind: "choice"` or `"tapTiles"`), tagged by skill so the app can serve more puzzles on whatever the player misses most.

**Sources used for the Advanced Track.** These are for research only. All lesson text, rules and puzzles in the app must be original writing, built on the Practice Card. Sloper's columns are marked "may not be reproduced"; contact him if you want to license his puzzles.

- [Tom Sloper — Four (Five) Step Charleston strategy, column 725](https://sloperama.com/mahjongg/column2/column725.html): jokers, pairs, friends, highs vs. lows, odds vs. evens
- [Tom Sloper — defense terms and "dead on the table," column 607](https://sloperama.com/mahjongg/column2/column607.html)
- [Tom Sloper — hot tiles and calling a hand dead, column 722](https://sloperama.com/mahjongg/column2/column722.html)
- [Tom Sloper — joker bait, column 423](https://sloperama.com/mahjongg/column423a.html)
- [Tom Sloper — strategy FAQ](https://sloperama.com/mjfaq/mjfaq08.html)
- [I Love Mahj — Complete Guide to American Mah Jongg Strategy](https://ilovemahj.com/american-mahjong-strategy): tips by game phase, joker strategy, reading hands
- [Mahjong 4 Friends — 9 Advanced Strategies](https://mahjong4friends.com/guides/advanced-mah-jongg-strategies): wall-count guidance, cost of exposing, breaking your hand for defense
- [St. Louis Jewish Light — Reading opponents' hands & joker strategy](https://stljewishlight.org/arts-entertainment/reading-you-opponents-hands-joker-strategy): last part of a six-part series by game phase
