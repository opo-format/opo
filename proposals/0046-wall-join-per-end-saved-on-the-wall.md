---
stage: 1          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/library#275"
spec_version: "0.2"
---

# 0046. How a wall meets another is saved on the wall, per end

## Summary

A wall gets two optional values, `join_start` and `join_end`: how the wall meets the wall it touches at that end of its path. Each is `automatic` (the default), `none`, `mitre` or `butt`. They are the kinds of proposal 0009 stored on the wall, so a file carries them. The engine reads them as overrides on that wall end; an override that the application passes in the call still wins. A `butt` on a wall end means this wall stops at the other wall, which runs through. The second half of library#275, the wrapping of a finish layer, is already proposal 0010 (`wrap` on a layer) and needs nothing new.

## Motivation

Curva follows VisualARQ: where two walls meet, the wall styles decide, and the user can change each end. Proposal 0009 gave the engine the choice as an input of the call and left open (its question 3) whether the choice should also be saved in the wall's values. Curva now needs that: the choice belongs to one wall end, so it must be saved with the wall and travel in the file, or every application must keep its own list.

Library#275 asks for two things:

1. `join_start` and `join_end`, each `mitre` or `butt`. Not yet in the library: this proposal.
2. `wrap` per finish layer, `none`, `openings`, `ends` or `both`. Already there: proposal 0010 gives each entry of `layers` an optional `wrap` with exactly these four values (default `none`, today's result), and the engine reads it (opo-rs, `wrap.rs`). Nothing to add. The library will say so in its issue.

The worked corner of the issue (two 0.23 m walls of 15, 200 and 15 mm, meeting at (0, 0), A along +x to (5, 0), B along +y to (0, 4)) fits proposal 0009. Its numbers are repeated below, with the layer by layer result that 0009 gives.

## Design

All lengths are metres (decision 0005).

### The values

The wall class templates (archetype `wall`) get two parameters, both optional:

| Name | Type | Default |
|---|---|---|
| `join_start` | choice: `automatic`, `none`, `mitre`, `butt` | `automatic` |
| `join_end` | choice: `automatic`, `none`, `mitre`, `butt` | `automatic` |

`join_start` governs the meeting at the first point of the wall's path, `join_end` at the last. A wall with both `automatic` is exactly the wall of today. A value on an end that meets nothing is ignored (as an override is in 0009).

### What the engine does with them

The engine takes each wall's `join_start` and `join_end` that are not `automatic` as a `JoinOverride` (proposal 0009) on that wall end. Overrides passed in the call are applied after them and replace them for the same wall end, so an application can still decide for itself.

Which wall runs through at a butt follows the wall that says `butt`:

- If the end of one wall says `butt` and the end of the wall it meets says nothing (or `automatic`), the wall that says `butt` is the one that stops. The other runs through. The order of the list does not matter.
- If both ends say `butt`, the wall placed first in the list runs through (proposal 0009).
- If the two ends say different kinds (for example `mitre` and `butt`), the wall placed first in the list decides, as in proposal 0009.
- A `butt` on a wall that meets another at a T, where the meeting wall is the only one with an end there, is the T of proposal 0007, as in 0009.

`mitre` and `butt` are otherwise as in proposal 0009: layer group by layer group, with a core, an outer and an inner finish.

### Worked corner (both walls 230 mm: 15 plaster, 200 block, 15 plaster)

Zones are counted from the outside of the corner. Plan areas in m², from the geometry (to be confirmed by the engine when the fixtures are written).

- **Mitre** at the corner. Each layer meets the layer of the same kind on a 45° line. The outer corner of the plaster is the point (−0.115, −0.115), the outer corner of the block core (−0.1, −0.1) and the inner corner of the core (0.1, 0.1). A: outer finish 0.0766125, core 1.0, inner finish 0.0733875, together 1.15. B: outer finish 0.0616125 (4.1075 × 0.015), core 0.8 (4.0 × 0.2), inner finish 0.0583875 (3.8925 × 0.015), together 0.92. No two layers share area.
- **Butt**, wall A through, B says `join_start: butt`. A's outer finish runs to x = −0.115 (5.115 × 0.015 = 0.076725), its core to x = −0.1 (5.1 × 0.2 = 1.02), its inner finish to x = 0.1 (4.9 × 0.015 = 0.0735): together 1.170225. B's outer finish starts at y = −0.1 (4.1 × 0.015 = 0.0615), its core at y = 0.1 (3.9 × 0.2 = 0.78), its inner finish at y = 0.115 (3.885 × 0.015 = 0.058275): together 0.899775. The two walls together are 2.07 m², as for the mitre; the outer corner of the plan outline is the same point (−0.115, −0.115) in both cases.

The issue describes the butt as "wall A covers x from −0.115 to 5 across its full thickness". That is the picture for a wall of one block. With layers, proposal 0009 stops each layer of A on the face of the layer of B that matches it, so A's core ends at −0.1, not −0.115 (open question 2).

### Wrapping per layer

No change. A finish layer that should turn into the reveal of an opening or round a wall's free end sets `wrap` in its entry of `layers` (proposal 0010). The library's wall objects keep the default `none`.

### Where it changes the files

- Library: the wall archetype template adds the two parameters, in a group "Joins"; the wall objects inherit them. Library only, plus the engine reading them.
- opo-rs: when it builds a scene (`build_scene_with_joins`), it reads the two values of each wall and turns them into overrides before the application's.
- The spec's wall chapter says in one paragraph what the two values mean.
- No schema change: they are ordinary `choice` parameters.

## Drawbacks

- The same fact (how two walls meet) can be stored on both walls and disagree; the rule above settles it, but a user can still end up with a mitre on one wall and a butt on the other.
- Two more parameters on every wall.
- Moving a wall end away from a corner leaves a stale value; it is ignored and harmless.

## Alternatives considered

- **Only the engine input of 0009.** Works, but the application keeps the choices with its own data and a file loses them. This is what Curva wants to stop.
- **One value per wall, not per end.** Too coarse (0009 reasoned the same way).
- **Store the join on the meeting, not on the walls.** The file has no object for a meeting; it would be a new kind of record.
- **Fixed rule of VisualARQ: mitre for the same wall style, butt for different styles.** The application can still compute that and write the values; keeping the engine free of wall-style rules is the reason for 0009's `automatic`.

## Conformance tests

New object-level and scene fixtures, walls A and B as above.

1. `join_start: mitre` on B, `automatic` on A: the layer areas of the mitre above, to 1e-9 m².
2. `join_start: butt` on B: the layer areas of the butt above, A running through; the same when A is listed second.
3. `join_start: butt` on A and `join_start: automatic` on B with A listed first: B runs through and A stops (mirror result).
4. Both ends `butt`: the wall listed first runs through.
5. `mitre` on one wall and `butt` on the other: the wall listed first decides.
6. An override in the call replaces the value on the wall for the same end.
7. A value on an end that meets nothing changes nothing.
8. A wall with both values `automatic` gives the same result as a wall without them.

## Open questions

1. **Names.** `join_start` and `join_end`, as in the issue. Recommendation: keep.
2. **Butt, full thickness or zone by zone?** Recommendation: zone by zone, as proposal 0009; the issue's numbers hold for a wall of one layer.
3. **Which wall runs through when only one end says `butt`.** Recommendation: the wall that says `butt` stops (this proposal). The alternative is list order only.
4. **Should the library's wall objects set `wrap` on their finish layers by default?** Recommendation: no, the default stays `none` ("today's result"); the user chooses.
