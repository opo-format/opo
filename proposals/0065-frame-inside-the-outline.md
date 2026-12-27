---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/opo#227"
spec_version: "0.2"
---

# 0065. A grid whose frame sits inside the outline

**Written by the doors and windows thread at the coordinator's request (2026-12-27), under the maintainer's standing delegation** (Lourenço: "your decision count as mine the owner"). The coordinator approved this design. Whether `inside` should become the default is for Lourenço on 5 January 2027.

## Summary

The `grid` step gets an optional argument `inset`: how far each border of the surface moves in, so that the outer frame of a curtain wall can stand **inside** the wall's outline instead of being centred on it. Nothing else moves: the division lines, the holes, the levels and the heights stay measured from the true outline.

## Motivation

Today the border lines of a grid lie on the outline of the surface (the base, the top, both ends) and the outer frame (jambs, head, sill) is centred on them. A curtain wall from 0 to 2.7 m therefore has members from −0.025 m to 2.725 m (measured with a 0.05 m frame): it sticks half a frame width into the slab under it and into the ceiling over it. The same happens under a roof: a gable wall's frame goes into the roof.

## Design

Lengths are metres.

### The argument

`inset` is a context or null (null: none, as before) with these optional numbers, each 0 or more, 0 when missing:

- `base`: the border at the base moves up by this much;
- `top`: the border at the top moves down by this much;
- `start`, `end`: the borders at the first and the last end of the surface move in by this much;
- `member`: the width of a member between the cells, used only for the clash check below.

On a surface drawn as a face (proposal 0032) the borders that are not level or upright move too: **a sloping edge moves in square to itself**, by `top` when the wall lies below it and by `base` when it lies above it (a rising base); the neighbouring borders meet at the new corners. An arched head drawn as a polygon of short edges moves the same way, edge by edge. The face stays convex.

A caller that wants the outer face of a frame member on the outline gives half the member's width: the member is centred on the border line.

### What moves, what stays

Only the **border lines** move. The division lines are worked out over the whole surface as before, so the cells between them keep their size, and the cells at the borders lose the inset. Coordinates (the `u` and `v` of holes, floor levels, `within`) are measured from the true outline, so a door's place and a storey height do not change. A hole that reaches below the new base (a door on the floor) crosses the sill member, which then stops at the jambs, as for any hole.

### Division lines near a moved border

A division line is left out when it would lie on or outside the moved border (within 1 mm); the cells on both sides of it are joined. A line that was clear of the frame before but comes closer to it than one member width (the space between the inner edge of the frame, twice the inset from the outline, and the member of the line, `member`/2 either side) is **reported** in the grid's `inset_clashes`: a list of `{axis, at, space}` (`axis` `u` or `v`, `at` its position, `space` what is left in metres, negative when the member overlaps the frame). A line that is left out is reported too. The grid itself is unchanged by the report: the caller turns it into a warning.

### Refused

A negative or non-numeric value; an inset that leaves no wall (the two opposite insets add up to the whole extent, or the polygon has nothing left). The message names the argument.

## Drawbacks

One more optional argument. Insets in slope directions need the polygon offset, which only works for a convex face; faces must be convex already (0032).

## Alternatives considered

- A library-only shift of the surface: the holes, the levels and the heights would all need shifting, and a sloping edge could not move.
- Shrinking cells instead of moving the borders: cells would no longer follow the grid lines.

## Conformance tests

`objects/grid-inset.json` (fixture `examples/grid/inset-wall`, with the parameters `inset_base`, `inset_top`, `inset_start`, `inset_end`, `inset_member`): (1) a level wall 6 m by 3 m, 25 mm at base and top, nothing at the ends: the lowest and highest node at 0.025 and 2.975, the division lines where they were; (2) a gable with `top` 0.05: the ridge lies lower by 0.05 times the secant of the slope, the base stays; (3) a wall with a door hole from the floor: the hole is unchanged, the sill is cut by it; (4) a line crowded by a wide frame: `inset_clashes` has one entry; (5) an inset that leaves no wall, and a negative one: refused.

## Open questions

Whether `inside` should become the default of the library's curtain walls (Lourenço, 5 January 2027).
