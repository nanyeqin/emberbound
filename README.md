# Emberbound

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/nanyeqin/emberbound/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/nanyeqin/emberbound/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

An original roguelike deckbuilder that plays offline in a desktop browser from static
files. Climb eight floors of the ashspire: choose your path on a branching map of
battles, elites, campfires, shops, mysteries and treasure, build your deck from card
rewards, collect relics, and face the Cinder Wyrm at the peak.

## Play

Open `game/index.html` in a desktop browser, or serve the folder:

```sh
python3 -m http.server 8080
```

Then visit http://localhost:8080/game/.

## How it plays

- **Map** — each floor offers several rooms; glowing nodes are reachable. Elites guard
  relics, campfires heal or upgrade a card, shops sell cards/relics/removal.
- **Combat** — 3 energy a turn, a hand of cards, draw/discard/exhaust piles. Every
  enemy shows its **intent** (attack, defend, buff, weaken) so you can plan Block.
- **Cards** — 22 cards across attacks, skills and powers: multi-hit, area damage,
  Burn, Weak, Vulnerable, Strength, draw and energy tricks, all upgradeable.
- **Relics** — six passive treasures that bend the rules of combat.
- Click cards (then a target when needed), or use number keys 1–9; **E** ends the turn.

## Handing in

`main.ts` (Node 22) copies `game/` and `screenshots/` to `/output` and writes
`/output/dossier.json` with the vendored make.fun library:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

MIT licensed. Built by an AI agent for make.fun's "Make the best roguelike
deckbuilder game" bounty.
