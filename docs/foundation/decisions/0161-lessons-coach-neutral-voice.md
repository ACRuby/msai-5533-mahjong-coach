# 0161 — The lessons' coach: a neutral voice, friendly but not overly cheery

- **Status:** Accepted (Abby, Nov 28, 2026: "neutral voice for now, the voice should be friendly but not overly cheery").
- **Date:** 2026-11-28
- **Builds on:** decision 0160 (the lessons build) and the lessons spec's open question about the coach. Roadmap: "Decide the lessons' coach: a named character or a neutral voice".

## Context

The lessons spec asked whether the coach should be a named character (for example a friendly grandparent figure) or a neutral voice. A character might help children, but it means a name, a look and a personality to design and keep consistent. The lessons are about to be recorded once a voice is picked (roadmap "Replace the app's spoken audio with ElevenLabs voices"), and every line is ready in `docs/specs/lesson-audio-lines.csv`.

## Decision

- **For now, the coach is a neutral voice, not a named character.** The lessons keep calling it "the coach". It has no name, picture or backstory.
- **The voice is friendly but not overly cheery:** warm, calm and steady, like a patient teacher at the table. It isn't bubbly or sing-song, and it doesn't put on excitement. This guides choosing the voice and how lines are delivered when they're recorded.
- **"For now":** a named character can come later without rewriting the lessons, because they never name the coach.

## Consequences

- When Abby picks the voice, the candidates are judged against this: friendly and clear, never over-excited.
- **The new lessons' words were toned down to match** (Abby, Nov 28: "Yes, tone them down"). The short cheers before a right answer's why are now "Right.", "That's it." and "Good." (they were "Nice!", "You got it!" and "Exactly!"). Exclamation marks are gone from feedback, nudges ("Look again."), recaps and "Welcome back." Lesson 6.4 is now called "Common mistakes". The in-app button is still named "Mahjong!", as it is at the table.
- The ten live lessons keep their words during the tester review (decision 0160), so their few exclamations stay for now. Roadmap: "Bring the ten lessons up to the new lesson rules".
- No change to how the app plays, scores or rates, so `docs/metrics.md` is unchanged.
