# 0146 — Traditional Flowers, crane Bams and zodiac Jokers, with one animal per player

- **Status:** Accepted (Abby, Nov 28, 2026: "Yes, traditional Flowers", "use cranes for the birds on all of the tiles", "Zodiac animals", then "Player picks one").
- **Date:** 2026-11-28
- **Builds:** the Storybook Tiles canvas (claude.ai/artifact/UDfjL943bKrrEfF6FFP8Ge). Roadmap: `tile-art-cultural-review`, `joker-animal-picker`.

## Context

- The storybook tile set (decision 0145 set the look) was first drawn with invented Flowers inside a green arch and castle characters as Jokers.
- Abby moved the set toward a Chinese storybook feel, and asked that it respect the culture and avoid appropriation. The guidance was to follow a specific tradition faithfully, avoid stereotypes and decorative "pan-Asian" mixing, and have people from the culture review it before it ships.
- A set has 8 Joker tiles, but the zodiac has 12 animals.

## Decision

- **Flowers** follow the traditional mahjong flower tiles: the Four Gentlemen (梅 plum, 蘭 orchid, 菊 chrysanthemum, 竹 bamboo) and the Four Seasons (春 spring, 夏 summer, 秋 autumn, 冬 winter). They keep the subjects of Chinese flower-and-bird painting but are drawn chunky and rounded, like the character tiles. A red seal in the top-left corner carries each one's character and marks all eight as Flowers. In play they still count as interchangeable Flowers.
- **Bam birds** are red-crowned cranes, a Chinese symbol of long life.
- **Dragons** are the heads of Chinese parade (dragon-dance) dragons, seen face on: a square projecting snout, a boxy open mouth with teeth top and bottom, big round eyes under heavy curled brows, branching gold antlers, a tall flame crest, flame-shaped fringe and beard, whiskers, decorative curls and scales, and a flaming pearl on the brow. The zodiac Dragon Joker keeps its own, separate look. Red keeps 中 and Green keeps 發 in the corner, and White stays in its Soap frame. Heads alone stay readable at hand and discard size, where a whole winding body did not.
- **Jokers** are the twelve animals of the Chinese zodiac. Each keeps the Joker frame (purple border, gold inner line, JOKER ribbon), so a Joker is never mistaken for another tile. The zodiac Dragon is drawn in the Chinese style (antlers, whiskers, no wings) to stay distinct from the three Dragon tiles.
- **Each player picks one animal**, and every Joker on their screen shows it. That includes Jokers in other players' exposures and in the discards. A player's Jokers always match, as in a physical set, which keeps them quick to spot. The choice is a display preference, like a theme. Other players see their own pick.
- **No birth date is asked for.** Players choose the animal directly, so picking "my year" never means sharing a birth year.

## Style rules for all tile art

Set after a consistency review of every tile (Abby, Nov 28: outlines or not, "but not mix", with a Pixar feel):

- **No outlines.** Shapes are separated by colour and light, as in a 3D animated film. Thin drawn lines that are the subject itself (stems, branches, whiskers, mouths) are fine; a dark line traced around a filled shape is not. Design trims such as the Joker ribbon edge and the Flower seal's inner line stay.
- **Soft light from the top left.** Every filled shape at least 3 units across gets the same soft highlight toward its top left and a soft shade at its edge. This also keeps white subjects (rabbit, crane, White Dragon) readable on the ivory face without an outline.
- **Pale subjects use a warm or tinted fill, not pure ivory,** so they never sit the same colour as the tile face (for example the goat's wool).

## Consequences

- **Shipped before the cultural review** (Abby, Nov 28: "apply and deploy all UI changes to production", then "Ship everything now" when asked whether the art should wait). This changes the earlier plan to keep the art as a draft until reviewed. The review by Chinese and Chinese-American players (roadmap `tile-art-cultural-review`) now happens after release, and its findings change the live art.
- **In the app:** each face is an SVG picture exported from the canvas into `apps/web/src/tiles/art/` by `tools/tile-art/export_tiles.py`. The app still draws the corner index and the easy-read dragon letters itself, so easy-read tiles work as before. Each of the eight Flower tiles shows its own Flower, chosen by which Flower tile it is; in play all Flowers still count the same.
- **The Joker animal** is a choice in the table settings ("Joker animal"), listing each animal with its birth years and a note that the zodiac year starts at Lunar New Year. Until a player picks, Jokers show this year's animal (Abby, Nov 28), which changes at Lunar New Year (the Horse until February 6, 2027, then the Goat). Players can change it any time. It's remembered in their browser, like the other table choices.
- The castle Jokers have been removed from the canvas. The arch Flowers stay there as earlier drafts only.
