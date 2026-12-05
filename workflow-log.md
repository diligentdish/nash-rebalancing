# Workflow log: Nash "Rebalancing, defined"

Built with the Rive CLI (rive 1.12.0) and Claude Code. Each milestone records the
designer's prompt, what changed, and the design decisions behind it.

---

## Setup

**Prompt:** "Read nash-motion-brief.md. Set up a Rive project in this folder with the
Rive CLI, using the files in ./assets, and open the live preview. Then build Milestone 1
only (the ground pattern) and show me a screenshot before going further. Start
workflow-log.md."

**What changed**

- Installed the Rive CLI from `releases.rive.app/cli/install.sh`. The script was
  downloaded and read before running: it checks the tarball's SHA-256 against the
  release manifest and installs only into `~/.rive`, with no sudo. Usage analytics
  were turned off (`rive analytics off`).
- `rive create .` scaffolded `rive.yaml`, `scene.rml`, `AGENTS.md` and `CLAUDE.md` in
  this folder.
- `rive.yaml`: `main: Main`, and `assets/`, the brief and this log are excluded, so
  editing them does not trigger a rebuild and nothing in them ships in the `.riv`.
- The official mark went in with the CLI's own converter:
  `rive svg assets/nash-mark-chartreuse.svg --out=art/nash-mark.rml --artboard=Mark`.
  This produces a native Rive path from the official SVG, with no tracing or
  hand-placed vertices. Every tile uses this converted path unchanged.
- The live preview runs with `rive .`, fit set to `contain` so the whole 1920x1080
  frame shows in the window.

**Decisions**

- **Markup written by hand, not generated.** The Rive CLI docs ask that `.rml` be
  edited directly rather than produced by a script, so it stays editable in the Rive
  Editor. All markup here is hand-written. The only scripts were throwaway layout
  tests in a scratch folder (below), not part of the project.

---

## Milestone 1: The ground

**Prompt:** (same as Setup) "build Milestone 1 only (the ground pattern)".

**What changed**

- `ground.rml`
  - `Tile` (Blue 500) and `TileAccent` (Blue 400): component artboards holding the
    official mark path at its native size (384.6 x 407.1 units).
  - `BlockA` / `BlockB`: the 2x2 repeat (mark, horizontal mirror, vertical mirror,
    180-degree turn) at a pitch of 400 x 422 units. BlockA's unflipped tile is the
    Blue 400 accent; BlockB has none.
- `scene.rml`
  - `Main`: 1920x1080, Blue 600 background, clipped to the frame.
  - `Ground` node: 10 x 5 blocks at scale 0.34. On screen the mark is about
    131 x 138 px and the roads are about 5 px.
  - A 15 s master timeline (900 frames at 60 fps) with a linear drift of
    (-136, -72) px, about 9 px/s. It loops for now so the preview keeps playing.

**Decisions**

- **Reading the tiling off the photo.** The brief says to tile the mark "on a
  hexagonal grid, as the photo shows". A plain grid of identical marks did not match
  the photo. The mark's straight edges only slope one way (\), but the photo's
  diamonds need both (\ and /). The photo is also mirror-symmetric twice: each bowtie
  mirrors left to right, and each bowtie lobe mirrors top to bottom. So the fabric
  repeats in a 2x2 block: the mark, its horizontal mirror, its vertical mirror and its
  180-degree turn. Throwaway SVG renders at the photo's scale confirmed it. The
  result reproduces the photo's bowties (two facing bites), diamonds (four slanted
  edges meeting) and vertical roads, at the measured vertical period (~835 units).
- **The mark is never altered.** Flips and turns are applied to copies of the official
  path, as on the fabric. The path itself is exactly what `rive svg` produced.
- **Color mapping.** The photo's light teal tiles become Blue 500 and its dark gaps
  become Blue 600, so the gaps read as roads. The photo's accent tiles fall on a
  regular stagger and are always the unflipped mark. They become Blue 400
  "secondary tiles", one in eight, on the same stagger. No chartreuse anywhere:
  nothing has happened yet, so Nash has not acted.
- **Low contrast on purpose.** Blue 500 on Blue 600 is quiet. The ground is the world
  as it is. Contrast is saved for the light trails (Blue 200/100) and for the one
  chartreuse moment.
- **Scale.** About 7 blocks across the frame, denser than the photo, so it reads as a
  city-scale road network for the deliveries in Milestone 2, not as a fabric close-up.
- **Drift.** Linear and constant, like a camera on a slow dolly during a long
  exposure. An ease would add an "event" to a beat that should feel like nothing has
  happened yet. The pattern covers the frame through the end of the drift (checked at
  the last frame).

**Open questions, and the designer's decisions**

- *Blue 400 for roads?* The brief lists Blue 400 for "roads" too, but here the roads
  are the Blue 600 gaps.
  **Decision:** keep roads Blue 600. Light only the stretch of road a trail is on, in
  Blue 400, and let it fade after the trail passes.
- *Road width (~5 px), tile size (~130 px) and drift speed* are first guesses.
  **Decision:** keep the tile and road sizes for now; revisit after Milestone 2.
- *Wordmark files.* The assets folder has four wordmark files (black, chartreuse,
  two-tone, aberration) rather than the single `nash-wordmark.svg` the brief names.
  Their fills are `#D4FE00`, not the Chartreuse 50 token `#C9FF00`.
  **Decision:** don't recolor the wordmark files. The `#D4FE00` vs `#C9FF00`
  difference is logged as a question for Nash (below). Choose the variant at
  Milestone 5.

## Questions for Nash

- The official wordmark SVGs are filled `#D4FE00`, but the brand page gives
  Chartreuse 50 as `#C9FF00`. Which is canonical for the wordmark on dark
  backgrounds? The files are used as supplied, not recolored.

**Checks:** `rive . --verify` clean, `rive inspect` shows 0 problems, frames
captured at 0 s, 3 s and 14.98 s (`build/shots/`).

---

## Milestone 2: The flow

**Prompt:** "Decisions for the log: (1) Keep roads Blue 600; light only the stretch
of road a trail is on in Blue 400, fading after it passes. (2) Keep the tile and road
sizes for now; revisit after Milestone 2. (3) Don't recolor the wordmark files; log
the #D4FE00 vs #C9FF00 difference as a question for Nash. Choose the variant at
Milestone 5. Now build Milestone 2: light trails as deliveries moving along the roads,
styled like long-exposure photography (bright core in Blue 100, soft glowing tail in
Blue 200). Vary speeds and lengths; keep the rhythm calm. Show me a screenshot and
update the log."

**What changed**

- `scene.rml`: a `Trails` node inside `Ground`, so the trails ride the drift and sit
  above the tiles. It holds seven deliveries (T1-T7). Each is one route path with
  five trimmed strokes that share a moving head.
- The master timeline keys each trail's `TrimPath.offset`, one linear ramp per pass.
  Trails enter between 3.2 s and 5.7 s; T1 and T2 make a second pass.

**Decisions**

- **Where the roads are.** The 2x2 block leaves two families of lines that never
  touch a tile. Vertical roads run every 400 units (x = 392.3 + 400k), through the
  gap between tile columns. Horizontal lines run every 422 units
  (y = 414.55 + 422k), threading between tile points and through the bowtie and
  diamond plazas. Deliveries drive the vertical roads and turn only at plazas, like
  junctions. Four of the seven turn once or twice; corners are rounded (radius 80
  units) so a turn reads as a vehicle, not a pixel path.
- **One rule for every length: tail = speed x 0.5 s exposure.** This is how a real
  long exposure behaves: faster deliveries leave longer streaks. Speeds run from
  320 to 560 px/s, so tails run from about 160 to 280 px. Speed and length vary
  together instead of being set independently.
- **How a trail is drawn.** Five strokes, each shorter than the one under it, all
  ending at the same head:
  - **Road far:** Blue 400 at 44%, 2.2x tail length. The older half of the lit
    road, already fading.
  - **Road near:** Blue 400, the stretch the trail is on now.
  - **Halo:** Blue 200 at 35%, wide, heavily feathered, additive, 0.8x tail.
    The bloom.
  - **Glow:** Blue 200 at 70%, feathered, additive, 0.6x tail.
  - **Core:** Blue 100, thin, round cap, slight feather (motion blur), 0.3x tail.

  Stacking shorter, brighter layers toward the head gives a tail that fades from a
  hot core into the road. A single gradient can't follow a path around a corner;
  stacked trims can. The Blue 400 road light is the designer's decision (1):
  only the stretch a trail is on lights up, and it fades behind it.
- **Iteration on the look** (three passes, judged from screenshots):
  1. The first version read as crisp neon tubes: a narrow glow and a hard core.
     Added a wide feathered halo and a separate brighter glow over the front 60%.
  2. The round caps on the wide halo left a ghost puff at each tail end. Switched
     the halo and glow to square ends (the feather still softens them).
  3. The halo alone at the tail still read as a detached blob. Shortened it to
     0.8x tail and narrowed it, so the faint road light carries the very end.
- **Calm rhythm.** Seven deliveries with staggered entries at least 0.4 s apart,
  four to seven on screen at once. They run in both directions so the frame never
  reads as a single current. Movement is constant speed (linear), as a light streak
  is; easing would make vehicles look like UI elements.
- **Trails never pop.** Each route runs about 2,000 units past the frame at both
  ends, more than the longest lit-road window. Trails start parked offscreen, enter
  and leave entirely offscreen, and the trim never wraps. Nothing is visible before
  3 s, so the ground beat stays clean.
- **Built for Milestone 3.** All timing is in the master timeline, so a stall
  is one more keyframe pair on one trail. T3 (center route, down-right-down) is
  the likely candidate for the exception.

**Checks:** `rive . --verify` clean, 0 `inspect` problems, object count 70 -> 405.
Frames at 2.95 s (ground only), 4.5 s, 6 s and 7 s in `build/shots/m2-*.png`.

**To revisit (designer's decision 2):** tile and road sizes, now that trails are on
them. At 5 px the roads hold the core well, but the lit-road line is subtle on the
vertical roads.

---

## Milestone 2, revision 1: Trails as long-exposure light

**Prompt:** "The trails read as short dashes, not long-exposure light. Make them feel
photographic: Tails 3–4 tiles long, fading smoothly from bright head to transparent
end. Thin bright core in Blue 100, plus a wider soft glow in Blue 200 at low opacity
around it. Make the Blue 400 road afterglow more visible and let it linger about 1
second after a trail passes, then fade. Keep 7 trails, but make 1–2 of them longer
and slower, crossing most of the frame, for variety. Show me frames at 6s and 7s and
log this as a decision: 'Trails must read as long-exposure light, per Nash's imagery
rule.'"

**Decision (designer):** Trails must read as long-exposure light, per Nash's
imagery rule.

**What changed**

- **Tails 3–4 tiles long.** Five standard trails have tails of 470–560 px (3.3–3.9
  tiles, a tile being ~143 px tall) at 420–520 px/s.
- **Two long, slow trails.** T4 runs right along a horizontal plaza line and T6 runs
  left along another. Each has a ~7-tile tail (950–1,000 px) at 210–230 px/s. By
  10.5 s they have crossed about 75–90% of the frame width, in opposite directions
  at different heights.
- **Smooth fade, head to nothing.** Every trail is now:
  - **Glow:** 10 layers of Blue 200 at 10%, 20 px wide, feather 20, additive.
  - **Core:** 4 layers of Blue 100 at 35%, 2.4 px wide, round cap, additive.

  The layers are stacked and nested, so brightness ramps evenly from a white-hot
  head to a transparent end.
- **Road afterglow, visible and lingering.** Four stacked Blue 400 layers, 7.5 px
  wide (up from 5 px), keep the road about 87% lit until 1 s after the tail passes,
  then fade out over about 0.75 s.
- **One keyframe track per trail.** Each trail's moving window is a `TrimPath` inside
  a `GroupEffect`, and every layer slices a fixed fraction of that window with its
  own static trim.

**Decisions and reasons**

- **Exposure rule relaxed.** Milestone 2 tied tail length to speed (tail =
  speed x 0.5 s), which is physically right but made slow trails short. The
  designer asked for long *and* slow trails, so tail lengths are now set per trail
  by eye. Standard trails still roughly follow length ≈ speed x 1.1 s; the two long
  trails deliberately break it.
- **Restructured before adding layers.** A smooth fade needs many layers. Keying
  each of the 18 layers separately would have meant 126 keyframe tracks. A scratch test
  confirmed that a stroke's own trim applies within a shared `GroupEffect` trim (the
  white sub-trim landed exactly on the front quarter of the window). That cut it to
  7 tracks. Tail shape can now be tuned without touching timing, and Milestone 3's
  stall is a keyframe change on a single track.
- **Iteration on the look** (judged from frames at 6 s, plus close-ups):
  1. Four glow layers with a light feather showed as visible beads along the tail.
  2. Heavier feathering (28) removed the beads but spread the glow so thin the
     trails read as wires.
  3. Ten finer layers at 10% each, feather 20: smooth and visibly glowing.
- **Nothing before 3 s.** Long T4's bloom reached about 20 px into the frame at
  2.95 s. Starting it 0.2 s later made the pre-3 s frame pixel-identical to the
  bare ground (0.00% difference).

**Checks:** `rive . --verify` clean, 0 `inspect` problems, object count 405 -> 769
(more paint layers, fewer keyframe tracks). Frames in `build/shots/m2b-t6_0.png` and
`build/shots/m2b-t7_0.png`.

---

## Milestone 2, revision 2: Roads only, and dimmer trails

**Prompt:** "Read nash-motion-brief.md and workflow-log.md, including the Handoff
section. Then make the two Milestone 2 refinements listed there: 1. Re-plan the routes
so every trail and its road afterglow travels only along real gaps in the pattern: the
vertical roads and the diagonal zigzag edges between the diamonds. Any sideways
movement should zigzag along the diagonal edges, never cross a tile. Log: 'The pattern
is the map; deliveries only travel its roads.' 2. Reduce trail brightness and glow by
about 20%. Keep the Blue 400 road afterglow as it is; it's already subtle. Log the
reason: the chartreuse moment in Milestone 3 must be the brightest thing on screen.
Reopen the live preview if needed (`rive .`) and show me frames at 6s and 7s."

**Decisions (designer)**

- The pattern is the map; deliveries only travel its roads.
- Trails are about 20% dimmer: the chartreuse moment in Milestone 3 must be the
  brightest thing on screen. The Blue 400 road afterglow stays as it was, because it
  is already subtle.

**What changed**

- **Routes.** T3, T4, T5, T6 and T7 were re-planned. T1 and T2 were already straight
  down vertical roads and are unchanged. No trail moves straight sideways any more:
  - **T3** (centre, the planned stall trail): down road 7, then two zigzag steps
    down-right, then down road 9.
  - **T7:** up road 14, one zigzag step up-left, then up road 13.
  - **T5:** zigzags left along row 2, then turns down road 12.
  - **T4 and T6** (the long trails): zigzag across the whole frame, along rows 6 and
    3, in opposite directions.
- **Timing kept.** Each re-planned trail keeps its speed, tail length and entry time.
  Its window length and keyframes were recomputed for the new route lengths. T3
  still enters at 4.0 s, so Milestone 3's stall plan is unchanged.
- **Brightness.** Glow layers went from Blue 200 at 10% to 8% (alpha 0x1A to 0x15),
  and core layers from Blue 100 at 35% to 28% (0x59 to 0x47). Each is exactly 80% of
  its old alpha. The four Blue 400 road layers are untouched.

**How the road map was read** (measured from the official path, in mark units)

- The column gaps x = -7.7 + 400c are the vertical roads. Going down any column, the
  road alternates between a **diamond** (four straight slanted tile edges) and a
  **bowtie** (four facing bites). A cell is a diamond where c+r is odd, on rows
  y = -7.45 + 422r.
- Along a row, a diamond's side vertex meets the next bowtie through a narrow
  **throat**: a gap about 20 units tall between two tile corners. This is where the
  old straight horizontal routes squeezed between tile points.
- The sideways moves use only two kinds of leg:
  - **Diamond leg:** runs along the diamond's slanted edge, from its top vertex
    (where the road enters) down to the throat. It sits half a road-width inside the
    edge, the same clearance a trail has on a vertical road.
  - **Bowtie leg:** runs from the throat across the open bowtie lobe to the notch
    where the column road leaves the bowtie.
- **Chaining the legs.** For a long sideways trail they run peak, throat, valley,
  throat, and so on: a ∧ over each diamond and a ∨ through each bowtie, so the whole
  route is a zigzag. For a short jog, one diamond leg and one bowtie leg lead
  straight onto the next road down, a staircase.
- Off-frame, the route ends run straight; they are never visible.

**Decisions and reasons**

- **The bowtie leg is the one leg not on an edge.** A bowtie has no straight edges,
  only curved bites, so no diagonal can follow it. Its lobe is open Blue 600 ground,
  not a tile, so the leg crosses empty road surface. It ends exactly at the road
  notch, and its angle is close to the diamond leg's, so the two read as one
  continuous zigzag.
- **Tight turns at junctions.** Corners are rounded at 30-60 units (10-20 px) where
  the old routes used 80. A wide radius at a road junction would swing the core onto
  a tile corner.
- **Verified on the tiles, not by eye at full size.** The 20 px glow hides where the
  core actually sits. A scratch copy of the scene, zoomed 3x with only the cores
  drawn, showed every route at 6 s and 7 s. Every core stays on Blue 600: hugging
  diamond edges, through throats and notches, down road centres. The glow and road
  afterglow spill over tile edges by the same amount they do on the vertical roads.
- **Measured the dimming.** In the 6 s and 7 s frames, median trail brightness fell
  20-23% (0.35 to 0.27 and 0.33 to 0.26 relative luminance).

**Open question, for the designer**

- **Trail heads still clip to white.** At the head, the four additive core layers
  plus the glow add up to more than full Blue 100. The head therefore renders pure
  white (luminance 1.0), about 5,000-5,700 pixels per frame, down from 6,400-7,400.
  Chartreuse #C9FF00 has a luminance of 0.84, the same as Blue 100 itself. So with a
  20% cut the tails are clearly dimmer, but the hottest point of every trail is still
  brighter than the chartreuse will be. Fixing it means capping the head so the
  stacked cores peak at or below Blue 100, by trimming the core count or alphas near
  the head. That changes the white-hot head the designer approved in revision 1, so
  it was left for the designer to decide.

**Checks:** `rive . --verify` clean, 0 `inspect` problems. The frame at 2.95 s is
byte-identical to the ground-only frame (nothing before 3 s). Frames:
`build/shots/m2c-t6_0.png` and `build/shots/m2c-t7_0.png`.

---

## Milestone 2, revision 3: Overhead city view

**Prompt:** "Designer decision: I want turns, but with straight lines and clean right
angles, like watching delivery routes from directly overhead. No zigzags. 1. First
check whether any straight horizontal path already exists through the pattern's gaps.
If not, add horizontal avenues: every 2–3 tile rows, spread the rows apart to open a
straight channel the same width and color (Blue 600) as the vertical roads. Keep the
tile shapes and colors unchanged; change only row spacing. 2. Route trails along
streets and avenues only, with right-angle turns that have a small rounded corner,
like a long-exposure car turning. Nothing may cross a tile. 3. No two trails on the
same stretch of road at the same time, and no trails overlapping. Trails may pass
through an intersection, but never at the same moment. 4. Keep the long-exposure look
and the 20% dimmer brightness. Log: 'Designer chose an overhead city view: straight
streets and avenues with right-angle turns, no zigzags, no overlaps. Avenues added to
the ground to make turns possible.' Show me frames at 6s and 7s."

**Decision (designer):** Designer chose an overhead city view: straight streets and
avenues with right-angle turns, no zigzags, no overlaps. Avenues added to the ground
to make turns possible.

**Step 1: was there already a straight horizontal path?** Strictly, yes, but not
one that reads as a street.

- Every tile in a row spans the same height. So between two tile rows there is a
  straight line that no tile touches: about 13 units clear mid-block and 19 units
  between blocks, against 15.4 for a vertical road.
- That line is only marked by single tile corners, one every 400 units. Between
  them it runs straight through the middle of each diamond and bowtie.
- It is the line the revision 1 routes used, which the designer rejected in
  revision 2 as skimming between tile points. A vertical road, by contrast, runs
  between long, parallel straight tile edges.
- So there was no street-like horizontal channel, and avenues were added.

**What changed**

- **Avenues (`ground.rml`).** Within each 2x2 block, the lower tile row now sits
  15.4 units lower (one vertical-road width). The block height grows from 844 to
  859.4.
  - That opens a straight Blue 600 avenue every 2 tile rows (about 292 px apart on
    screen), between the two rows of each block.
  - Tile shapes, colours, accents and the street spacing are unchanged.
  - `scene.rml` places the block rows at the new 859.4 pitch.
- **Routes (`scene.rml`).** All seven routes were rebuilt from straight runs along
  streets (x = -7.7 + 400c) and avenues (y = 422.25 + 859.4j; avenue 0 is the top
  one on screen).
  - Every turn is a right angle at a street/avenue crossing, rounded at 40 units
    (about 14 px).
  - **T1:** down street 4, left along avenue 2, out the left edge.
  - **T2:** up street 11, right along avenue 1, out the right edge.
  - **T3:** down street 7, right along avenue 2, then down street 10.
  - **T4** (long): right along avenue 3, across the whole frame.
  - **T5:** down street 2, left along avenue 1.
  - **T6** (long): left along avenue 0, across the whole frame.
  - **T7:** in from the right along avenue 2, then down street 13.
- **Timing.** Speeds, tail lengths and layers are unchanged, including the 20%
  dimmer glow and core. Two entry times moved: T4 from 3.2 s to 3.5 s, T3 from 4.0 s
  to 3.8 s (see below). Each window length and keyframe pair was recomputed for the
  new route lengths.

**Decisions and reasons**

- **Where the avenues go.** The rows are spread inside each block, where the tile
  rows already come closest (13 units). That keeps each avenue as narrow as
  possible: about 28.5 units (10 px) clear at its pinch points. The gap between
  blocks was already 19 units, so an avenue there would have been 34.
- **What the avenues look like on bare ground.** The tile rows have no flat edges:
  an avenue runs along a line of diamond and bowtie points. So on the bare ground it
  reads as the pattern pulled apart by a road width (diamonds and bowties slightly
  taller) rather than as a walled channel. It reads as a street once a trail lights
  it.
- **Corners sit in plazas.** Every street/avenue crossing falls in an open diamond or
  bowtie plaza, so the rounded corner has room and never meets a tile. All six
  corners were checked at 3x zoom with each trail's full window drawn as a thin
  line. Every corner arc and every straight run stays on Blue 600.
- **"No overlaps", made testable.** A scratch simulator stepped the whole timeline
  (2.9-15 s, every 1/30 s, with the camera drift). It checked two rules:
  - **Bright parts never meet.** A trail's bright part (head to tail end) never
    comes within 75 units (25 px) of another's. Crossing the same intersection is
    allowed, at different moments.
  - **No shared stretch.** Two trails never share a stretch of road, travelling
    along it in either direction, while either is lit there, afterglow included.
- **The plan that passed.** The first plan had one conflict: T3 and T7 met on
  avenue 2. The search found several clean plans, and the one chosen gives a T3
  route that suits the Milestone 3 stall. That plan still had T3's tail clearing
  avenue 3 only 32 px before T4's head arrived: legal, but it would read as a near
  miss. Moving T3's turn to street 10, T3 0.2 s earlier and T4 0.3 s later opened
  that to 183 px. The closest any two bright parts now come is 143 px (T2 and T3,
  around 6.4 s).
- **Long trails on the outer avenues.** T6 (top avenue) and T4 (bottom avenue) each
  hold their avenue for most of the piece. So the trails entering from the top stay
  left of T6's approach, and the trails entering from the bottom stay right of T4's.
  This is what makes a no-overlap schedule possible with seven trails.
- **Same avenue, different stretches.** At about 7 s, T1, T3 and T7 are all lit on
  avenue 2, on separate stretches at least 400 px apart, never the same stretch.

**Checks:** `rive . --verify` clean, 0 `inspect` problems. The frame at 2.95 s is
byte-identical to a trail-free render of the new ground (nothing before 3 s). Frames:
`build/shots/m2d-t6_0.png` and `build/shots/m2d-t7_0.png`.

**Still open:** trail heads still clip to white, above chartreuse (revision 2's open
question). The 20% dimming is kept as asked.

---

## Milestone 2, revision 4: Smooth trails

**Prompt:** "Read nash-motion-brief.md and workflow-log.md, including the Handoff
section. The trails look blocky, almost pixelated; they don't truly blur. First, tell
me in two or three sentences what's causing it (for example stacked copies, stepped
glow layers, short segments, or preview resolution). Then fix it: Build each trail as
one continuous path, with corners that stay smooth. A thin bright core whose opacity
fades smoothly along its length, from head to tail. A soft glow made with Rive's
feathering (soft edge) feature instead of stacked copies, if the CLI supports it. If
it doesn't, tell me the best alternative before using it. Log the cause and the fix.
Show me only one frame, at 7s, zoomed in close on a single trail at full resolution."

**Cause.** Stacked copies with stepped ends. Each trail was 18 strokes on one route:
4 road, 10 glow and 4 core layers, each trimmed to a slightly shorter slice. A slice
ends in a hard cut, so the fade was a staircase: a visible jump in brightness and
width every 0.1 of the tail for the glow, and every quarter for the core. Each glow
slice ended in a soft-edged rectangle, and each core slice ended in a bright round
cap. The 4 cores also added up to flat white over most of the tail, so the core
didn't fade at all. It was not preview resolution: a 4x render (7680x4320) showed
the same blocks.

**What changed** (`scene.rml`)

- **Three strokes per trail instead of 18**, all on the trail's one route path, with
  the same keyed window as before: road afterglow, glow, core. Object count for the
  trails fell from 126 strokes to 21.
- **The fade is a gradient, not a stack.** Each stroke is filled with a
  `LinearGradient`: transparent at its tail end, brightest at the head.
  - Core: Blue 100, 2.4 px, 0 → 25% → 60% → 100% at the head.
  - Glow: Blue 200, 20 px, 0 → 30% → 80% at the head.
  - Road afterglow: Blue 400, 0 → 87% over its last 0.75 s of travel, then 87%.
  - The peaks are the old stacks' totals, so the 20% dimming holds.
- **The gradient rides the trail.** A gradient is a straight line in the shape's
  space, while the trail moves along the route. So each gradient's start and end are
  keyed: the start follows the tail end and the end follows the head. Keys are linear
  between the frames where a point enters or leaves a rounded corner, and held
  outside the trail's run.
  - The positions came from the route geometry and each window's existing keys.
  - 72 keyed properties were added at the end of the master timeline. The window
    timing is untouched.
- **Glow by feathering.** The CLI supports `Feather` on strokes, which the old layers
  already used. Now it is one stroke, 20 px wide with feather 40 (was 20), so the glow
  falls off smoothly across its width instead of showing a band edge.

**Decisions and reasons**

- **Why a gradient fade stays smooth around corners.** Every route turns only one way
  on each axis (down then left, down-right-down, and so on). So any point further
  along the trail is also further along the gradient's tail-to-head line. The fade
  can't reverse at a corner. It only compresses slightly on the shorter leg, which
  doesn't show.
- **Corners.** One stroke per paint means nothing overlaps itself at a turn. The
  stacked additive layers used to brighten the inside of each corner. All three
  strokes use round joins, and the 40-unit (14 px) rounded corners are unchanged.
- **Glow width, chosen from two 4x renders.**
  - Width 60, feather 40 (chosen): a soft falloff with no band edge.
  - Width 44, feather 52: too faint. The glow nearly vanished beside the core.
- **Unchanged.** Routes, timing, the no-overlap guarantee, and nothing visible before
  3 s. The 2.95 s frame is pixel-identical to the previous build.

**Measured (T3 at 7 s, probes down the trail):**

- Before, the core read pure white over the whole visible leg (~240 px).
- Now it is white only over the front ~65 px, then fades steadily (E2FFFF → A9C6EF →
  859FC6 toward the corner).
- The glow 16 px off-centre is a little brighter than before (476083 vs 315071),
  because the feather is wider.

**Still open:** the head still reaches white for its front ~65 px, above
chartreuse (revision 2's open question). It is much shorter than before, but capping
it is still the designer's call.

**Checks:** `rive . --verify` clean, 0 `inspect` problems. Frame:
`build/shots/m2e-t7_0-T3-closeup.png`. It shows T3 at 7 s, cropped from a 4x
(7680x4320) render, so it is rendered vector detail, not enlarged pixels.

---

## Milestone 3: The exception and Nash's fix

**Prompt:** "Build Milestone 3: the exception and Nash's fix (about 7–10.5s).
1. The exception: one trail stalls mid-street. Its head dims and flickers, and a Jolt
plays at that spot: one-shot aberration, 3px RGB channel split, 550ms decay,
easeOutQuint. The nearest tiles shudder very slightly. Keep it calm, not catastrophic.
2. Nash acts: a new route draws itself in Chartreuse 50 (`#C9FF00`), starting from
the stalled trail: a clean right-angle detour along the streets and avenues, around
the block. It's the brightest thing on screen and the only chartreuse element.
3. The fix: the stalled trail recovers and follows the chartreuse route in its normal
long-exposure light, and the chartreuse fades as the trail passes over it. The
delivery completes. 4. Every other trail keeps flowing normally the whole time; the
world doesn't stop for one exception. Follow all existing rules: no crossing tiles,
no overlaps, Jolt only for exceptions. Log the decision: 'Chartreuse traces the
confirmed new route: it appears exactly when Nash acts, per the brand rule.' Show me
two frames: the moment of the Jolt, and the chartreuse route mid-draw."

**Decision (designer):** Chartreuse traces the confirmed new route: it appears exactly
when Nash acts, per the brand rule.

**The sequence** (T3 is the exception trail; all in `scene.rml`)

| Time | What happens |
| --- | --- |
| 5.2 s | T3 enters from the top, down street 7 (1.43 s later than before). |
| 7.0 s | T3 stalls mid-block on avenue 2, between streets 7 and 8. The Jolt fires there, and the tiles either side of the head shudder. |
| 7.0–9.0 s | T3 holds still. Its head drops to about 35%, flickering for the first 0.9 s, then holds dim. |
| 8.17–8.87 s | Nash acts. The chartreuse route draws itself from the stalled head: on along avenue 2 to street 8, up to avenue 1, right to street 9, down to avenue 2, then half a block on. |
| 8.9–9.13 s | T3's head comes back to full strength. At 9.0 s it moves again at its old speed (420 px/s). |
| 9.0–10.98 s | T3 follows the route. The chartreuse is trimmed at T3's head, so its light covers the route as it goes. From 10.0 s the rest fades (opacity 1 → 0.4) until it is gone. |
| after | T3 carries on along avenue 2 and leaves by the right edge: the delivery completes. |

**What changed**

- **T3's route** is the confirmed route: street 7, avenue 2, then the detour around the
  block, then avenue 2 out the right edge. Up to the stall point it is the same road
  as before. Its timing track gained a hold from 7.0 to 9.0 s, and its gradient keys
  were recomputed so the fade stays on the trail through the stall and the detour.
- **`Nash route`**: one shape on the same road and corners as T3's detour.
  - A 3 px Chartreuse 50 line plus a soft feathered glow at 30%.
  - A trim draws it and, later, eats it from the start.
  - It sits under T3, so T3's light passes over it.
- **`Jolt`**: red (`#FF2030`) and blue additive copies of the stalled head, bent round
  its corner like the trail itself.
  - They start 3 px out on either side and decay to nothing over 550 ms.
  - Offset and opacity both run easeOutQuint (cubic 0.22 1 0.36 1).
  - The Jolt is hidden at every other moment.
- **Tile shudder:** block B3-2 holds the tiles either side of the stalled head. It
  shakes by up to 1.5 px for 0.5 s, damped (0.22% of the frame's pixels move).
- **Trail cores are capped at Blue 100** (all seven trails). They now draw in normal
  blend at 85% instead of additive at 100%.

**Decisions and reasons**

- **Where it stalls.** At the old timing, T3 at 7 s was about to cross avenue 3. T4
  holds avenue 3 for several seconds, so any detour there would cross T4's light.
  - Delaying T3 by 1.43 s puts it mid-block on avenue 2 at exactly 7.0 s, with open
    blocks around it.
  - "Mid-street" became mid-block: a trail can only turn where a street meets an
    avenue. So the route first continues to the next crossing, then goes around.
- **Which block.** Avenue 2 from street 8 to 9 is taken as blocked, and the route goes
  around it via avenue 1.
  - That block is clear of every other trail while T3 is there. T2 holds avenue 1
    only from street 11 rightwards; T1 and T7 use avenue 2 only far to the left and
    right.
  - Going around below would have meant avenue 3, which is T4's.
- **How it ends.** T3's old ending ran down street 10 across avenue 3, which T4 holds
  until about 13 s. So after the detour T3 stays on avenue 2 and exits right.
- **How the head dims.** Only the head dims, not the whole trail. The gradient stops
  at T3's head are keyed, so the tail keeps its shape. The flicker is irregular and
  settles quickly, to read as a fault rather than an alarm.
- **Jolt kept calm.**
  - Only two channels (red and blue) are split. The green channel is left in place,
    so the split never adds a white flash.
  - The split runs on a 30° diagonal, so it shows along the streak and not only at
    its tip.
  - The red is the one in the official aberration wordmark.
  - It plays only here: it is the one exception in the piece.
- **Chartreuse is the brightest thing on screen.** This needed revision 2's open
  question settled. The additive trail heads clipped to pure white (luminance 1.0),
  above chartreuse (0.84).
  - Cores now draw in normal blend at 85% Blue 100, so no trail pixel can pass the
    Blue 100 token.
  - Measured on full frames from 8.2 to 11 s: no pure-white pixel anywhere, and other
    trails peak at 0.79–0.81 luminance.
  - The brightest pixels are on the chartreuse route, where T3's glow lands on it at
    the handover.
  - This changes the white-hot heads approved in revision 1. The heads now read as
    Blue 100, not white.
- **Route speed.** The route draws in 0.7 s with an ease-out: quick and decisive, but
  not a flash. It then holds, complete, for 0.13 s before T3 moves, so it reads as
  confirmed before it is used.

**No overlaps (re-checked).** A scratch simulator stepped the timeline from 2.9 to
15 s, every 0.05 s, with T3's new timing and the chartreuse route as an extra lit
path.

- No two trails share a stretch of road, and the route shares none with any trail.
- The closest any two bright parts come is 179 px (T3's waiting tail and T6, at
  8.7 s). That is up from 143 px before.
- The route stays at least 292 px from every other trail.
- The route uses only streets and avenues, and its corners sit in plazas, as T3's
  do.

**Checks**

- `rive . --verify` clean, 0 `inspect` problems.
- The 2.95 s frame is pixel-identical to the previous build.
- No chartreuse pixel appears before 8.17 s or after 10.98 s. No Jolt colour appears
  outside 7.0–7.55 s.

**Frames**

- `build/shots/m3-t7_02-jolt-closeup.png`: the Jolt at 7.02 s, cropped from a 4x
  render. At full size the split is 3 px.
- `build/shots/m3-t8_43-route-drawing.png`: the route mid-draw at 8.43 s, full frame.

---

## Milestone 3, polish pass

**Prompt:** "Three polish fixes before Milestone 4: 1. Start the first trails at about
1.5s so the opening isn't static. 2. Make the chartreuse route the brightest thing on
screen: same feathered glow treatment as the trails, and a slightly thicker core.
3. Check the Jolt at the stall: is it visible at full speed? If it's hard to notice,
increase the RGB offset slightly but keep it at 550ms. Tell me what you changed. Log
all three as designer decisions. Show me one frame, at the moment the chartreuse route
is fully drawn."

**Decisions (designer)**

1. The first trails start at about 1.5 s, so the opening isn't static.
2. The chartreuse route gets the same feathered glow treatment as the trails and a
   slightly thicker core, so it is the brightest thing on screen.
3. The Jolt's RGB offset goes up slightly, from 3 px to 5 px, because at full speed
   the split was hard to notice. Its duration stays at 550 ms.

**1. Earlier start**

- **What changed.** T1 now enters at 1.5 s and T4 at 1.7 s (both 1.8 s earlier). T6
  enters at 2.4 s (1.17 s earlier). T2, T5, T3 and T7 are unchanged.
  - Only the keyframes moved, by the same number of frames for each trail's timing
    track and its gradient keys.
  - T4 and T6 are still crossing at 15 s, so their frame-900 values were recomputed
    from their speeds.
- **Why T6 moved less.** Moving T6 1.8 s earlier too brought its head within 37 px of
  T3's waiting tail at 6.6 s. That is legal (the rule is 25 px) but reads as a near
  miss. Three other T6 starts were simulated:

  | T6 start shift | Closest approach |
  | --- | --- |
  | -0.67 s | 179 px |
  | -1.17 s (chosen) | 156 px |
  | -2.5 s | 0 px, a collision |

  -1.17 s keeps three trails on screen by 2.4 s.
- **The ground beat is now 0–1.5 s.** The brief's "no trails before 3 s" is replaced
  by this decision. Nothing is visible at 1.40 s; T1 is in by 1.55 s.
- **Re-checked.** The simulator stepped the timeline from 1 to 15 s, every 0.05 s,
  with the Nash route as an extra lit path. There are no shared stretches, the closest
  approach is 156 px (T3 and T6, 6.75 s), and the route stays 292 px from every other
  trail. Shifting T2 earlier as well was also tested; it changed nothing, so T2 stays.
  T3's stall at 7.0 s and all of Milestone 3's timing are unchanged.

**2. Chartreuse route**

- **What changed.**
  - The glow is now the trails' treatment: 60 units (20 px) wide, feather 40,
    additive, at 80%. It was 40 units wide, feather 32, normal blend, at 30%.
  - The core line went from 3 px to 4 px (9 → 12 units). The trail cores are
    2.4 px.
- The core stays in normal blend, so the line itself is exactly Chartreuse 50; the
  glow blooms around it.
- **Measured** on full frames at 8.87, 9.5 and 10.2 s:
  - The core is #C9FF00 (luminance 0.84).
  - Where its glow overlaps, the route reaches 0.90–0.94.
  - Every other trail peaks at 0.80, with no pure-white pixel anywhere.
  - The brightest pixels in each frame are on the route.

**3. Jolt**

- **Measured first.** Frames 7.0–7.55 s were rendered with and without the Jolt and
  compared around the stall.
  - At 3 px it registered: the stall area changed for about 0.2 s (13 frames),
    strongest for the first 0.1 s.
  - But almost no pixel showed a clean red fringe (0–6 per frame). Each copy's wide
    glow (15 px) covered the other's offset line, so the split read as a brief magenta
    flicker rather than an RGB split.
- **What changed.**
  - The offset is now 5 px (14.7 ground units, still on the 30° diagonal).
  - Each channel copy's glow is narrower: 24 units (8 px) wide, feather 12, down
    from 44 and 24.
  - Duration (550 ms), curve (easeOutQuint) and opacity are unchanged.
- **Result.** In the first frame, 220 pixels now show a clean red fringe, with a
  matching blue one on the other side. The split reads as two separate lines for
  about 0.12 s, then settles. The total visible duration is unchanged, about 0.2 s of
  the 550 ms decay.
- The brand spec says 3 px; 5 px is the designer's call for this piece, logged here.

**Checks:** `rive . --verify` clean, 0 `inspect` problems. Frame:
`build/shots/m3b-t8_87-route-drawn.png`, the route fully drawn at 8.87 s (frame 532).

---

## Milestone 4 (revised): Destination, Rebalancing and the lockup

**Prompt, part 1 (destination tile):** "The destination tile is the one circled in the
attached screenshot: the light accent tile inside the chartreuse detour. Two changes:
End the chartreuse route at that tile, so the delivery arrives at it and stops there
instead of continuing past it. Keep the route on real roads only. That tile is the one
that lifts off the ground, rebalances, and becomes the final mark. Since accent tiles use
the official mark shape, swap in the official SVG at full quality as it rises, so it
stays crisp at large size. Confirm which tile you've identified, with a cropped
screenshot, before building the rest."

The tile was identified as the Blue 400 accent tile of block B4-2: the only accent
tile inside the detour, in its lower half, just above avenue 2. A cropped 2x render
with the tile outlined was shown. **The designer confirmed it.**

**Prompt, part 2 (build):** "Read nash-motion-brief.md and workflow-log.md, including
the Handoff section. Build the revised Milestone 4 (about 10.5–15s): 1. Zoom: after the
exception, the camera smoothly zooms in toward the chartreuse route while the trail
follows it. Other trails keep flowing, then fade as the zoom tightens.
2. Destination: the route ends at one tile, directly under the reroute. As the trail
arrives, that tile lifts off the ground toward the camera: it scales up and brightens
from its tile blue to Blue 100, and the ground recedes and dims behind it.
3. Rebalancing: the arriving trail's impact tips the mark about 8 degrees and shifts it
slightly off-center in the direction it traveled. It returns with a real underdamped
spring (damping ratio about 0.5): two or three shrinking overshoots, settled in about
1,200ms, using the formula in the brief. 4. Settle: at the exact moment it comes to
rest, the mark turns Chartreuse 50 (`#C9FF00`) with a brief feathered chartreuse halo
that eases away. The chartreuse route fades as this happens, so there's still only one
chartreuse element. 5. Wordmark: about 200ms after the settle, the official wordmark
enters from the right with a short slide (about 60px) and a fade, smooth with no
bounce. Use the variant whose lettering is light (white or two-tone) and don't recolor
it. Check the downloaded brand assets for lockup spacing; if there's none, space it at
about half the mark's height and log that as an assumption. If the wordmark's
chartreuse (`#D4FE00`) sits next to the mark's `#C9FF00`, tell me. 6. Reduced motion:
add a state machine boolean input `reducedMotion`. When it's true, skip the zoom,
impact and spring, and fade to the final lockup. 7. Hold the final lockup until the
end. Log: 'Designer decision: the delivery's destination becomes the logo. Its arrival
causes the rebalance; the wordmark follows.' Show me three frames: the tile lifting,
the biggest tilt, and the final lockup."

**Decision (designer):** the delivery's destination becomes the logo. Its arrival
causes the rebalance; the wordmark follows.

**The sequence** (full version; frame numbers at 60 fps)

| Time | What happens |
| --- | --- |
| 9.0 s | T3 moves again and follows the chartreuse route (Milestone 3). |
| 9.2–10.67 s | Zoom: the camera pushes in to x1.6 while T3 follows the route. It eases in and out, and frames the destination tile left of centre, where the lockup's mark will sit. The long trails T4 and T6 keep moving, then fade out from 10.0 s as the zoom tightens. Every other trail has already left the frame. |
| 10.67 s (f640) | T3's head reaches the destination, on street 9 beside the tile's straight right edge. The ground tile is swapped for the official mark. They have the same geometry, so nothing jumps. The mark starts to lift. |
| 10.67–10.87 s | The rest of T3's light pours into the head, faster and faster, and is gone at 10.87 s. That is the impact. |
| 10.67–11.67 s | Lift: the mark grows from the tile's size to the lockup's (x1.32) and moves out to the lockup's mark slot. Its colour goes Blue 400 → Blue 100 (by 11.5 s). Behind it the ground recedes (camera x1.6 → x1.35) and the tiles dim to 30%. |
| 10.87–10.97 s | Impact: the mark tips 8° clockwise and shifts 16 px down, the way T3 was travelling (100 ms, ease out). |
| 10.97–12.17 s | Rebalancing spring: 8° → −1.53° → +0.25° → −0.04° → rest. |
| 12.17 s (f730) | Settle. The route finishes fading out (over 0.23 s), and the mark turns Chartreuse 50 (0.1 s). The halo flashes in over 67 ms, then spreads and fades over 1.1 s. |
| 12.37–12.97 s | The wordmark slides in 60 px from the right and fades in, ease out, no overshoot. |
| to 15 s | The final lockup holds. |

**What changed**

- **`art/nash-mark.rml`:** the official mark, still the path `rive svg` produced from
  `assets/nash-mark-chartreuse.svg`, unedited. It is now a component, so the scene can
  nest it. Two new timelines in it are scrubbed from the scene (`NestedRemapAnimation`,
  time 0–1):
  - **Tone:** Blue 400 → Blue 100 → Chartreuse 50, tokens only.
  - **Halo:** a feathered Chartreuse 50 stroke behind the fill. At 1 it is tight and
    bright (36 wide, feather 48, 85%); at 0 it is wide and gone (120 wide, feather 140).
- **`art/nash-wordmark.rml`** (new): `assets/nash-wordmark-two-tone.svg` converted by
  `rive svg`. Nothing is recoloured or redrawn. The file's own mark is hidden (see
  below), so only its white lettering shows.
- **`scene.rml`:**
  - **`Camera`:** a node around `Ground`, keyed for the zoom and the recede.
  - **`Tiles`:** a node around all the blocks, so the ground can dim without dimming the
    trails or the route.
  - **B4-2:** split from one block into its four tiles, so the destination tile
    (`0:6040`) can be hidden on its own. A render with the split was byte-identical to
    one without it.
  - **`Mark lift` > `Mark spring` > `Destination mark`:** the official mark, in screen
    space above the ground. `Mark lift` carries position and scale, `Mark spring`
    carries the spring's rotation and shift, pivoting on the mark's centre.
  - **`Wordmark`:** the lockup's lettering at scale 0.72, centred on the frame.
  - **T3 and the Nash route:** both now end at the destination, (3592.3, 1936.56).
    T3's path is 8886.69 units, down from 16381.7, so its window offsets were rescaled:
    the head reaches the same point at every frame as before. T3's gradient keys follow
    the light as it pours in.
  - **State machine:** a `reducedMotion` boolean input, and a second layer, `Ending`,
    that plays one of two new 15 s timelines alongside `Main`, in step:
    - `Ending (full)`: the sequence above.
    - `Ending (reduced motion)`: no zoom, impact, spring, halo or slide. The route
      fades out (10.67–11.07 s), then the final lockup fades in where it ends in the
      full version. The mark comes first, already Chartreuse 50 (11.07–11.87 s), then
      the wordmark (11.27–12.07 s).
  - **`Main`:** keeps the shared parts: T3's arrival, T4 and T6 fading, the tiles
    dimming. The route's opacity moved into the two endings, since each fades it at a
    different time.

**Decisions and reasons**

- **Where the delivery stops.** The tile has a road on each side and avenue 2 below
  it. T3 comes down street 9, so it stops beside the tile's straight right edge, at the
  point its head reaches at exactly 10.67 s at its usual speed. Speed and timing up to
  the arrival are unchanged. The route ends at the same point, and the stretch past
  the tile is gone.
- **How the arrival causes the rebalance.** A light streak can't stop dead, so its head
  holds and the rest of the light pours into it over 0.2 s, accelerating. The impact
  lands when the last of it arrives, 10.87 s, and the push goes the way the delivery
  was moving: down, on the mark's right side. So the mark tips clockwise and shifts
  down.
- **The official mark, at full quality.** The tile and `art/nash-mark.rml` are the same
  path, both converted from the official SVG by `rive svg`. That is why the swap at
  10.67 s doesn't show. Both are vector shapes, not images, so the mark stays crisp at
  any size: it is 293 px tall in the lockup.
- **The camera leads the lockup.** The zoom also pans, so the tile arrives where the
  lockup's mark will be. The lift then only grows the mark x1.32 and moves it 43 px
  outward, away from the frame's centre, as something rising toward a camera does.
  The wordmark has room to enter on the right. Without the pan, the mark would have to
  travel about 500 px sideways during the rebalance, and that would blur the read of
  the tilt.
- **The spring is the brief's formula, sampled.** x(t) = A e^(−ζωt) cos(ω_d t), with
  ζ = 0.5 and ζω = ln(200)/1.2 s. So ω = 8.83 rad/s, ω_d = 7.65 rad/s, the period is
  0.82 s, and the swing is under 0.5% of A at 1.2 s.
  - With ζ = 0.5, each overshoot is about 16% of the one before, so the result is two
    visible overshoots and a third too small to see: 8° → −1.53° → +0.25° → −0.04°.
  - The tilt and the shift share the one spring, as one body.
  - The formula starts at its peak, so a 100 ms tip-in (ease out) gets the mark there
    from rest.
  - It is keyed once per frame from a scratch calculator, and the values were pasted
    into the markup. Rive's own `elastic` interpolator is a decaying sine with a fixed
    decay rate, so it can't be set to a damping ratio of 0.5.
  - `inspect` warns `dense-keys` on these keys, and on T3's pour-in, which is also
    keyed per frame so its gradient can follow the light around four corners. Both are
    deliberate.
- **One chartreuse element, handed over.** The route used to be eaten by T3's head and
  gone by the end of the detour. For step 4 it now stays whole and lit under T3 until
  the settle, then fades out over the last 0.23 s. It reaches 0 at the exact frame the
  mark starts turning chartreuse (12.17 s), so the signal passes from the route to the
  mark. While the mark lifts it is Blue 100, not chartreuse.
- **Lockup spacing comes from the brand files, so no assumption was needed.** The four
  "wordmark" SVGs are full lockups on a 1920 x 1080 canvas: the official mark at the
  exact coordinates of `nash-mark-chartreuse.svg`, plus the lettering. The gap from the
  mark to the "n" is 135.3 units, 0.33 x the mark's height. The scene places the
  lettering so the file's own mark slot lands exactly on the settled mark, at scale
  0.72, with the whole lockup centred on the frame.
- **`#D4FE00` next to `#C9FF00` (designer asked to be told).** It would have happened:
  the two-tone file's mark is filled `#D4FE00`, in exactly the place where the scene's
  `#C9FF00` mark settles. That copy is hidden (opacity 0, kept as the alignment
  reference) and only the white lettering shows. The final frame contains `#C9FF00`
  and its anti-aliased edges only, and no `#D4FE00`. The colour question for Nash
  (Milestone 1) still stands.
- **Variant.** Two-tone: its lettering is white, so it reads on Blue 600 without
  recolouring. The white-lettering "aberration" file carries the Jolt's red, which is
  for exceptions only.
- **Reduced motion.**
  - `rive docs` marks state machine inputs as deprecated in favour of view model
    properties. The boolean input was used because it was asked for.
  - The ending is chosen when the machine starts, so a host should set `reducedMotion`
    before playback (for example from `prefers-reduced-motion` at load). Switching
    mid-play would restart the ending timeline out of step with `Main`.
  - Reduced motion skips the zoom, impact, spring, halo and slide. The rest of the
    piece (drift, trails, the Jolt) is unchanged, as asked.
- **Hold.** The lockup holds from 12.97 s to 15 s. The timelines still loop, as they
  have since Milestone 1, so the preview restarts after 15 s. All three timelines are
  900 frames, so they loop together.

**No overlaps (re-checked).** A scratch simulator read the routes and keys from
`scene.rml` and stepped the timeline every 2 frames from 1 s to 15 s.

- Bright parts come no closer than 161 px (T3 and T6, at 6.7 s, as in Milestone 3).
- No two trails share a stretch of road. T3 shares its road with the route, by design.
- The route stays at least 283 px from every other trail.
- After the arrival, T4 and T6 have faded out, and every other trail is parked
  offscreen. So only T3, the route and the mark are lit.

**Checks**

- `rive . --verify` clean: 0 errors. The 9 warnings are the deliberate per-frame
  `dense-keys` above.
- The 2.95 s frame is byte-identical to the Milestone 3 build. At 7.0 s no pixel
  differs by more than 8/255, from the rescaled T3 offsets.
- The reduced-motion path was rendered from a scratch copy with the input set to
  true. It fades to the same lockup, with no zoom and no tilt.

**Frames**

- `build/shots/m4-t11_17-tile-lifting.png`: the tile lifting, 11.17 s. It is Blue 100,
  most of the way up, and level at that instant as the spring swings through zero.
- `build/shots/m4-t10_97-biggest-tilt.png`: the biggest tilt, 8°, at 10.97 s.
- `build/shots/m4-t14_98-final-lockup.png`: the final lockup, 14.98 s.

---

## Render and README

**Prompt:** "Render the full animation as a 1920x1080 MP4 at 30fps: use rive . --screenshot
--advance to capture every frame, then assemble them with ffmpeg. Install ffmpeg with
Homebrew if it's missing. Save it as nash-rebalancing.mp4, and also make a 10-second GIF
preview for the README." Then: "Yes, add README."

**What changed**

- **`nash-rebalancing.mp4`:** 1920x1080, 30 fps, 450 frames, 15.0 s, H.264 (CRF 16), 3.1 MB.
- **`nash-rebalancing-preview.gif`:** 5–15 s of the piece, 800x450, 15 fps, 8.9 MB, loops.
- **`README.md`** (new): the idea, the Rebalancing spec as built, the sequence, the files,
  and the exact render commands. It embeds the GIF and links the MP4.
- **`rive.yaml`:** the README, MP4 and GIF are excluded, like the brief and this log.
- ffmpeg 9.1 was installed with Homebrew.

**Decisions and reasons**

- **One headless run, not 450.** The frames were captured with `rive . --commands`, which
  takes the same `advance` and `screenshot` steps as the `--advance`/`--screenshot` flags
  but builds and loads once. All 450 frames took about 50 s.
- **Exact frame times.** Each step is `advance 2` (two 60 fps frames, exactly 1/30 s), so
  no rounding builds up. Frame 0 is taken after `advance 0`: before any advance the state
  machine hasn't started, and the frame differs. The last frame is 14.967 s. The timelines
  loop at 15 s, so a 451st frame would show the start again.
- **The GIF covers 5–15 s.** Nothing but the ground is visible before 1.5 s, and the piece
  should end on the lockup. 5–15 s holds the flow, the exception, Nash's fix, Rebalancing
  and the hold.
- **GIF size.** 960 px at 15 fps came out at 12.4 MB. GitHub won't show images over 10 MB
  in comments, so it went to 800 px, 128 colours and Bayer dithering, at 8.9 MB. 15 fps
  was kept over 12 fps so the spring's overshoots stay readable.

**Checks**

- ffprobe: the MP4 is 1920x1080, 30/1, 450 frames, 15.000 s; the GIF is 150 frames, 10.000 s.
- Frames at 7.5 s, 9 s and 15 s were viewed from the capture, and frames from the GIF
  (the chartreuse route and the final lockup).
- The README's capture command was run with its relative paths. Its third frame is
  byte-identical to the one in the render.

---

## Handoff

**Project files**

| File | What it does |
| --- | --- |
| `rive.yaml` | Project config. `main: Main`; excludes `assets/`, the brief and this log from the build. |
| `scene.rml` | `Main` artboard (1920x1080, Blue 600): `Wordmark` and `Mark lift` (the lockup, screen space, on top), `Camera` > `Ground` (drift) > `Trails` (T1-T7) and `Tiles`; state machine (`reducedMotion` input, layers `Layer 1` and `Ending`); timelines `Main`, `Ending (full)`, `Ending (reduced motion)`, all 15 s. |
| `ground.rml` | `Tile` / `TileAccent` (official mark path, Blue 500 / 400) and `BlockA` / `BlockB` (the 2x2 mirror repeat, with the lower row spread down to open an avenue). |
| `art/nash-mark.rml` | The official mark converted by `rive svg`, a component since Milestone 4, with `Tone` (colour) and `Halo` timelines that the scene scrubs. |
| `art/nash-wordmark.rml` | The official two-tone lockup converted by `rive svg`; its own `#D4FE00` mark is hidden, so only the white lettering shows. |
| `assets/` | Supplied brand files (mark, four wordmark variants, reference photo). Untouched. |
| `build/shots/` | Review frames: `m1-*` ground, `m2-*` first trails, `m2b-*` long-exposure trails, `m2c-*` zigzag routes, `m2d-*` overhead city (streets, avenues, right-angle turns), `m2e-*` smooth gradient trails (7 s close-up of T3), `m3-*` the Jolt at 7.02 s and the chartreuse route mid-draw at 8.43 s, `m3b-*` the route fully drawn at 8.87 s, after the polish pass, `m4-*` current (tile lifting at 11.17 s, biggest tilt at 10.97 s, final lockup at 14.98 s). |
| `nash-motion-brief.md` | The brief. |
| `AGENTS.md`, `CLAUDE.md` | Rive CLI's notes for coding agents (from `rive create`). |
| `README.md` | Overview, the Rebalancing spec as built, and the render commands. Embeds the GIF. |
| `nash-rebalancing.mp4`, `nash-rebalancing-preview.gif` | The 15 s render (1920x1080, 30 fps) and the 10 s README preview (5–15 s). |

**Tools:** the Rive CLI is at `~/.rive/bin/rive` (not on PATH). `rive .` opens the live
preview; `rive . --verify` and `rive . --screenshot --advance=<t>` check the build.

**Current state.** Milestone 4, revised (destination, Rebalancing, lockup), is built
and awaiting review. The piece now runs the full 15 s. Milestone 4 replaces the
brief's Milestones 4–5; see its log entry for the sequence and the numbers.

- **Timing.** Seven trails enter between 1.5 s and 5.6 s: T1 1.5, T4 1.7, T6 2.4,
  T2 4.5, T5 5.1, T3 5.2, T7 5.6. Each trail has one timing track: the `offset` on the
  `TrimPath` inside its `GroupEffect` ("Tn window"). Its three strokes (road
  afterglow, glow, core) ride that window. Each stroke's gradient also has start/end
  keys, which must follow the head and tail.
  **If a trail's timing or route changes, its gradient keys (objects 0:3n10-3n12)
  must be recomputed too**, or the fade will slide off the trail.
- **Milestone 3 pieces.**
  - T3 stalls 7.0-9.0 s; its head stops are 0:3313-3315.
  - `Jolt` node (0:3900): red and blue copies 0:3910 / 0:3920.
  - Shuddering block B3-2 (0:4032).
  - `Nash route` (0:3800), drawn by trim 0:3802. Its opacity is keyed in the two
    Ending timelines, not in `Main`.
  - The timings are in the comment above the Milestone 3 keys at the end of the
    timeline.
- **Milestone 4 pieces.**
  - T3 and the route end at the destination, (3592.3, 1936.56), beside the B4-2
    accent tile. That tile is `Destination tile` (0:6040). T3 arrives at 10.67 s;
    its pour-in is the `start` keys on 0:3302.
  - `Camera` (0:6020) holds the zoom and the recede. `Tiles` (0:6030) holds the dim.
  - `Mark lift` (0:6010) holds position and scale. `Mark spring` (0:6011) holds the
    spring, keyed per frame. `Destination mark` (0:6012) nests `art/nash-mark.rml`,
    with `Tone` (0:6013) and `Halo` (0:6014) remaps.
  - `Wordmark` (0:6100) nests `art/nash-wordmark.rml`.
  - Lockup: scale 0.72, centred; the mark centre is at (496.8, 540).
  - State machine: input `reducedMotion` (0:6060); layer `Ending` (0:6061) picks
    `Ending (full)` (0:6070) or `Ending (reduced motion)` (0:6071) at start.
  - **A property may be keyed in only one timeline.** A timeline holds its first
    key's value before that key, so a property keyed in both `Main` and an Ending
    would be overridden by the Ending for the whole piece.
- **Routes.** Every route is straight runs on streets and avenues, joined by rounded
  right-angle turns. The grid formulas are in the comment at the top of `Trails` in
  `scene.rml`. T4 (bottom avenue) and T6 (top avenue) are the long, slow trails; they
  fade out 10.0–10.67 s.
- **Guarantees.**
  - No two trails overlap or share a stretch of road at the same time (re-checked
    for Milestone 4).
  - Nothing is visible before 1.5 s (polish pass; was 3 s).
  - One chartreuse element at a time: the route from 8.17 s until it fades out at
    12.17 s, then the mark (and its halo). The final lockup has only `#C9FF00`.
  - Trail cores are capped at Blue 100.
- **Still pending.**
  - Tile and road sizes (designer's decision 2).
  - The stretch goal (brief milestone 6, interactivity).
  - The `#D4FE00` vs `#C9FF00` question for Nash.

**Any route or timing change must be re-checked for overlaps.** It is easy to break
the no-overlap rule by eye, because the long trails hold their avenues for several
seconds. The check is simple: step the timeline and test each pair of trails, as in
revision 3 and Milestone 3.
