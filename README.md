# Aerial Flyover

A meditative screensaver that simulates flying over an infinite procedurally generated agricultural landscape. The same perspective physics as the reference tool (`aerial_crop_generator.html`), but the camera moves — drifting, banking gently, changing direction on its own — over a world that goes on forever in every direction.

No libraries. No build step. One HTML file, open in any browser.

---

## Why this exists

After building the static reference tool, the next question was: what if you could just sit with it? Let the landscape scroll past. Pause when something catches your eye. It's the difference between studying a map and watching out the window of a plane.

The goal was something genuinely calm — slow enough to be meditative, varied enough to stay interesting, with correct enough perspective that your brain accepts it as a real place passing below.

---

## How to use it

Open `aerial_fly.html` in any browser. It starts flying immediately.

**Controls are in the bottom panel, which auto-hides after 3.5 seconds. Move your mouse to bring it back.**

| Action | How |
|---|---|
| Pause / resume | Click the canvas, or press **Space** |
| Save current frame as PNG | Click **Save frame**, or press **Cmd/Ctrl+S** |
| Adjust any setting | Drag any slider — changes apply live |

The HUD in the top-left corner shows current world position, heading in degrees, and speed.

---

## The controls

| Control | What it does |
|---|---|
| **Altitude** | Camera height in ground units. Higher = less perspective distortion, more uniform field sizes. Lower = more dramatic foreshortening toward the edges. |
| **Tilt** | How far the camera leans off straight-down. Positive (▼) = tilted forward, fields compress toward the top of the frame — matches a real forward-facing aircraft camera. Zero = pure nadir, almost no distortion. Negative (▲) = tilted backward. |
| **Warp** | Amplitude of the sine-wave terrain displacement. Bends field edges and circle shapes as if the land isn't perfectly flat. |
| **Circles** | Probability that any given field cell contains a pivot irrigation circle. |
| **Multi-circle** | Probability that a large enough cell gets subdivided into 2–4 smaller pivot circles sharing one block. |
| **Speed** | How fast the camera moves across the ground, in ground units per frame. The default is very slow — almost imperceptible drift. |
| **Bank frequency** | How often the plane picks a new heading. Low = long straight legs (30 seconds between turns). High = restless, turns every few seconds. |
| **Nudge heading** | A manual offset added to the autopilot's current heading target. Drag left to steer left, right to steer right. Release to center and the autopilot resumes normally. |
| **Pivot arms** | Toggle the dashed line from each circle center representing the physical irrigation arm. |
| **Circle fill / rings** | Toggle the wedge shadows (partially harvested sectors) and concentric tonal rings inside each circle. |
| **Warp** (toggle) | Enable/disable the terrain displacement entirely. |

---

## How it works

### The infinite world

The ground is divided into tiles of 3×3 world units. Each tile is uniquely identified by its integer grid coordinates `(tx, ty)`, and its contents are generated from a deterministic seed derived from those coordinates via an integer hash function:

```javascript
let h = (tx * 374761393 + ty * 668265263) | 0;
h = ((h ^ (h >>> 13)) * 1274126177) | 0;
seed = Math.abs(h) % 999983 + 1;
```

This means the same tile always generates the same fields — a tile at `(3, -7)` looks identical every time you fly over it. The world is infinite and consistent without storing anything.

Every frame, the visible world extent is computed by inverting the projection across 8 screen probe points (corners and edge midpoints). The resulting world bounding box determines which tile coordinates are visible. Only those tiles are generated and drawn. A cache stores recently-visited tiles so they don't regenerate on every frame, and old tiles are evicted when the cache exceeds 200 entries.

### Tile generation

Within each tile, rows and columns are laid out to **exactly fill** the tile boundaries with no gaps — a constraint that tripped up earlier versions of the tool. Row edges accumulate from the bottom of the tile upward; the last row is clamped to the tile top edge. Column widths are normalized so they sum to exactly the tile width, with the last column taking any floating-point remainder.

Each field cell is assigned a type: plain rectangle, harvest strips, L-shaped sub-region, trapezoid, single pivot circle, or multi-circle block. The type is drawn randomly from a weighted list. Cell dimensions, colors, circle sizes, pivot arm angles, and wedge positions are all determined by the seeded RNG so they're stable across revisits.

### The projection

Identical to the reference tool — a tilted pinhole camera model. The camera sits at height `camH` in ground units. A tilt angle `α` (derived from the tilt slider as `sinAlpha = tilt / (camH + 0.5)`) makes the effective depth of each ground point depend on its distance in the tilt direction:

```
depth(gx, gy) = camH + gy × sinAlpha
```

A ground point `(wx, wy)` in world space is first rotated into camera-relative space by the current heading:

```javascript
const dx = wx - camX, dy = wy - camY;
gx =  dx * cos(heading) + dy * sin(heading);
gy = -dx * sin(heading) + dy * cos(heading);
```

Then projected to screen:

```
sx = nadirSx + (gx / depth) × F
sy = nadirSy + (gy / depth) × F
```

where `F = camH × scale` and the nadir point is fixed at screen center. The heading rotation is what makes the world appear to move and turn beneath a stationary camera — the camera doesn't rotate, the ground coordinate frame does.

### The heading system

The flight path is governed by a **heading target** system — the same architecture a real autopilot uses, simplified considerably.

At any moment the plane has a current heading (in radians), a heading velocity (angular rate of change), and a target heading it's trying to reach. A hold timer counts down; when it reaches zero, a new target is chosen:

```javascript
const turnAmt = (Math.random() * 0.7 + 0.15) * Math.PI;  // 27°–135°
const sign = Math.random() < 0.5 ? 1 : -1;
headingTarget = heading + sign * turnAmt;
headingHoldTimer = holdMin + Math.random() * (holdMax - holdMin);
```

The plane steers toward the target via a spring-damper: each frame, the angular error (shortest path around the circle, handling wrap-around) is multiplied by a steer strength, added to heading velocity, and then damped:

```javascript
let angleDiff = (((headingTarget + nudgeRad) - heading + Math.PI * 3) % (Math.PI * 2)) - Math.PI;
headingVel += angleDiff * steerStrength * dt;
headingVel *= damping;
headingVel = Math.max(-0.25, Math.min(0.25, headingVel));
heading += headingVel * dt;
```

The `nudgeRad` term is the heading nudge slider — it adds a continuous manual offset to the target so you can steer without fighting the autopilot. Set it back to zero and the autopilot smoothly resumes.

**Bank frequency** adjusts `holdMin` and `holdMax`: at low frequency, hold times are 28–34 seconds (long straight cruise legs); at high frequency, 2–8 seconds (restless, constantly turning). The math: `holdMin = 2 + (1 - bankFreq) × 26`.

### Circle color — tonal realism

In real aerial photographs, pivot irrigation circles are not outlined in a contrasting color. They are filled regions — the same soil and crop surface as the surrounding field, just at a different growth stage, moisture level, or fallow state. The boundary is simply where one tonal zone ends and another begins.

The code models this with a `circleShift` value stored on each field, drawn from a discrete set:

```javascript
circleShift: R.pick([-65, -50, -38, -28, -18, 18, 28, 40, 55, 68])
```

Positive values produce a circle lighter than its field (irrigated, green crop, high moisture). Negative values produce a darker circle (fallow, tilled, dry soil). The circle fill color is computed at draw time by parsing the field's hex color and applying the shift to all three channels:

```javascript
const [r,g,b] = hexToRgb(fieldColor);
const [cr,cg,cb] = shiftRgb(r,g,b, circleShift);
```

The edge stroke is a slightly darker version of the circle fill (not the field color), so the boundary reads as a tonal edge rather than a drawn line. Concentric rings use the midpoint between field and circle tone for a subtle layered effect.

Wedge shadows (the partial-harvest sectors visible in many real pivot fields) are drawn as a sector 35 points darker than the circle fill. Pivot arms are a darkened version of the circle fill color, so they remain readable against both light and dark circles without ever being a jarring contrasting hue.

The shift distribution is deliberately uneven — values of ±18 and ±28 (subtle) through ±55 and ±68 (noticeable) — so the landscape varies between barely-distinguishable circles and strongly-contrasting ones, matching the range visible in the reference photographs.

---

## Interaction design decisions

**Auto-hiding HUD.** The controls fade out after 3.5 seconds of inactivity. The intent is that once you've set your preferences, the screen is uncluttered — just the landscape. Moving the mouse brings everything back. While paused, the HUD stays visible.

**Click to pause.** The whole canvas is a pause button. This makes it easy to freeze on a frame that catches your eye without reaching for a specific control.

**Save frame.** The PNG export captures exactly what's on screen at the moment of pause — full canvas resolution, filename includes a timestamp so you don't accidentally overwrite a previous save.

**No seed input here.** Unlike the reference tool, the flyover world doesn't expose seed control — the landscape is meant to be experienced in motion, not recalled by number. The world is always new even though any given tile is always consistent with itself.

---

## Relationship to the reference tool

`aerial_fly.html` and `aerial_crop_generator.html` share the same core mathematics:

- Identical projection model (`makeProj`, `makeUnproj`, `sinAlpha` depth formula)
- Same seeded LCG random number generator (`Rand` class, Park-Miller algorithm)
- Same field type vocabulary (strip, L-shape, trapezoid, single circle, multi-circle)
- Same tonal circle fill approach

The key differences are that the flyover app adds a heading coordinate frame (the rotation step before projection), an infinite tiled world (replacing the single bounded grid), and the animation loop. The reference tool adds a nadir crosshair, explicit seed control, and the inverse-projection grid-fitting that keeps fields visible at extreme tilt angles — that same inverse projection is used here for tile visibility culling.

---

## File structure

Everything in a single `aerial_fly.html` file:

- **CSS** (~150 lines): full-screen canvas layout, HUD overlay, auto-hide transition, slider styling
- **HTML** (~60 lines): canvas, HUD status display, control panel
- **JavaScript** (~430 lines):
  - `Rand` — seeded Park-Miller LCG
  - `makeProj` — forward projection (world → screen, with heading rotation and warp)
  - `makeUnproj` — inverse projection (screen → world, for tile visibility)
  - `tileHash` — integer hash from tile coordinates to RNG seed
  - `genTileFields` — generates all fields and ponds for one tile
  - `getTile` — cache wrapper around `genTileFields`
  - `hexToRgb`, `shiftRgb` — color helpers for tonal circle fills
  - `drawCircle` — renders one pivot circle with fill, edge, wedge, rings, arm
  - `subCircleLayout` — positions 2–4 sub-circles within a multi-pivot block
  - `render` — main animation loop: flight dynamics, tile culling, draw calls
  - `togglePause`, `exportPNG` — interaction handlers
  - Slider bindings and HUD auto-hide logic
