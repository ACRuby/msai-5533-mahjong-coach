# Week 7: Speech synthesis

**Branch:** `week-7-speech` · **Learning outcomes:** LO2

**From the handout:** Microphone input and/or spoken output.

## For this project

- Spoken output: ElevenLabs reads the voice script. Use the settings from `data/voice-scripts/tiles.md`: Eleven v4, speed 1.0, and the same voice for every clip.
- Pick a voice marked ∞ (permanent). ElevenLabs' older default voices end on December 31, 2026.
- Save each clip under the app's file name (`audio/{lessonId}/{lineId}.mp3`, see `docs/integration.md`), so the same clips play in the app.
- No speed control here: the app already has one (1× to 2×), so the speed is shown in the app, not rebuilt.
- Microphone input: the learner asks a question aloud, it's turned into text, and the coach answers from the lessons through `find_lesson` and says the answer.

## Done when

- [ ] Press play and hear the step
- [ ] Ask a question aloud and hear an answer
- [ ] Audio calls are in the log, with the characters and cost
- [ ] Lesson 1's clips play in the app's real Lesson 1
