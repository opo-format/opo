---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/library#152"
spec_version: "0.2"
---

# 0019. The engine reads the wall top line

## Summary

A wall may have a **top line**: points along its path, each with a height, joined by straight lines. The library's `IfcWall` has it as `top_line` since `library#175`; it computes side area, volume and highest point from it. The engine that joins walls and cuts openings still reads one height (`top`). This proposal makes the top line part of the wall contract the engine reads, so joins and openings follow it, and an opening that reaches past the top line is cut off there with a check.

## Motivation

Gable walls, walls under a sloping roof and walls under a stair need a top that slopes or steps. The quantities are done, but a join between a gable wall and a flat wall, and an opening in a gable wall, are still made for a flat top at `top`. Test from the issue, a wall 6 m long with the default layers (0.23 m thick):

| Top | Side area | Volume |
|---|---|---|
| Flat at 3 m | 18 m² | 4.14 m³ |
| Gable: 3 m at both ends, 4.5 m in the middle | 22.5 m² | 5.175 m³ |
| The gable with an opening of 1 × 2.1 m | 20.4 m² | 4.692 m³ |
| Stepped: 2 m each at 3, 3.5 and 4 m | 21 m² | 4.83 m³ |
| Sloped 3.2 to 3.8 m over the first 3 m, then 2.7 m | 18.6 m² | 4.278 m³ |

The gable with an opening is the case the engine cannot yet do.

## Design

All lengths are metres (decision 0005).

### 1. The value

`top_line` is an optional list of points `[distance, height]` of a wall:

- `distance` is measured along the path from its start, `height` from the wall's base;
- distances do not decrease; two points at one distance make a step;
- the first point is at 0 and the last at the length of the path (a check says if not);
- between points the line is straight. Beyond the first and last point it continues level, so a join may look past the end of the path;
- it is for walls whose path is straight (one segment) in this proposal. A bent or curved path is a check warning and the wall keeps its flat `top`.

Without `top_line` the wall's top is the flat `top`, as today.

### 2. What the engine does with it

- **Shape.** The wall's 3D shape is its plan shape (after joins) under the top line, over `bottom`. All layers end at the line, as the one solid does (decision 0028).
- **Joins.** Walls still join only where they share height. With a top line, "share height" is decided at each distance along the wall: two walls join over the part of the joint where both have a top above the base. The joined piece of a wall is its plan shape under its own top line, so a wall that rises above its neighbour is not cut by it up there (as now for flat tops).
- **Openings.** An opening is cut from the wall's shape as now. If its head is above the top line at any point of its width, the opening is cut off there and a check says so. The void stays as drawn.
- **Quantities.** Side area, volume and highest point are those of the true shape; the engine's values equal the library's formulas for a wall without openings or joins.
- **Plans and sections.** A plan cut at *z* shows the wall only where its top line is above *z*.

### 3. Where it lives

The value is part of the wall archetype (`spec/objects/archetypes.md`, "wall") as the optional elevation outline named there. The engine reads it by the name `top_line`, as it reads `path`, `bottom` and `top`.

## Drawbacks

- The 3D piece of a joined wall is no longer a plain prism; viewers must take the engine's mesh.
- Only straight paths in the first version.

## Alternatives considered

- **A `profile` polygon in elevation** (also in the archetype text). More general, but harder to join and to ask for the highest point. The top line is what the issue needs first.
- **Let the application hand the engine a height per wall end.** Cannot make a gable.

## Conformance tests

Fixture family `wall-top-line`, each value to 1e-9:

1. The five rows of the table above, for a wall alone: side area and volume.
2. The gable with an opening of 1 × 2.1 m whose head lies under the line everywhere: 20.4 m² and 4.692 m³.
3. An opening of 2 m wide and 3.2 m high at the start of the gable, where the line rises from 3 m and passes 3.2 m at 0.4 m along: its head is above the line over the first 0.4 m, so the opening is cut off at the line there and a note says so. (The gable's line never falls under 2 m, so the first wording could not happen; changed with the maintainer's approval, 2026-12-21.)
4. Each sloping edge of the gable is 3.354102 m long (the top face's length is 3.354102 × 0.23 in area).
5. An L: a wall 4 m long with a flat top at 3 m meets, with a mitre at its end, a wall 4 m long, 0.2 m thick, with one layer, whose top line runs from 3 m at the corner to 4 m at the far end. Volume of the second wall: 0.2 × (3 + 4) / 2 × 4 = 2.8 m³ (the corner end is level at 3 m, and the mitre takes and gives the same).
6. Two walls of different top lines in a T: the meeting wall is not cut above the other's top. A wall 6 m long and 0.2 m thick, one layer, with a line that steps from 2 m to 4 m at 3 m along, and a meeting wall 0.2 m thick, flat at 4 m, from (1.5, 3) to the axis of the first at (1.5, 0): the first stays whole (3.6 m³); the meeting wall is cut at the face (y = 0.1) up to 2 m and runs on to the axis above it: 0.2 × (2.9 × 2 + 3 × 2) = 2.36 m³.
7. A bent path with a top line: warning, flat top.

## Open questions

1. **Bent paths.** Recommendation: a later proposal, with the top line measured along the path length.
2. **Bottom line and a top cut by a face** (issue parts 2 and 3). Recommendation: later; the bottom line mirrors this one.
3. **`Height` quantity.** Recommendation: the highest point, as the library does.
