# 0196 — Lesson voice scripts that teach, a voice switch and speed, and a sound check

- **Status:** Accepted (Abby, Dec 22, 2026).
- **Date:** 2026-12-22
- **Builds on:** decisions 0160 (the lessons build: audio-ready text), 0161 (the coach: a neutral voice, friendly but not overly cheery) and 0169 (the lesson rules).
- **Roadmap:** `elevenlabs-voice` ("Replace the app's spoken audio with ElevenLabs voices"), `friendly-voice`, `voice-choices`, `l02`.

## Context

Abby wants the lessons to be best in class: easy to understand but detailed. She also wants the ElevenLabs recordings to do more than read the page: "the scripts should not just read off the page."

Until now, what the voice said was the words on screen, with card notation turned into words (`speakable`) and, rarely, a different wording for the ear (`spoken`). The code's rule was "the words on screen are the captions, so the meaning never changes". So the recordings could only ever repeat the screen.

Abby read a model script for Lesson 1, `docs/specs/lesson-scripts/lesson-01-the-tiles.md`, and approved it ("looks good"). She then added: "let's add the option to each lesson to increase the speed. Like in audible book reading you have a sliding scale up to 2 times faster than the base."

Then, about showing the script's words: "hide coach says if the audio is on, if the audio is off, share the text. at the beginning of a lesson prompt to test audio and recommend audio."

## Decision

### Three layers in every step

- **On screen:** one short idea, 25 words or fewer, as before (decision 0169).
- **Tell me more:** optional detail underneath, as before.
- **The voice:** a voice script (`voice` on a step, in paragraphs). It's written to be heard, not read. It points at the tiles, gives a memory trick and says why the idea matters at a real table.

### How voice scripts are written

- **Tone:** warm, calm and steady (decision 0161).
- **The most important part comes first,** so a player who moves on early has already heard it.
- **Nothing essential lives only in the voice.** Everything a player needs is on screen or under Tell me more.
- **Written for the ear:** numbers in words, short sentences, no card notation, no arrows, no blanks to fill. The tests check these. A new paragraph is a short pause.
- **Answer lines stay short.** What the coach says after a tap ("That's the 5 Bam: the right number, but Bams are sticks.") is the same on screen and in the voice.

### In the app

- **What the coach says** is the step's voice script where it has one, and the words on screen otherwise.
- **Recording list:** in `docs/specs/lesson-audio-lines.csv` (`pnpm lessons:audio-csv`), a step's script takes the place of its `say` and `more` lines. It's one line, `{stepId}.voice`, recorded exactly as written, with a blank line between paragraphs.
- **The review document** (`docs/specs/lessons-review.md`) shows each script under its step, marked 🔊.

### The coach's voice, on or off

- **A "Coach's voice" switch** sits under the lesson's progress. It's on unless the player turns it off, and it's remembered in this browser for every lesson.
- **Voice on:**
  - The coach says each step as it opens.
  - The coach answers each tap out loud ("Not quite. That's the 5 Crak…").
  - On the table, the coach says a step's "done" line once you've done it.
  - The script's words stay hidden, because the player is hearing them.
  - The button is "Hear it again".
- **Voice off:**
  - Nothing plays by itself.
  - The script's words show on the coach card under "The coach says", so nothing is lost.
  - The button is "Read aloud", for hearing a step once.
- **Browsers that can't speak** show no switch. The coach's words always show there.
- **Stopping:** turning the voice off, moving to another step or leaving the lesson stops the coach mid-sentence.

### The sound check at the start of every lesson

Where the browser can speak, every lesson opens with a short card before step 1: "Before you start: turn your sound on".

- **It recommends listening:** a coach talks you through the lesson and points out what to look for.
- **Test the sound** says "Hello. If you can hear me, you're ready to start." at the chosen speed. After it, a line says what to check if you can't hear it (volume, silent mode).
- **The speed slider** is on the card, so you can set the speed while testing.
- **Two ways in:**
  - **Start with the voice on** (the main button) turns the voice on.
  - **Read instead** turns it off.
- **On iPhone and iPad,** either tap also lets Safari speak for the rest of the lesson. Safari only allows speech after a tap (decision 0164).
- The card shows every time a lesson opens, including when you come back to one partway through, because the right choice can change (headphones, a quiet room).

### The speed slider

- **Voice speed:** a slider like an audiobook's, under the lesson's progress while the voice is on, and on the sound check. It goes from normal speed (1×) to twice as fast (2×), a tenth at a time, and shows the speed as "1.5×".
- **Where it shows:** in every lesson where the browser can speak, both coach-card lessons and lessons on the table.
- **It's remembered** in this browser for every lesson, and starts at 1×.
- The device's voice reads at that speed today. The recorded ElevenLabs clips will play at the same speed when they arrive.
- Abby asked only for faster, so the slider doesn't go below normal speed. A slower setting can be added later if players ask.

### Lesson 1 is the model

Lesson 1 (The tiles) now has a voice script on every step. Its words are updated to match the model script:

- **Labelled rows** for the suits and the Dragons. Testers asked for these on Nov 29.
- **"Tap the 5 Dot"** now has a 5 in every suit, so the player has to read the suit.
- **"Tap the Joker"** became a last look at every kind, "Tap the 1 Bam", with a reason for every tile. It has a new step id, `tiles-15`, because it's a different question. A player whose place was saved on `tiles-13` starts the lesson again from the beginning.
- **A recap list** at the end.

The other lessons get voice scripts the same way, a few at a time, after Abby has reviewed this one in the app.

### The ElevenLabs recording script (Abby, Dec 22)

Abby: "We need to build a script with timing and everything to give to eleven ai for voices."

- **`pnpm lessons:recording-scripts`** writes `docs/specs/elevenlabs/`. There's one file for each lesson that has voice scripts, plus `common.md` for the short lines every lesson shares ("Right.", "Not quite.", the sound check). A test fails if a file is out of date, so the script can never drift from the app.
- **For every clip it gives:**
  - the file name to save it as;
  - when the app plays it;
  - what's on screen at the time;
  - a direction for the step;
  - the estimated length, and when each paragraph starts;
  - the characters it costs;
  - the exact text to paste into ElevenLabs.
- **It only lists what the app says.** Rule cards and recap lists are shown, not said. On a step with only one tile to find, the right tap plays the step's `right` line, not `yes`. Lines the app never plays aren't recorded, so they cost nothing.
- **Directions:** each step can carry a `direction`, a note for whoever records it ("slow down on the three pairs"). It's never shown or said in the app. Lesson 1 has one on every step.
- **The text to paste is changed for the voice, not the meaning:**
  - an ElevenLabs `[short pause]` tag goes between paragraphs;
  - "Crak" is respelled "Crack", so it's said right;
  - words in capitals (JOKER, CRAK) are lowercased, because ElevenLabs stresses capitals;
  - small numbers are written out ("the five Dot").
- **Settings in the script:**
  - Eleven v4, which ElevenLabs recommends over v3 as of December 2026. Check it before a big batch.
  - One voice and the same settings for every clip.
  - Speed 1.0, because players speed the coach up in the app.
  - Two or three takes of each clip, keeping the best.
- **Timings are estimates,** at a calm 150 words a minute plus half a second for each pause. They're for planning, not a setting in the app; the recordings give the real lengths.
- **The sound check's line** moved into the shared lines (`sound.test`), so it's recorded with the others.

### What real sets look like (Abby, Dec 22)

Abby, reviewing Lesson 1: "we need to provide several examples of how tiles can look, tiles that are more traditional and some that are more artistic, so the player has an understanding of what they could see." She sent four photos of real sets: a classic American set and three themed designer sets (ocean, winter, Halloween). Then: "lets use them as inspirations and draw our own that are similar but never expose the originals."

- **The photos are references only.** They're sellers' product photos, so the pictures and the tile designs belong to others. They're kept privately on Abby's laptop, never in the repository, the app or a published page.
- **We draw our own styles in code,** for the lessons only. The table keeps the storybook tiles. No AI is used for tile faces.
  - **Chinese-style:** the app's first tile faces (Oct 9 to Nov 28), brought back as they were, with 中 and 發 Dragons, a plain Soap frame and a gold-star JOKER (`TraditionalTileFace.tsx`).
  - **Classic American,** drawn to follow the photo's design closely (Abby: "make them almost a mirror image of the inspo pic, that is a very widely used design for tiles"). That design is made by many manufacturers, so our own close drawing of it is fine; the photo itself is still never used (`AmericanTileFace.tsx`):
    - a small number or Wind letter in the top-right corner;
    - coin Dots in dark blue, green and red, with a flowered 1 Dot;
    - bead-like Bams, a few in red, with the 8 Bam as a W over an M, and a red line-drawn bird as the 1 Bam;
    - Craks as a black numeral (伍 for five) over a red 萬, and Winds as large black characters;
    - upright, climbing line-drawn Red and Green Dragons;
    - Soap as a dark blue double frame with ladder edges and a small centre box;
    - Flowers with a number and SPR, SUM, AUT or WIN over a line-drawn pot of flowers;
    - a red JOKER over a grey round dragon medallion.
  - **Designer (garden),** our own theme, since copying a brand's themed artwork isn't ours to do. It follows the clues the themed sets keep:
    - Dots are blueberries to count, and Bams are green garden canes, with a bee as the 1 Bam.
    - Craks keep the Chinese numeral, over a red flowerpot.
    - The Winds are big letters.
    - The Dragons are a red and a green watering can labelled CRAK and BAM, and Soap is a blue window frame.
    - The Flowers are tulips, and the Joker is a smiling sun that says JOKER (`GardenTileFace.tsx`).
- **In Lesson 1:**
  - A new step 2, "Tiles look different from set to set", shows the same nine tiles in all four styles. Its rule card reads: "In any set: read the corner number or letter, and count the things. Each suit keeps its own picture. Jokers say JOKER." (Colour isn't on the card, because one designer set had purple Craks.)
  - The Dragons step shows each Dragon in all four styles.
  - The Flowers and Jokers steps add a row for each style.
  - The lesson also teaches that some Flowers carry numbers or season names, which mean nothing in American mahjong; that some sets print CRAK or BAM on the Dragons; and that many sets include spare Jokers, extra Flowers and blank tiles, while a game uses 152.
- Lesson rows can show a tile in another style (`look`) or in several side by side (`looks`). Rows that compare styles show full-size tiles, so the detail can be seen. The pictures test counts the drawn faces as well as the storybook pictures.
- The tile preview page (`#preview-tiles`) shows every tile in each lesson style, for reviewing the drawings.
- **Later:** an artist (Bernadette or another) may redraw these. Testers asked for a traditional Joker such as a Buddha Joker, which isn't drawn yet.

## Consequences

- New: `voice` on lesson steps (`apps/web/src/lessons/types.ts`), its checks (`checks.ts`), and the recording list's handling (`audio.ts`).
- New: the voice and speed settings (`apps/web/src/game/lessonVoice.ts`).
- New in `LessonChrome.tsx`: the controls (`LessonVoiceControls`) and the sound check (`SoundCheck`). `LessonPlayer` shows the sound check before either kind of lesson.
- `speak` reads at the chosen speed. Both lesson players speak each step while the voice is on.
- "What we record and why" lists both settings under "Kept only in your browser". Nothing new is sent to the server.
- **Screen readers:** a screen-reader user who leaves the coach's voice on hears the coach and their screen reader together. The sound check offers Read instead before anything plays, so they can turn it off first.
- **Recording size:** Lesson 1's voice is about 4,700 characters, roughly 6½ minutes at normal speed. If every lesson is written this way, the full set will be several times the 13,000 characters first estimated for the ten lessons. That matters when Abby picks an ElevenLabs plan.
- No scoring or rating changes, so `docs/metrics.md` is unchanged.
- **Follow-up:** testers asked to see Dragons, Flowers and Jokers from other sets (for example a Buddha Joker). That needs new tile art, with the Classic art direction. For now Lesson 1 describes those designs in words.
