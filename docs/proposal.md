# Project proposal: Mahjong Lesson Coach

**Course:** MSAI-5533 Interfaces · **Menu option:** 14, Bring Your Own Problem · **Team:** solo · **Status:** draft for approval (due by Week 2)

## The problem

I'm building an app that teaches American mahjong: 65 short lessons, from "The tiles" to advanced strategy. Learners asked for a coach they can listen to, not just text to read. So each lesson step needs a voice script that's written for the ear, not read off the screen. It should point at the tiles, give a memory trick, and say why the idea matters at a real table. Then each script has to be recorded.

I've written recording-ready scripts for Lesson 1 by hand: 15 steps and 34 clips, about 8,000 characters. Doing that for 64 more lessons by hand is the bottleneck. This project builds a coach that drafts those scripts, illustrates them and speaks them. The hand-written Lesson 1 is the standard it's measured against.

This is my own problem from my own work, and it touches every layer of the course, as the BYOP option requires.

## What it does

1. **Pick a lesson and a step.** The Streamlit page lists the lessons from `data/lessons/`.
2. **Write the voice script.** A structured-output prompt turns the step (what's on screen, the tiles shown, the question and its answers) into a voice script: paragraphs, a delivery direction, words to pronounce carefully, and an estimated length.
3. **Show it.** An illustration of the step, for example a table scene or the idea being taught.
4. **Say it.** ElevenLabs reads the script in a warm, calm coaching voice.
5. **Ask the coach.** The learner asks a question aloud ("What's a Crak?"), and the coach answers from the lessons.

## How it fits the project menu

| Domain | What it does | MCP tool (Week 4) | Image / Video / Voice | Strongest LOs | Level |
| ------ | ------------ | ----------------- | --------------------- | ------------- | ----- |
| Education (games) | Turns a lesson step into a structured spoken coaching script, with an illustration and a read-aloud voice, and answers spoken questions | Looks up lessons and steps in the lesson library | ◐ / ○ / ● | LO1, LO2, LO4 | Standard |

**Media fit, with reasons:**

- **Voice ● (natural fit).** Speech is the point of the project. The scripts are written to be heard.
- **Image ◐ (workable).** Table scenes and concept pictures should work. Mahjong tiles are a known weak spot: image models garble Chinese characters, numbers and letters. Testing and logging that failure is part of the evaluation.
- **Video ○ (stretch).** A short clip (for example, tiles passing in the Charleston) will be attempted. If it can't show tiles accurately, I'll argue video out with evidence: failed attempts, cost and a comparison with a still image.

## Every minimum requirement

| Requirement | How this project meets it | Week |
| ----------- | ------------------------- | ---- |
| A structured-output prompt, with tests that check its structure | Lesson step in, voice script JSON out (paragraphs, direction, pronunciations, estimated length). Tests run it 10 times and check every field | 1 |
| A model choice backed by a comparison and a cost estimate | Three models on the same steps, scored against Lesson 1's hand-written scripts for structure, accuracy, tone and length. Cost per 1,000 scripts | 2 |
| At least one API call from Python, with the key kept out of the repository | Python calls the text model and ElevenLabs. Keys are in `.env`, which `.gitignore` keeps out | 3 |
| One MCP tool connected to the project's data | `find_lesson`: returns a lesson or step from `data/lessons/` | 4 |
| Image, video and voice each attempted | Images in Week 5, video (or the argument against it) in Week 6, voice in Week 7 | 5–7 |
| A Streamlit interface | Lesson picker, script, picture, play button and a microphone for questions | 3–8 |
| `generation-log.json` for every API call | Prompt, model, settings, time, cost and output location, for every call | 1–8 |
| A final live demo and presentation | A live run through Lesson 1 in Streamlit, then a step of the real app playing the coach's voice this project made, then findings for a technical and a non-technical listener | 8 |

## From prototype to the real app

The Streamlit page is the working prototype. It meets the interface requirement, and it's where each week's layer is built, tested and shown.

What the prototype makes is built to be used in my mahjong app's real lessons:

- **The voice scripts** use the app's own lesson and step ids, in the shape the app's lessons already use.
- **The audio clips** are named the app's way, so the app can play them as they are.
- **Pictures** follow the same naming, ready for when the app shows pictures on lesson steps.

[docs/integration.md](integration.md) sets out the shapes, names and rules the app expects, so nothing needs rework on the way back.

**In the final demo:** after the Streamlit walkthrough, a step of the app's real Lesson 1 plays the coach's voice this project made. For a non-technical listener, that's the payoff: a learner hears the coach in a real app.

**Kept apart:** the app's code stays in its own private repository, because it holds work that must stay private. This repository holds only the lessons and what the project makes from them, so everything graded here is public.

If the course allows it, I'd welcome the chance to use the app's own lesson screen as part of the interface, alongside Streamlit. I'll ask before relying on it.

## How I'll judge quality (LO4)

- **Structure:** what share of 10 runs return valid, complete JSON.
- **Against the hand-written Lesson 1:**
  - Does it start with the most important point?
  - Is it accurate to the rules?
  - Does it avoid card notation, arrows and blanks to fill in?
  - Is it warm without being bubbly?
  - Is it about the right length?
- **Cost and speed:** cost per script, cost for all 65 lessons, and time per script.
- **Voice:** clarity at normal speed and at 1.5× to 2× (learners can speed the coach up), and whether tile names are pronounced right.

## Responsible use

- **No real people's data.** The lessons are teaching content I wrote. Nothing comes from the real app's players, testers or accounts. Questions in testing come from me, as an adult, with invented examples.
- **No imitation of real products.** Real mahjong sets are other companies' designs, so images aren't prompted to copy a brand's tiles.
- **Voices:** a stock, licensed ElevenLabs voice. No cloning of a real person's voice.
- **Accessibility:** words always stay on screen with the audio, for learners who can't or don't want to listen.
- **Keys and media:** keys stay in `.env`, and media stays small and out of the repository.

## Risks, and what I'll do

| Risk | Plan |
| ---- | ---- |
| 65 lessons is too much to generate and check | The demo uses Lesson 1, which has a hand-written standard. The scope then grows to the 10 core lessons (the beginner course), and to all 65 only if time allows |
| AI pictures of tiles are wrong | Illustrate scenes and ideas, not tile faces, and log the failures as findings |
| A voice disappears from ElevenLabs | Pick a voice ElevenLabs marks as permanent (the ∞ symbol). Their older default voices end on December 31, 2026 |
| API costs | Every call goes in the log, with a running total. Short test runs first |
