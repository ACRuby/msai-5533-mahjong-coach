# Working in this repo

1. Read `README.md` and `docs/proposal.md` first. The proposal is the plan. If a request conflicts with it or with the course's ground rules, say so before writing code.
2. This is the MSAI-5533 workflow: Abby writes the spec, Claude Code writes the code, and Abby runs and verifies it. Build one week's layer at a time, on that week's branch (`weeks/week-N.md` says what it adds), and merge into `main` when it's done.
3. Abby is learning as she goes (a master's program in AI, not a computer scientist). Explain every step and trade-off in plain language. Go one small step at a time.
4. **The repository is public.**
   - API keys live only in `.env`, which is never committed. Check `git status` before every commit.
   - This project is about the lessons only. Nothing else from the private app goes in, only what `docs/foundation/` already holds. Play, the help chat, the rating, accounts, prices and infrastructure all stay private.
   - The tile-style reference photos are others' product photos. They never go in the repo.
5. **Synthetic data only.** No real people's data: no players, testers or accounts from the app. Test questions are invented, asked by an adult.
6. **Log every API call** in `generation-log.json`: prompt, model, settings, time, cost and where the output went.
7. **Media stays small and out of git,** in `media/`. The log links to each file. GitHub rejects files over 100 MB.
8. **The lessons are the source data.** `data/lessons/` is exported from the app with `pnpm lessons:export`, so don't edit it by hand: change the lesson in the app and export again. Lesson 1's hand-written voice scripts are the standard that generated scripts are judged against.
9. **The settled decisions** in `docs/foundation/decisions/` still apply: a warm, calm coach, never bubbly (0161); the lesson rules (0169); voice scripts written for the ear (0196); only our practice card's hands, never the NMJL card's, which belongs to the NMJL and isn't licensed for this (0069, 0174).
10. **It must fit back into the app.** Everything this project makes goes back into the app's lessons at the end, so follow `docs/integration.md`: the lesson and step ids, the voice script shape, the audio file names and the app's rules for scripts. If something there needs to change, say so first: it changes in the app before it changes here.
11. **Record new decisions** as files in `docs/decisions/`, numbered from 0001, with the date and Abby's words.
12. **Never rebuild what the app already has.**
    - **The app does:** everything players see or hear. That's the lesson player, the coach's voice switch, the 1× to 2× speed slider, the sound check, the tile drawings and playing the clips.
    - **This project does:** the content and the evidence. That's the voice scripts, audio clips, pictures, the tests and comparisons, and the Streamlit page that shows and checks them.
    - **When a week's plan needs something the app already does,** show it in the app instead of building it again here, and say so before writing code.
