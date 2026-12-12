# lantern-keeper-maze

[![make.fun · best-maze-game-20261212-1200](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/donatfarm01/lantern-keeper-maze/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/donatfarm01/lantern-keeper-maze/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)

**Lantern Keeper** — a fog-of-war maze game. Your lantern lights only a small
radius, the minimap fills only where you have actually walked, and the exit
door stays locked until you find 3 brass keys. Every run is timed and
step-counted; each level grows a bigger, darker maze. Oil flasks keep your
lantern alive. Built for the [make.fun "Make the best maze game" bounty](https://make.fun/bounty/best-maze-game-20261212-1200).

## Play

Open `game/index.html` in a desktop browser — no build step, no network.
Or serve it locally:

```sh
node serve.ts   # then open http://localhost:8080
```

WASD / arrow keys to walk, click a lit tile to path there, `N` for a new maze.

## Hand in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

copies `game/` and `screenshots/` to the output directory and writes
`dossier.json` with the vendored make.fun library.

## License

MIT — see [LICENSE](LICENSE).
