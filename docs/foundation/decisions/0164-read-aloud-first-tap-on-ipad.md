# 0164: Letting iPhone and iPad Safari read the plays

- **Status:** Accepted (Abby, Nov 29, 2026: "add the iPad tap fix").
- **Date:** 2026-11-29
- **Builds on:** decisions 0162 and 0163 (read plays out loud, on by default).
- **Roadmap:** `read-plays-aloud`.

## The problem

Safari on iPhone and iPad only lets a web page start speaking from inside something the player did, such as a tap or a key press. Reading the plays doesn't work that way: a line is spoken when play happens, often on a bot's move, long after the player last touched anything. So Safari could have stayed silent the whole game.

## Decision

- The first time the player taps or presses a key while a table is open, the app says one **silent, empty line** (volume 0) from inside that tap. Once a page has spoken, Safari lets it keep speaking, so the plays that follow are read as normal.
- Turning the "Read plays out loud" switch on also counts: that tap on the switch says the silent line too.
- This happens at most once per page load. Other browsers don't need it, and the silent line makes no sound there either.
- The app listens for touch-end, click and key-down. These are the events Safari counts as the player acting. It listens on the way down the page, so a button that stops the event still counts.

## Trade-offs

- **The line before the first tap.** If the very first line arrives before the player has touched the table, Safari may still skip it. Every line after the first tap is read.
- **Not tested on a real iPad yet.** This is the usual fix for this Safari rule, and it was checked in a desktop browser with the speech replaced by a recorder. It still needs a listen on a real iPhone or iPad.
- **No sound and no data.** The silent line makes no sound and nothing leaves the device.
