---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/library#249"
spec_version: "0.2"
---

# 0029. Openings of any size and place in a grid

## Summary

Adds an instance input `holes` to the grid of proposal 0001: a list of closed shapes in the plane of the wall, addressed in metres from the start of the surface. A hole cuts the panels it crosses and drops the members that lie inside it. A cell that lies wholly inside the holes becomes an empty cell as in proposal 0028. This is point 1 of library#249. Supports behind the panels and a grid inside one cell are left to other proposals.

## Motivation

A door opening of 0.9 x 2.1 m at 1.37 m from the end of a curtain wall has edges that are not on grid lines. `overrides` (0001 §5) can only merge cells, change a class or give a whole cell another object. Proposal 0028 allows a whole empty cell, but a cell id follows the line numbers of the layout: change the module and the opening moves. A place in metres does not move.

Example used below: a straight wall of 6 m, `module` 1.5 m, `storey_height` 3.3 m, `spandrel_height` 0.9 m, one storey, as in 0028. Lines at u = 0, 1.5, 3, 4.5, 6 m and v = 0, 0.9, 3.3 m: 8 cells (`c0.0` to `c3.1`) and 22 segments (12 horizontal of 1.5 m, 10 vertical: 5 lines x 2 rows of 0.9 and 2.4 m). Total member length 12 x 1.5 + 5 x 3.3 = 34.5 m.

## Design

All lengths are metres (decision 0005).

### 1. The input

`holes` is an input slot of type `holes`. Like `overrides` it belongs to the placed instance, never to a variant or type (spec §4.11). It is a list of `{id?, outline}`:

- `outline` is a list of three or more points `[u, v]`: u is the distance along the developed baseline from its start, v the height above `base`, the same frame as the grid of 0001 §2.
- The outline is a simple closed polygon (no crossing edges), in either direction. A polygon that is not simple is invalid.
- A hole must lie in one straight run of the baseline. The part of a hole that lies outside the surface (below `base`, above `top`, before the start or after the end of the run) is cut off; a hole with nothing left, or one that crosses a corner line of the baseline, is invalid.
- Holes may overlap or touch. The opening is their union.
- An invalid hole is kept, changes nothing and is returned in `unused_holes` (as `unused_overrides` in 0001 §5).

The grid takes `holes` as a new optional argument: `grid(surface, u, v, …, holes)`.

### 2. What a hole does

Open means the inside of the union of the holes. The edge of a hole is not open: something that lies along an edge is kept.

**Cells.** The grid lines and the cell ids do not change. Each cell gets:

- `open_area`: the area of the cell inside the opening, in m²;
- `pieces`: the cell without the opening, as a list of `{outline, voids}`. `outline` is a simple polygon, counter-clockwise seen from the front; `voids` is a list of simple polygons (holes strictly inside the piece, clockwise). A cell the opening does not touch has one piece, its `outline`, and no voids. A cell the opening splits into two parts has two pieces;
- `empty`: `true` when `pieces` is empty (the cell is wholly inside the opening). The field is the one of proposal 0028.

`outline`, `width`, `height` and the segments of the cell do not change. `panel_outline` is not changed either; a recipe that places one panel per piece uses `pieces` and insets each piece by the face widths of the members it meets, as 0001 §3 does for a rectangle (the edge of a hole has no member, so no inset there; see open question 1).

**Segments.** A segment is a piece of a grid line between two nodes. The part of it that lies in the opening is dropped:

- a segment wholly open is not placed: it stays in `segments` with `runs` empty;
- a segment partly open keeps its id and gets `runs`: the list of `{start, end, length}` of the parts that remain, from its start to its end. A segment the opening does not touch has one run, the whole segment;
- `length` and `path` of the segment do not change. The cut ends of a run have no cut to the frame (square ends; see open question 2).

`for_each` over `g.segments` places one member for each run. The spec gives the shorthand `runs(g)` (every run with its segment's data), so a recipe that does not read `runs` keeps working but would place a whole member through the opening.

### 3. With 0028 and 0001

- A cell that is `empty` because of a hole is empty for every recipe that skips empty cells. An edit `{cell: id, component: …}` on a cell that is wholly open is kept and returned in `unused_overrides`: the opening wins.
- Holes are applied after the `remove` edits that merge cells (0001 §5). A hole is read against the merged cells.
- Derived values that count panels (glazed area) use the area of the pieces; `open_area` is not a panel area.
- A hole is not a door. A door or window in an opening is another object placed by the recipe or the user, at the hole's place. The hole gives `id` back in the report so a recipe may use it.

### 4. Report

The grid reports `holes`: `[{id, area, cells}]`, where `area` is the area of the hole inside the surface and `cells` the ids of the cells with `open_area` > 0 because of it (a cell the hole only reaches along an edge is not listed).

## Drawbacks

- Cells and segments get a second level (`pieces`, `runs`). Recipes written before this proposal still run; they place a whole panel in a cut cell.
- Panels with voids and with L shapes need panel objects that take a polygon with voids, not four corners. 0001 §3's `panel` interface says "closed polygon", so it is allowed, but few objects use it.
- A hole is a polygon in v and u; a round hole needs arcs (0012), left out here (open question 3).

## Alternatives considered

- **Only whole cells, by id (0028).** Already proposed; moves when the module changes.
- **A cell edit with an offset in metres** (`{cell: "c1.0", hole: {…}}`). Still tied to the cell id and cannot cross cells. Holes in metres are the thing library#249 asks for.
- **Cut the grid so that hole edges become grid lines.** Changes the cell ids when a hole is added. Keeping the ids and cutting the geometry gives users their other edits back.

## Conformance tests

All values come from the geometry of the example above. No norm value is used. Areas in m².

1. **A door, off the grid.** `holes: [{outline: [[1.37, 0], [2.27, 0], [2.27, 2.1], [1.37, 2.1]]}]` (0.9 x 2.1 m, 1.37 m from the start). Expected:
   - `cells` still 8. Open areas: `c0.0` 0.13 x 0.9 = 0.117; `c1.0` 0.77 x 0.9 = 0.693; `c0.1` 0.13 x 1.2 = 0.156; `c1.1` 0.77 x 1.2 = 0.924. Sum 1.89 = 0.9 x 2.1. All other cells 0. No cell is empty.
   - Pieces: `c0.0` and `c1.0` one rectangle each, areas 1.233 and 0.657. `c0.1` and `c1.1` one L-shaped piece each with 6 corners, areas 3.444 and 2.676. 8 pieces, no voids; a recipe with one panel per piece places 8 panels.
   - Segments: 22 still listed. `v1.0` (u = 1.5, v 0 to 0.9) has no runs: it lies inside the opening. Shortened: `h1.0` (v = 0.9; run u 0 to 1.37, length 1.37), `h1.1` (run u 2.27 to 3, length 0.73), `v1.1` (u = 1.5; run v 2.1 to 3.3, length 1.2). `h0.0` and `h0.1` (v = 0) lie along the bottom edge of the hole and are kept whole. 21 segments with one run each. Total length of the runs 34.5 − (0.9 + 0.77 + 0.13 + 1.2) = 34.5 − 3.0 = 31.5 m.
   - `unused_holes` is empty. `holes[0].area` 1.89, `cells` `[c0.0, c1.0, c0.1, c1.1]`.
2. **A door that also cuts the border member at the floor.** Case 1 with the outline starting below the surface, `[[1.37, -0.1], [2.27, -0.1], [2.27, 2.1], [1.37, 2.1]]`. The part below `base` is cut off, so the open areas, pieces and `holes[0].area` (1.89) are those of case 1. Now the bottom edge of the opening is below the border line, so `h0.0` has the run u 0 to 1.37 and `h0.1` the run u 2.27 to 3. Total length of the runs 31.5 − (0.13 + 0.77) = 30.6 m.
3. **A hole that is a cell.** `[[1.5, 0.9], [3, 0.9], [3, 3.3], [1.5, 3.3]]`. Expected: `c1.1` has `empty: true`, `pieces` empty, `open_area` 3.6; the 7 other cells have `empty: false`; 7 panels placed. All 22 segments have one whole run: the members on the edge of the hole are kept. This is the same result as case 1 of 0028.
4. **A hole that splits a cell.** `[[0.5, 0.9], [1.0, 0.9], [1.0, 3.3], [0.5, 3.3]]`. Expected: `c0.1` has `open_area` 1.2 (0.5 x 2.4) and two pieces, `[0, 0.5] x [0.9, 3.3]` and `[1.0, 1.5] x [0.9, 3.3]`, each of area 1.2. Panels placed: 7 + 2 = 9. The 22 segments have one whole run each (`h1.0` and `h2.0` lie along the edges of the hole).
5. **A hole inside a cell.** The triangle `[[0.3, 1.2], [1.2, 1.2], [0.3, 3.0]]`. Expected: `c0.1` has one piece with the 4 cell corners as `outline` and one void (the triangle); `open_area` 0.5 x 0.9 x 1.8 = 0.81; piece area 3.6 − 0.81 = 2.79. 22 whole segments; 8 panels.
6. **Two holes that overlap.** Case 3's hole and `[[2.0, 1.0], [3.5, 1.0], [3.5, 2.0], [2.0, 2.0]]`. The union is read once: `c1.1` open area 3.6 (empty); `c2.1` (u 3 to 4.5) open area 0.5 x 1.0 = 0.5; 6 more cells whole. `holes[1].area` 1.5; `holes[1].cells` `[c1.1, c2.1]`. The segment `v2.1` (u = 3, v 0.9 to 3.3) has the run from 0.9 to 1.0 and the run from 2.0 to 3.3: two runs (the part from 1.0 to 2.0 is inside the second hole, which spans u 2.0 to 3.5). Segment `v2.1` total run length 0.1 + 1.3 = 1.4.
7. **Cut off and invalid.** `[[5, 2], [7, 2], [7, 3], [5, 3]]` reaches past the end of the run: kept as `[[5, 2], [6, 2], [6, 3], [5, 3]]`, `holes[0].area` 1.0. `[[7, 0], [8, 0], [8, 1]]` is wholly outside: in `unused_holes`, nothing changes. A bow tie `[[1, 1], [2, 2], [2, 1], [1, 2]]` is invalid: in `unused_holes`.
8. **A place that holds when the module changes.** The case 1 hole on a wall with `module` 1.2 (5 bays: lines at u = 0, 1.2, 2.4, 3.6, 4.8, 6). The hole still spans u 1.37 to 2.27, now inside column 1 (1.2 to 2.4). Expected: `c1.0` open area 0.9 x 0.9 = 0.81 and `c1.1` 0.9 x 1.2 = 1.08; every other cell 0; total 1.89. Vertical lines at u = 1.2 and 2.4 are outside the hole, so no vertical segment is cut. `h1.1` (v = 0.9, u 1.2 to 2.4) has two runs: u 1.2 to 1.37 (0.17) and 2.27 to 2.4 (0.13).
9. **An edit on an open cell.** Case 3's hole with `overrides: [{cell: "c1.1", component: "door"}]`: `c1.1` stays empty and the edit is in `unused_overrides`.

## Implementation notes (stage 2)

- `runs(g)` and `pieces(g)` are built in (the FEEL subset has no list filter or flatten over a nested list). The fixture `examples/grid/stick-wall` places its frames over `runs(g)` and its panels over `pieces(g)`; with no holes the result is the same as before.
- The fields of a run are `{start, end, path, length, from, to, trim_start, trim_end, start_cut_normal, end_cut_normal}`: `start`, `end` and `path` as for a segment, `from` and `to` the position on the line in the units of the hole outlines. A cut end has trim 0 and a square cut (open question 2 stays open). A piece has `{outline, voids, area, panel_outline, insets}`; an edge made by a hole has inset 0 (open question 1 stays open).
- Case 2 fixes how members read a hole: against the outline as drawn, not the part cut to the surface. So a hole that goes past the end of the wall also removes the border member there. Areas, pieces and `holes[].area` use the part inside the surface.
- `holes` lists the valid holes in the order given; the invalid ones are in `unused_holes`.
- A hole on a polygon surface (0014) is returned in `unused_holes` in this version.
- Open questions 3 to 5 stay open.

## Open questions

1. Should the pieces of a cell be inset from the edge of a hole by a width given by the object (a reveal or frame around the opening), or is that left to the object that fills the opening?
2. Should a member that ends at a hole be cut to a frame around the opening (like 0014 §3 for sloping edges), or stay square?
3. Round holes: after 0012 (arcs in inputs), should an outline allow arcs? Pieces would then have curved edges and `runs` would be exact only for lines.
4. Should a hole be allowed to cross a corner line of a baseline with several runs?
5. A member that lies along the edge of a hole is kept, so a door hole that starts at `base` leaves the border member through the doorway unless the outline starts below `base` (case 2). Is that the right default, or should an edge on a border line cut it?
