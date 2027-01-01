# Sui-Tang Scroll (隋唐长卷) — A Historical Exhibition Game

An **educational, non-commercial** web reimplementation inspired by the board game
[*Exhibition: 20th Century*](https://boardgamegeek.com/boardgame/299544) by
Corné van Moorsel (publisher: Cwali), built as an undergraduate graduation project.

The core drafting mechanism — take a card from the column where your vessel stands,
place it into year-ordered showcases, compete for shared scoring goals — is credited
to the original design. The theme is replaced with **Sui–Tang dynasty (581–907)
Chinese history**: 99 cards of historical figures, artifacts and events, illustrated
with 22 CC0 ancient Chinese paintings from open-access museum collections
(Cleveland Museum of Art / The Metropolitan Museum of Art).

> **Note:** the UI is in Chinese. The mechanics mirror the original game.

## Modes

- **单机** — play against three tiers of built-in AI
- **热座** — pass-and-play on one screen
- **联机** — real online play with room codes (no account needed)
- **回放** — deterministic match replay from the action log

## Language

The UI ships in **Chinese and English** — click the `EN` / `中文` button at the top-right. Card names, summaries and sources are fully translated; the calligraphic elements on the painted scrolls (vertical title slips, seals, and the closing handscroll's classical-Chinese preface) are intentionally kept in Chinese as part of the artwork, as are the four AI-viewpoint commentaries on each card (marked as deep-reading material).

## Technical notes

Pure client-side JavaScript (single-file build), a zero-dependency Node.js server
for the online mode, deterministic seeding (mulberry32 + FNV-1a state hashing) so
any match can be replayed faithfully from its action list.

## Credits & thanks

- **Corné van Moorsel, Peter Joustra, Ron van Dalen & Cwali** — original game design
  — play the original on Board Game Arena: https://boardgamearena.com/gamepanel?game=exhibitiontwentiethcentury
- **JohnMothra & nalka** — the Board Game Arena implementation that inspired the
  online and replay features
- Cleveland Museum of Art & The Metropolitan Museum of Art — open-access artwork

*This project is for academic study only, with no commercial use. If you are the
rights holder and have any concern, please open an issue and it will be addressed.*
