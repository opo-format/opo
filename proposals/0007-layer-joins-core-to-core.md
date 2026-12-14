---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/opo-rs#79"
spec_version: "0.2"
---

# 0007. Layer joins: core to core

## Summary

Walls join layer group by layer group, not as whole blocks. At a corner, outer faces meet outer faces and cores meet cores. At a T, the meeting wall's core runs on to the other wall's core. At a crossing, only the first wall's core runs through. A wall's 3D solid is the union of its joined layers, so the 3D corner and the plan agree. This completes what decision 0026 promised and proposal 0006 left for later.

## Motivation

Curva and Curva Lite found four problems with proposal 0006 (opo-format/opo-rs#67 and #79), using a wall of 10 mm finish, 100 mm core and 10 mm finish:

- At a T, the meeting wall's core stops at the other wall's face, and the other wall's finish runs on between the two cores. On site, and in Revit and VisualARQ, the block of the meeting wall is bonded into the other wall's block, and the plaster stops.
- At a crossing, the first wall runs through with all its layers, finishes included.
- At a corner of a 300 mm and a 100 mm wall, the mitre goes through the corner of the centre lines, so the thicker wall sticks out past the thinner one.
- The 3D solid is mitred on one line while the plan's layers follow their own, so they disagree.

## Design

### Zones

Each wall has three zones across its thickness: its front finish, its core and its back finish. The core is the run of layers whose function is `structure`. A wall without one is all core. A finish zone may be empty.

### L join (two path ends meet)

Going from the outside of the corner to the inside, the two walls' zone boundaries are paired: outer face with outer face, outer core face with outer core face, inner core face with inner core face, inner face with inner face. Each pair of lines crosses at one point. Each zone of one wall meets the same zone of the other on the line through the crossing points of its two boundaries.

- Walls of one thickness and build-up: all these lines are the mitre of proposal 0006.
- Walls of two thicknesses: the outer faces meet, and the inner faces meet.
- A zone that one wall lacks: the other wall's zone wraps round to its face.
- Walls in line (end to end and straight): they meet square across.

### T join (a path end meets another wall's path away from its ends)

- The meeting wall's core runs on to the near face of the other wall's core.
- Its finishes stop at the other wall's face.
- The other wall's finish on that side is interrupted where the core arrives. Its core and its far finish run on.

### Crossing (two paths cross inside both)

- The wall placed first keeps its core whole.
- The other wall's core runs to it and stops at its core faces, cutting the first wall's finishes.
- In each of the four corners of the crossing, the two walls' finishes meet on the line through the crossing of their faces and the crossing of their core faces.

### Other overlaps

Unchanged from proposal 0006: the wall placed first runs through.

### Result

For each wall: each layer's area after the joins, and its plan shape, which is the union of its layers. The wall's 3D solid is its plan shape extruded from its base to its top. Joins only change walls near where they meet, and only over the height the walls share.

## Drawbacks

- Three or more walls meeting at one point are joined in pairs, which can give small odd shapes in sharp corners.
- Finishes of different materials meeting at a corner keep a line between them, as before.

## Alternatives considered

- **Keep proposal 0006.** Corners stay simple but disagree with how walls are built and drawn in Revit and VisualARQ, and Curva Lite has to work around them.
- **Join layer by layer** (each layer with its matching layer). More exact for build-ups with many layers, but the layers of two wall types rarely match. Grouping into finish, core and finish covers the common cases and can be refined later.
- **Priorities between wall types** (Revit's layer functions 1 to 5). More control, more to learn. Left for later if needed.

## Conformance tests

With walls of 10 mm finish, 100 mm core and 10 mm finish on their centre lines:

- T of (0,0)–(1,0) and (0.5,0)–(0.5,1): the meeting core reaches y = 0.05, its finishes y = 0.06; the through wall's front finish is in two pieces, 0.9 m long in all.
- Crossing of (0,0)–(1,0), first, and (0.5,−0.5)–(0.5,0.5): the first core is one piece, the second core two; each wall's finishes are in two pieces on each side; no overlaps.
- L of a 0.3 m wall (0,0)–(1,0) and a 0.1 m wall (1,0)–(1,1): the walls reach x = 1.05 and y = −0.15; no gap and no overlap.
- L of two such three-zone walls: cores reach the cores' corner, outer finishes the outer corner.
- In every case, a wall's shape is the union of its layers.

## Open questions

- Should a project be able to choose butt joins instead of mitres at L corners? (Still open from proposal 0006.)
