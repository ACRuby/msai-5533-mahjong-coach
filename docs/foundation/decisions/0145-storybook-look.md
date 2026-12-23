# 0145 — The storybook look, in jewel tones

- **Status:** Accepted (Abby, Nov 28, 2026: "apply the storybook look to the design system", then "Yes, start building").
- **Date:** 2026-11-28
- **Builds:** the Dragon Index design system (claude.ai/artifact/76TiAsjj3evS9T5a4ajEt3) and the Storybook Look canvas (claude.ai/artifact/W8zxKnQBA9yubDY7zNHowi). Roadmap: "Create an engaging UI experience, designed beyond basic functionality".

## Context

- Abby wanted a commercial-grade look and found the app flat. She asked for an animated-film feel ("a Pixar kind of feel"): warm, dimensional and a little playful. Then a more feminine but warm palette in jewel tones, not pastels, a step lighter than deep, with a background purple that leans blue rather than red.
- The direction was worked out on the canvas (the table, a today-vs-storybook comparison, the reveal and the landing page) and then written into the design system as tokens, components and guidelines.
- The app's own stylesheet still had the earlier flat look: a cream page, flat green felt, thin tiles, flat buttons and white panels.

## Decision

The app takes the storybook look, starting with its foundations:

- **A lit violet room** behind every screen (`--room-light` → `--room` → `--room-deep`). Text straight on it is light (`--on-bg`, `--on-bg-muted`).
- **Surfaces switch their own ink.** Panels and cards are listed once in `styles.css` under "Surfaces". Inside one, `--ink`, `--muted`, `--line`, `--bg`, `--better`, `--worse` and link colour take the surface's values. So every existing rule that says `var(--ink)` reads right on the room and inside a card, without rewriting each screen. A new panel-like box joins that list.
- **Jewel colours:** ruby primary buttons, amethyst only for Mahjong, emerald felt inside a garnet rim with a gold trim line, a rosewood rack, topaz tile backs, topaz for "picked", sapphire for "just drawn", blush panels.
- **Depth:** a lit top, a solid side or lip, and one soft shadow on tiles, buttons (which rise on hover and sink on press), panels, the rim and the rack. Reduced motion turns the movement off.
- **Fonts:** Fredoka for headings, buttons and numbers; Nunito for reading text. Both are **served with the app** (`@fontsource-variable`), not loaded from Google, so no player's address goes to a font service. Both are SIL Open Font License, which allows bundling in commercial software, so `tools/licenses` now treats `OFL-1.1` as permissive.
- **Dark mode** deepens the room and turns panels deep indigo with light ink. Tiles, felt, rim, rack and buttons stay the same.
- **Sizes don't change** in this step. Tile, wall and table sizes stay as they were, because the fit-the-window layout (decisions 0046, 0107, 0108, 0110, 0133) is built around them.

## Readability

Every text pair was checked on every page in light and dark with an automatic contrast check in the browser. All pass WCAG AA (4.5:1 for text, 3:1 for large text). To get there:

- The felt and rack are a shade deeper than on the canvas, so seat names and rack labels read clearly. The design system was updated to match.
- The corner buttons on the table are cream like other secondary buttons.
- The "dealer" badge sits on a dark pill.
- The focus ring is light on the room and dark inside panels, instead of the amber ring that was too faint (1.9:1) on the old cream page.

The badge medals keep their own fixed colours, unchanged by this step.

## Consequences

- Screens that paint their own background with fixed colours keep them until restyled: the badge medals and the printable quick reference, which stays black on white for paper.
- Classic mode (decision 0036) keeps the same look as Full; it only hides extras.
- `docs/table-design.md` describes the new colours.
- Next steps, each its own change: the landing page's layout from the canvas, bigger chunkier tile sizes (checked against the fit-the-window layout), and table themes (roadmap `table-themes`).
