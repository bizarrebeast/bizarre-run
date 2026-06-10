# Bizarre Run — what it needs to launch on kids.bizarrebeasts.io

Status: held back from the Learning Lab launch (June 2026). Game logic, parallax
city background, obstacles, and day/night cycle are done. Two blockers remain:
Angus art and the production asset path.

## 1. Angus sprite art (replaces the procedural placeholder)

The placeholder is drawn in `drawAngus()` (index.html ~line 495). The character
box is **50×70 logical px** (displayed at devicePixelRatio 2–3), so deliver art
at **3× = 150×210 px minimum** — 256×360 or any same-ratio size is fine, PNG
with transparency, side view facing right.

States the game actually uses today:

| State | Trigger | Frames needed |
|---|---|---|
| Run cycle | on the ground (`runFrame` alternates) | 2 minimum, 4–6 looks better |
| Jump | airborne (`jumping`) | 1 (tuck/leap pose), optional 2nd for falling |
| Hit / dazed | collided (`deadTimer` blink) | 1 (eyes-X or dizzy expression) |

Optional extras the loop could use later: a "ready" idle for the title screen
and a celebration pose for milestones.

Delivery format — either works:
- **Sprite sheet**: single PNG, frames in a horizontal strip, equal cell sizes,
  plus a note of cell width/height.
- **Individual PNGs**: `angus-run-1.png`, `angus-run-2.png`, `angus-jump.png`,
  `angus-hit.png` etc.

If you're rigging from the new artwork style instead of hand-drawing frames:
export the rendered frames as PNGs at the sizes above — the game is plain
canvas 2D and just blits bitmaps; it doesn't need bones/JSON.

## 2. Production asset base (code fix, no art needed)

`index.html` line 39 hardcodes a local path that only works on this machine:

```js
const ASSET_BASE='../bizarrebeastsminiapp/public/studio/';
```

For the kids site this should become a same-origin path (e.g. `/`), because
the kids repo's `sync-home` already copies most of what the game loads:

| Game needs | On kids site already? |
|---|---|
| `social-assets/parallax-sky/` (clouds, sun, moon, curbs) | ✅ yes |
| `social-assets/parallax-buildings/` | ✅ yes |
| `city-assets/components-png/props/` (obstacles) | ❌ no — needs adding to the sync or copying into `public/` |

Suggested fix: read the base from a query param or detect the host, e.g.
`const ASSET_BASE = new URLSearchParams(location.search).get('assets') ?? '/';`
then serve the game from `/learn/bizarre-run/` with props copied in.
