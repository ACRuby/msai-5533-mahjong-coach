# 0111 — The tutorial: ten short lessons on a real table

- **Status:** Accepted (Abby, Nov 21, 2026). Roadmap: "Interactive tutorial on how to play" and "Design the first-time experience".
- **Date:** 2026-11-21

## Context

- **The charter (pillar 4)** asks for interactive lessons for complete beginners, one idea at a time, practised on a real table run by the same rules engine, with progress saved, and never scored or rated.
- **Decision 0035** keeps the tutorial and first lessons free for everyone.
- **The app-review research (Nov 21)** ranked a beginner path as the most important thing to have before the app-store launch. Teaching is the most praised feature in both stores.
- **Decision 0069:** until the NMJL confirms the licence covers showing lines of the card, lessons use only the practice card.

## Decision

**The lessons, about 3 to 5 minutes each:**

1. **The tiles:** suits, Winds, Dragons, Flowers, Jokers, and which Dragon goes with which suit.
2. **Reading the card:** colours, X (may be exposed) and C (must stay concealed), values. Practice card only.
3. **Jokers:** where they can and can't stand in.
4. **The Charleston:** right, across, left, the blind pass, the second Charleston, the courtesy pass.
5. **Your turn:** draw, discard, the order of play.
6. **Calling a discard:** exposing a group, the time bar, Wait!.
7. **Declaring mahjong:** arranging and exposing a hand, and false mahjong.
8. **Joker swaps.**
9. **Dead hands and scoring:** who pays, and the doubles (jokerless, self-drawn, discarder).
10. **A first game:** a full practice game against gentle bots with a coach. It ends by explaining why rated tables give no hints, and inviting the player to start calibration.

**How a lesson works:**

- A coach card above the real table gives one step at a time, with **Show me** and **Read it again**. Tiles glow to show what the step is about.
- Steps are never timed. A wrong try gets a gentle explanation and another go.
- Large print. Easy-read tiles and the magnifier work throughout.

**Who can open the lessons:** everyone, without an account (Abby). A **Learn to play** button goes on the landing page. A guest's progress is kept in their browser, and moves to their account when they make one.

**A new player's first sign-in:** they're asked once, "New to American mahjong? Start the lessons" or "I know how to play" (Abby). The second goes straight to the new-game screen. The lessons stay in the menu either way.

**A badge for finishing the lessons:** yes (Abby). It comes from the Dragon Index Design badge catalogue, and Abby picks its name and look. Roadmap: "A badge for finishing the lessons".

**The words:**

- Claude drafts each lesson in plain language, written fresh and never copied from the NMJL rulebook or the card.
- Abby reviews and signs off every lesson before it goes live, as with the rules chatbot's knowledge base.
- The drafts are kept in the repo, so changes are reviewed like code.

**Building it, in three pull requests:**

1. **Foundation:** the engine can start a hand from a planned deal (a pure function, tested), and a lesson player shows the coach card on the real table. Lessons 1 and 2 are included, so Abby can try the format early.
2. **Lessons 3 to 7.**
3. **Lessons 8 to 10**, the first-sign-in question, the Learn to play button, and progress saved to the account.

## Consequences

- Lessons never touch the Dragon Index, ratings or the NMJL score history.
- When the NMJL confirms the licence, lesson 2 can also show real-card lines, at most 3 at a time (decision 0069).
