# ☕ Subuh di Warung Kopi — Spot the Difference

[![make.fun](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/adhiejoey/makefun-spot-difference-20261215/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/adhiejoey/makefun-spot-difference-20261215/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)

Two pictures of the same Jakarta street coffee stall — except for a few small
details. An ojol (motorbike taxi) driver is on his break, the kettle is
steaming, the orange cat is asleep on the warm pavement… and something keeps
changing. Find every difference before the coffee goes cold and the next order
pings in.

## How to play

Open `game/index.html` in a desktop browser — no network, no build step.

- **Mouse:** click a difference in either panel. Found differences get a green
  ring and check mark on **both** pictures; the big counter shows how many remain.
- **Keyboard:** arrow keys move the crosshair, **Enter** marks, **Tab** switches
  panel, **H** spends a hint, **R** restarts, **1/2/3** jump between levels.
- Wrong clicks cost 5 seconds. Fast finds build a combo multiplier (up to ×5).
  Hints cost 50 points. Finishing banks a time bonus and earns 1–3 stars.

## Three hours, one stall

| Level | Hour | Scene | Differences |
|---|---|---|---|
| 1 · Subuh | 05.12 WIB | Dawn at Warung Kopi Mbak Sri | 7 |
| 2 · Siang | 12.30 WIB | Midday market glare | 9 |
| 3 · Malam | 21.47 WIB | Night angkringan under the bulbs | 11 |

The scene is painted entirely in code (Canvas 2D): striped tarp, hanging
bulbs, cracker jars, a wall clock, a menu board, banana bunch, gas canister,
crates, the driver's green jacket and phone, his motorbike with its delivery
box, a mosque dome and minaret behind the rooftops, power lines with birds.
Each level re-lights the same stall for its hour — dawn gradient, noon glare,
night stars and moon — and flips a different set of details: the cat vanishes,
the helmet changes colour, the clock jumps, the banner rewrites itself, a bulb
dies, the bananas thin out, the poster's star disappears…

## Dossier

- **One painter, two truths.** A single `drawScene(ctx, palette, flags, …)`
  function paints both panels; the right panel flips exactly the flags listed
  in the level's difference table. The pictures are therefore near-identical
  by construction — no accidental differences, ever.
- **Measured, not vibes.** Every difference carries its own click target
  (x, y, radius) and an Indonesian label that is announced when found
  ("Kucing orennya hilang!"). The remaining counter is always on screen.
- **Street-level scene, not a cozy room.** The subject is a working Jakarta
  coffee stall at three hours of the day, with the small human story of a
  driver between orders — the twist is that the stall itself won't sit still.
- **Complete game loop.** Level select, timer, score, combo, mistakes, hints,
  star rating, win screen, WebAudio sound effects synthesized in code (no
  audio files), full keyboard play with a visible crosshair.
- **Zero dependencies.** One static HTML file under `game/`; `main.ts`
  (Node 22, standard library only) hands in `game/`, `screenshots/` and the
  `dossier.json` built by the vendored make.fun helper.

## Run the hand-in locally

```sh
node main.ts        # writes ./out (game/, screenshots/, dossier.json)
```

MIT licensed. Built for the make.fun spot-the-difference bounty.
