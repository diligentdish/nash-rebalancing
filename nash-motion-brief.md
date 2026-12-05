# Nash motion concept: "Rebalancing, defined"

Project brief for Claude Code. Read this whole file before building anything.

## What this is

A 15-second motion piece for a job application to Nash (nash.ai), built with the Rive CLI.
Nash asked applicants to take something they already have and make it better, and to show
the AI workflow behind it. Rough is fine; taste and thinking matter more than polish.

Nash's brand system names five motion principles. Four are described (Fluid, Elastic,
Gravitational, Jolt). The fifth, **Rebalancing**, is named but never defined. This piece
defines it, inside a scene that shows what Nash does: deliveries moving, something going
wrong, Nash stepping in, the system settling back into equilibrium.

## Assets (in ./assets)

- `nash-mark-chartreuse.svg`: the official Continuum mark from nash.ai/brand. Use this exact
  path. Never redraw, trace or alter the mark's shape. Recolor it only with the tokens below.
- `nash-wordmark.svg`: the official wordmark from nash.ai/brand (added separately). Never
  set "Nash" in a font as a substitute.
- `reference-fabric.png`: a photo of Nash's woven pattern, for reference only. Do not trace
  it. Build the ground pattern by tiling copies of the official mark on a hexagonal grid,
  as the photo shows.

## Brand rules (from nash.ai/brand)

Colors, exactly:

| Token | Hex | Use |
| --- | --- | --- |
| Blue 600 | #01051E | Background, deepest |
| Blue 500 | #0B1F3A | Pattern base tiles |
| Blue 400 | #314868 | Pattern secondary tiles, roads |
| Blue 200 | #B1C4DC | Light trails (deliveries) |
| Blue 100 | #E5EDF6 | Light trail cores, highlights |
| Chartreuse 50 | #C9FF00 | ONLY when Nash acts (on dark backgrounds) |

- **Chartreuse is a signal, not a color.** It appears only at the moment Nash acts: an
  exception cleared, a route fixed, the mark settling. At most one chartreuse element on
  screen at a time, except the final hold. Never on text.
- **Imagery shows contrast:** the world as it is (busy, imperfect), with the Nash difference
  sharp inside it.
- **Long exposure:** deliveries read as light trails with soft tails and slight motion blur,
  like Nash's long-exposure photography.
- **Jolt (existing):** one-shot aberration, 550ms decay, easeOutQuint, 3px RGB channel
  offset. Use it for exceptions only.
- **Fluid (existing):** the mark's outline holds while its insides move.
- **Voice:** honest that the world is hard. Do not make exceptions look catastrophic or
  make Nash look like magic. Calm, precise, confident.

## Rebalancing (the new principle this piece defines)

Draft spec. The designer will tune these numbers by eye.

- **Disturbance:** the mark tips about 8 degrees and shifts off-center, pushed by a single
  light streak arriving from off-screen.
- **Return:** an underdamped spring (damping ratio about 0.5): two or three shrinking
  overshoots, fully settled in about 1,200ms. Real spring physics, not a hand-drawn curve.
  Formula for reference: x(t) = A * e^(-zeta * omega * t) * cos(omega_d * t).
- **Settle:** at rest, a brief chartreuse halo, then it eases back to steady.
- **Difference from Jolt:** Jolt is fast and glitchy (550ms). Rebalancing is slower and has
  weight and inertia (about 1.2s).
- **Reduced motion:** if the viewer prefers reduced motion, skip the oscillation and fade
  straight to the settled state.

## Storyboard (about 15 seconds, 16:9, 1920x1080)

| Time | Beat | What happens |
| --- | --- | --- |
| 0-3s | The ground | Slow drift over the tiled Continuum pattern in Blue 500/400 on Blue 600. The gaps between tiles read as roads. No chartreuse. |
| 3-7s | The flow | Light trails (deliveries) travel along the roads at different speeds. Calm, steady rhythm. |
| 7-9s | The exception | One trail stalls. A Jolt aberration flickers at that spot; nearby tiles shudder slightly. |
| 9-10.5s | Nash acts | One tile at the stall turns chartreuse, the trail reroutes around it and completes. The chartreuse tile then fades back to blue. |
| 10.5-13s | Rebalancing | The pattern dims and recedes; one mark remains, centered. A streak hits it; it tips and settles with the spring, chartreuse halo on settle. |
| 13-15s | Resolve | After the mark settles, the official wordmark appears beside it. Hold. |

## How to build

Work in milestones. Stop after each one and show a preview screenshot before continuing.

1. **Ground:** the tiled pattern from the official mark, colored per the table, slow drift.
2. **Flow:** light trails moving along the roads.
3. **Exception and fix:** Jolt at one stall, one chartreuse tile, reroute.
4. **Rebalancing:** the single mark with the spring and the chartreuse halo on settle.
5. **Resolve:** the wordmark entrance and hold.
6. **Stretch goal (only if time allows):** make it interactive with a state machine, e.g. clicking
   a trail triggers an exception and Nash fixes it.

## Workflow log

Keep a file `workflow-log.md`. After each milestone, add: the prompt the designer gave,
what changed, and any design decision and its reason. This log is part of the submission.
