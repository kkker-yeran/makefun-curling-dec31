# Hammer House Curling

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/kkker-yeran/makefun-curling-dec31/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/kkker-yeran/makefun-curling-dec31/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

A complete, original top-down curling game in a single static HTML file — no
network requests, no external assets, works offline in a desktop browser.

You play **RED** against a yellow AI over **4 ends**, 6 stones per team per
end, alternating throws. The hammer team throws the last stone of the end;
the hammer passes to the team that did not score. Only the team with the
stone closest to the button scores — one point for every stone closer than
the opponent's best. The AI draws to the house and goes for takeouts when
you are sitting shot.

## How to play

- **Aim** with the mouse (or ↑/↓). The dotted line previews the curling path.
- **Curl**: Q/E sets the spin — stones bend more as they slow down.
- **Throw**: hold the mouse button (or SPACE) to charge the power meter,
  release to deliver. The white tick marks draw weight to the button.
- **Sweep**: while your stone slides, hold SPACE (or the mouse) to sweep —
  the stone runs farther, curls less, and leaves a visible brush trail.
  Hold SHIFT to drag the stone short instead.
- Stones collide realistically: knock yellow out, guard your counters, or
  freeze onto shot stone. A stone that stops before the far hog line is
  removed; through the back line is out of play.
- **H** help overlay · **M** mute (WebAudio sound effects) · **R** restart.

The HUD always shows the current end, who holds the hammer, the score, and
how many stones each team has left.

## Run it

Open `game/index.html` in any desktop browser — that's it.

To build the make.fun submission dossier (Node 22+, standard library only):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` into `out/` and writes
`out/dossier.json`.

Demo scenes used for the screenshots: `game/index.html#shot1` (sweeping a
draw), `#shot2` (aiming), `#shot3` (end scoring).

## License

MIT — see [LICENSE](LICENSE).
