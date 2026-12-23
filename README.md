# Mahjong Lesson Coach

MSAI-5533 Interfaces, semester project. Option 14, Bring Your Own Problem. Solo project.

A coach for learning American mahjong. You pick a lesson; the app turns each step into a spoken coaching script, illustrates it, and reads it aloud in a warm, calm voice. It answers spoken questions too ("What's a Crak?"). It's built from the lessons of a real app I'm developing, so every layer solves a real problem I have: writing and recording voice scripts for 65 lessons.

The proposal is in [docs/proposal.md](docs/proposal.md).

It covers the lessons only. At the end, what it makes goes back into the app's lessons. [docs/integration.md](docs/integration.md) says how it has to fit: the same lesson and step ids, voice scripts in the app's shape, and audio files named the app's way. [docs/foundation/](docs/foundation/README.md) holds the lesson work already done in the app.

## What's here

| Folder or file | What it is |
| -------------- | ---------- |
| `data/lessons/` | Every lesson as JSON (65 lessons, `index.json` lists them). Each step has what's on screen, the tiles shown, questions and answers. Lesson 1 also has hand-written voice scripts: the gold standard the AI is measured against. |
| `data/voice-scripts/` | The hand-made ElevenLabs recording script for Lesson 1 (`tiles.md`), the shared clips (`common.md`), and every line the coach can say (`lesson-audio-lines.csv`). |
| `generation-log.json` | Every API call: prompt, model, settings, time, cost and where the output went (a minimum requirement). |
| `weeks/` | What each week adds, one file per week, on that week's branch. |
| `.env.example` | The keys the app needs. Copy it to `.env`; `.env` is never committed. |

## Weeks and branches

Each week has its own branch, `week-1-prompts` to `week-8-demo`. A week's work happens on its branch and is merged into `main` when it's done, so `main` always runs.

| Week | Branch | Module | Added to the project | LOs |
| ---- | ------ | ------ | -------------------- | --- |
| 1 | `week-1-prompts` | Prompt engineering | A prompt that turns a lesson step into a structured voice script; tests that check the structure across 10 runs; the generation log begins | LO1 |
| 2 | `week-2-models` | Text generators | The same task on three models, scored against Lesson 1's hand-written scripts; a model choice with the cost per 1,000 scripts | LO4 |
| 3 | `week-3-rest` | REST | A Python script calls the API with the key kept out of GitHub; the first Streamlit page | LO2 |
| 4 | `week-4-mcp` | MCP | A one-tool MCP server that looks up lessons | LO3 |
| 5 | `week-5-images` | Image generators | An illustration for each step; cost and failures logged | LO2, LO4 |
| 6 | `week-6-video` | Video generators | A short clip, or a documented argument that video doesn't belong; a responsible-use note | LO2, LO4 |
| 7 | `week-7-speech` | Speech synthesis | The coach speaks with ElevenLabs; the learner can ask a question aloud | LO2 |
| 8 | `week-8-demo` | Demo | A live demo; findings for a technical and a non-technical listener | LO4, LO5 |

## How it's built

Same workflow as the class: I write the specs, Claude Code writes the code, and I run and verify it.

## Ground rules

- **No real people's data.** The lessons are teaching content I wrote. Nothing comes from the real app's players, testers or accounts.
- **Keys stay private:** in `.env`, which `.gitignore` keeps out of the repository.
- **Media stays small:** generated images, audio and video go in `media/`, which isn't committed. The generation log says where each one is.

## Running it

Coming in Week 3.

## Rights

The lesson content is © the author, all rights reserved. It's shared here for the course only.
