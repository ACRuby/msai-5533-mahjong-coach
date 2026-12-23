# 0132 — Testers review the lessons and the coaching table

- **Status:** Accepted (Abby, Nov 22, 2026: "I want to go ahead and deploy lessons and coached play, and related stuff, the testers are going to help review content"; chose the feedback button).
- **Date:** 2026-11-22
- **Builds:** decisions 0111 (the lessons: Abby signs off each one) and 0115 (the coaching table).

## Context

- **The ten lessons were live but hidden.** They were all drafts, reachable only at `#learn`. Everything that leads to them (Learn to play on the start screen, the landing page and the menu, the "New to American mahjong?" question, the first-table note) appeared only once Abby approved a lesson.
- **The coaching table was already live** for anyone signed in.
- **Abby wants the testers to help review** the lessons and the coach's words before she signs them off.

## Decision

- **Every lesson is offered while testers review them** (`TESTERS_REVIEW_LESSONS` in `apps/web/src/lessons/index.ts`). Every way into the lessons now shows. Each lesson still shows "Draft" until Abby approves it. Setting the switch to false offers only approved lessons again.
- **"Suggest a fix"** on every lesson step and on the coaching table's card, for signed-in players. A tester writes a short note (up to 1,000 characters). The screen adds where it was sent from (the lesson and step, or the coaching table) and what the coach card said then, so the admin knows which words the note is about.
- **Saved in `content_feedback`** (migration 0022), tied to the sender's account so the admin can follow up. The admin sees them at Menu → Admin → Lesson feedback: the place, the note, what the card said, who sent it and when. "Mark dealt with" hides one. The menu link shows how many wait.
- **Privacy:** listed on "What we record and why". Deleting an account deletes its notes.
- **Abby still signs off each lesson** (decision 0111): testers' notes inform her review; they don't replace it.

## Consequences

- New players are now led to the lessons, drafts included.
- No scoring, rating or setting changes, so `docs/metrics.md` is unchanged.
- **After the review:** Abby approves each lesson (its `status` becomes "approved"), then the switch goes back to false so a lesson added later waits for her.
- **Not yet:** the badge for finishing the lessons waits for Abby to choose its name and look (roadmap "A badge for finishing the lessons").
