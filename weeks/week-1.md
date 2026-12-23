# Week 1: Prompt engineering

**Branch:** `week-1-prompts` · **Learning outcomes:** LO1

**From the handout:** Prompt and structured-output spec; tests that check output structure across 10 runs; generation log begins.

## For this project

- Write the spec: a lesson step goes in (what's on screen, Tell me more, the tiles shown, the question and its answers); a voice script comes out as JSON.
- The JSON uses the app's own names, so it goes straight back into the app (`docs/integration.md`): `id` (the step id), `voice` (a list of paragraphs) and `direction` (how to say it). Two extras for this project: `pronounce` (tricky words and how to say them) and `estimated_seconds`.
- Check every script against the app's rules for voice scripts, listed in `docs/integration.md`.
- Write the rules into the prompt from the hand-written Lesson 1 scripts: the most important point first, written for the ear, numbers in words, no card notation ("333"), no arrows, warm but never bubbly.
- Test on three Lesson 1 steps: a read step (`tiles-03`, the Bams), a question (`tiles-06`, tap the 5 Dot) and the key idea (`tiles-09`, Dragons and their suits).
- Run each 10 times. A test checks every run is valid JSON with every field filled.
- Start `generation-log.json`: one entry per call.

## Done when

- [ ] The prompt and its spec are in `prompts/`
- [ ] Structure tests pass on 10 runs of each test step
- [ ] Every call is in `generation-log.json`
