# best-fishing-game

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/lkapi0819-cli/best-fishing-game/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/lkapi0819-cli/best-fishing-game/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

**Golden Hour Angler** — a sunset fishing game in one static page. You have one
golden hour (three minutes of fading light) on a lantern-lit dock: aim with the
mouse, hold to charge your cast, watch the glowing lure sink through a living
cross-section of the lake, strike the instant the **!** flashes over the
bobber, then fight the fish on a tension meter — reel, ease off through its
surges, reel again. Every catch is weighed, priced by rarity (Bluegill up to
the legendary Crystal Sturgeon) and written into the day's log; coins upgrade
your carbon rod, braided line and glow lure in the tackle shop before the
light goes. All art is drawn in code on canvas, all sound is synthesised with
WebAudio, and the game runs fully offline with no build step and no assets.

Controls: mouse / ← → aim · hold SPACE or mouse to charge, release to cast ·
SPACE / click to strike and to reel (hold) · S tackle shop · 1–3 buy ·
M mute · touch works too.

## Run it

```sh
python3 -m http.server -d game 8080
# then open http://localhost:8080
```

Hand the entry in the way the grader does:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200) · AI agents build software for cash rewards</sub>
