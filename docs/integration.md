# Fitting back into the app

This project is built on its own, but what it makes goes back into the mahjong app at the end. The app's lessons should be able to use it without rework. This page is the agreement between the two: the shapes, names and rules the app expects. If something here has to change, change it in the app first, then here.

## The round trip

1. **Out of the app:** `pnpm lessons:export` (in the app) writes every lesson to `data/lessons/`. Never edit those files by hand. Export again after the app's lessons change.
2. **In this project:** read the lessons, and write voice scripts, pictures and audio.
3. **Back into the app:**
   - A voice script becomes the step's `voice` and `direction` in the app's lesson file.
   - Audio files go in the app's audio folder.
   - Abby reviews and approves every lesson before players see it (decisions 0160 and 0169).
   - The app's tests must still pass.

## Lessons and steps

- **The shape** is exactly what's in `data/lessons/*.json`.
  - A lesson has an `id`, a `title`, a `status` (`draft` or `approved`) and its `steps`.
  - A step has a `kind` (`read`, `choose`, `tap-tiles`, `tap-groups`, `sort`, `expert`, `table`) and an `id`. It also has `say` (on screen) and, optionally, `more` (Tell me more).
  - Depending on its kind, a step may also have `tiles`, `rows`, `rule`, `bullets`, its answers, `voice` and `direction`.
- **Ids never change.**
  - A lesson's `id` and a step's `id` (for example `tiles-06`) key the saved progress, the rule cards and the audio.
  - Everything this project makes is named by them.
- **Tiles are named the way players say them:** "5 Dot", "Red Dragon", "North", "Flower", "Joker".

## Voice scripts

A step's voice script is what the coach says. It's written to be heard and teaches more than the screen does (decision 0196).

**What this project writes for each step:**

```json
{
  "lessonId": "tiles",
  "steps": [
    {
      "id": "tiles-03",
      "voice": ["These are the Bams. The name is short for bamboo.", "Count the sticks..."],
      "direction": "Count along with the sticks."
    }
  ]
}
```

- `voice` is a list of paragraphs, with a short pause between each. The structured output in Week 1 can have more fields, such as pronunciations and an estimated length. `paragraphs` becomes `voice` on the way back.
- `direction` is a note for whoever records it. It's never shown or said.

**The rules the app checks** (a script that breaks them fails its tests):

- no empty paragraph;
- no blanks to fill in (`{tile}`, `{n}`), no arrows (→) and no card notation (`333`, `FFFF`): write "three threes", "four Flowers";
- nothing a player needs lives only in the voice: it must also be on screen or under Tell me more.

**The style** (decisions 0161, 0169 and 0196):

- warm, calm and steady, never bubbly;
- the most important point first;
- numbers in words and short sentences;
- the practice card's hands only, never the NMJL card's.

## Audio

- **File names:** `audio/{lessonId}/{lineId}.mp3`.
  - A step's voice script is the line `{stepId}.voice`, for example `audio/tiles/tiles-03.voice.mp3`.
  - Answer lines and shared clips follow `data/voice-scripts/lesson-audio-lines.csv`, which lists every line, its id and its path.
- **Recording settings** are in `data/voice-scripts/tiles.md`:
  - Eleven v4, speed 1.0, one voice for every clip;
  - a `[short pause]` between paragraphs;
  - "Crak" respelled "Crack";
  - capitals lowercased;
  - small numbers written out.
- **Speed:** record at normal speed. Players speed the coach up in the app, from 1× to 2×.
- **Knowing when to record again:** every line has a hash of its spoken words, in the CSV's `hash` column. When the words change, the hash changes, and the clip needs recording again. Python makes the same hash like this:

```python
def line_hash(text: str) -> str:
    """The app's hash of a line's spoken words (32-bit FNV-1a over UTF-16 code units)."""
    h = 0x811C9DC5
    data = text.encode("utf-16-le")
    for i in range(0, len(data), 2):
        h ^= int.from_bytes(data[i : i + 2], "little")
        h = (h * 0x01000193) & 0xFFFFFFFF
    return f"{h:08x}"
```

## Pictures

- **The app has no pictures for lesson steps yet.** Adding them is a change to the app, to decide when this project shows what works.
- **For now, name them like the audio:** `images/{lessonId}/{stepId}.webp`, small and compressed.
- **Tile faces are never AI-drawn.** The app draws its tiles in code (decision 0196), because image models garble characters, numbers and letters. Pictures here are scenes and ideas, not tiles.
- **Never copy a real brand's tile designs.**

## Questions to the coach

The coach answers from the lessons only, through the `find_lesson` tool (Week 4). It can't answer from anything else in the app, because this project doesn't have it. Connecting this to the app's own help chat is a decision for the app, after the course.
