---
stage: 1          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/opo#67"
spec_version: "0.2"
---

# 0014. Curtain walls that lean, or have an outline that is not a rectangle

## Summary

Extends proposal 0001 so that a grid can be laid over any flat polygon, upright or leaning, and not only over a rectangle. The cells at the edge are cut to the polygon and may have three, five or more corners. Members that end at a sloping edge are cut to the frame there. Panels take any number of corners. A baseline surface gets a `lean` angle, so a leaning curtain wall needs no hand-made face.

## Motivation

Proposal 0001 says a `surface` can be a flat closed polygon (`face`) and then limits faces to rectangles ("Limits of the candidate"). The library's `curtain-wall-stick` reads only `baseline`, `base` and `top`, so it is always upright with a level top. Glazed gables, glass under a sloping roof and leaning fronts need more (opo-format/opo#67, found while building Curva Lite).

Related issues: opo-format/library#140 (cells and corners of upright curtain walls) and #65 (curved ones). This proposal does not cover curved surfaces or diagonal grid lines (both left to later proposals by 0001).

Examples used below:

- **A gable.** Upright, 6 m wide, 3 m high at the sides and 4.5 m in the middle. Corners (0,0), (6,0), (6,3), (3,4.5), (0,3) in the plane of the wall (x along the wall, y up).
- **A leaning front.** A baseline of 6 m, 3 m high measured upright, leaning 10° outwards.

## Design

All lengths are metres, angles degrees (decision 0005). The grid still produces no geometry: the members and panels are placed by `for_each` and `instance` over its lists, as in 0001 §2. Everything in 0001 applies unless said here.

### 1. The surface

A `surface` is one of:

- `{baseline, base, top, [lean]}`: as in 0001, with a new optional `lean` (degrees, default 0). `lean` tilts the surface about its base line: positive leans towards the front (the +normal side, the right of the baseline direction), negative leans back. `base` and `top` stay vertical heights; the surface is longer on the slope by 1 / cos(`lean`). `lean` must be in (−80, 80). In this proposal `lean` is allowed only when the baseline is one straight segment (see open question 2).
- `{face}`: a flat closed polygon in 3D, with three or more corners, counter-clockwise seen from the front. Planar within 1e-6 m, not self-intersecting. **Slice 1: convex** (see open question 1). A leaning rectangle is a face with four corners.

A `baseline` surface with `lean` is the same surface as the face of its four corners. Both forms give the same grid.

**The surface frame.** To lay the grid on a face the engine needs u and v:

- If the face is not horizontal: u is the horizontal direction in the plane of the face, taken so that the normal, u and v are right-handed with the normal facing the front; v is the steepest direction up the plane (square to u, in the plane).
- If the face is horizontal (a flat roof light): u is the direction of the first edge, and v is square to it in the plane.

The origin is the lower left corner of the face's bounding box in (u, v), so u = 0 and v = 0 are the left and lower limits of the polygon. Pattern origins in `u` and `v` count from there. For a baseline surface it is the start of the baseline at `base`, as before.

### 2. The grid over a polygon

`grid(surface, u, v, …)` is unchanged in form. The `u` layout runs over the width of the polygon (its extent in u) and the `v` layout over its height (its extent in v). The grid lines run over the whole extent and are then cut to the polygon. `within` break points in v are heights (levels); on a leaning surface the engine turns each height *h* into the slope distance *h* / cos(`lean`), so levels stay where the floors are.

**Result.** The lists of 0001 §2, with these changes:

- `cells`: each cell is a grid rectangle cut by the polygon, so it is a convex polygon with 3 or more corners. `outline` holds all its corners (counter-clockwise from the front, no repeated points) and `corners` is their number. `width` and `height` are the extent of the cell in its own frame (u and v), as for rectangles; a new `area` is the area of the polygon. A cell that is cut into two pieces cannot happen on a convex face. A cell with an area below 1e-9 m² is not made (a transom exactly on a vertex does not give a sliver).
- `segments`: a segment is a piece of a grid line between two nodes, cut to the polygon, as before. The edges of the polygon that do not lie on a grid line are segments too, of class `boundary`. They are split at the nodes where grid lines meet them. Their ids are `e{k}.{i}`: the *i*th piece (from 0, from the edge's start) of polygon edge *k* (from 0, in corner order). Pieces of an edge that lies on a grid line keep the usual ids (`h…`, `v…`), and polygon vertices that are not at a line crossing are nodes with ids `nc{k}`.
- `edges` (new): the polygon's edges in order: `{index, start, end, length, segments}`, where `segments` lists the ids of its pieces. The length of a sloping edge is the length of the whole edge, not of a piece.
- `lines` (new): the grid lines: `{direction, index, at, cls, length}`, where `length` is the total length of the line inside the polygon (a mullion line of the gable at x = 1.5 is 3.75 m).
- Each segment gets `start_cut_normal` and `end_cut_normal` (see §3).

**Classes.** Defaults as in 0001, with `"boundary"` on every polygon edge, and `"corner"` on the corner lines of a baseline. A cell's class works as before.

### 3. Members that end at a sloping edge

A continuous segment (a mullion in `u_continuous`) that runs into a boundary edge ends at the inside face of the boundary member. The grid gives the frame:

- `trim_start` / `trim_end`: how far to stop short of the node, measured along the member, to reach that face. For a boundary member of face width *w* meeting at an angle θ between the member's direction and the normal of the edge in the plane of the surface: `trim` = (*w* / 2) / cos θ. For θ = 0 this is the half width of 0001. (`trim` can be negative, as in 0001, where a member runs on past the border.)
- `start_cut_normal` / `end_cut_normal` (new, vectors): the normal of the plane in which the member's end is to be cut, pointing out of the member, in the same space as `path`. It is the plane through the inside face of the boundary member, containing the surface normal. For an end that meets the boundary at a right angle this equals the direction of the member, and the cut is square. The frame object applies it as `plane` end cut (proposal 0008).

Where a member meets **two sloping edges at one node** (a ridge, where the two boundary members are mitred) no single plane is the inside face of both. The member is then cut square (the end plane square to its direction) and stops short by the largest *t* for which both of its corners clear the inside face of both boundary members: for each sloping edge with normal **n** (in the plane of the surface), *t* = (*w* / 2 + *h* · |**a** · **n**|) / (**o** · **n**), where *w* is the face width of the boundary member, *h* half the face width of the member that ends, **o** the direction of that member out of the node and **a** the direction across it in the plane of the surface; *t* is the largest over the edges. (Before, *t* = *w* / 2, which left the corners of the member inside the boundary members; found in opo-rs#395.) A gable of 26.565 degrees with 0.05 m members: *t* = (0.025 + 0.025 · 0.4472136) / 0.8944272 = 0.04045085 m.

Where two boundary members meet at a corner of the polygon, each is cut by the plane through the corner whose normal bisects the two edge directions (a mitre, proposal 0008), so the frame closes at any angle. At a right angle this is the square corner of 0001.

This part depends on proposal 0008 (plane end cuts). Without it, a frame ends square and overlaps or leaves a gap at a sloping edge; the grid still returns the numbers. See open question 5.

### 4. Panels with any number of corners

The `panel` interface of 0001 takes `outline`, a closed polygon on the cell's plane. This proposal makes that a polygon of any number of corners (three or more), and `insets` one value per edge of the outline, in the outline's order, instead of four. Each inset is half the face width of the member along that edge (§3, 0001 §3), so the panel's `panel_outline` is the cell's outline moved inwards edge by edge, the corners being the intersections of the moved edges.

A new input slot type `polygon` (closed, planar, three or more corners, convex) replaces `points` with `count: 4` for panels. An object that still declares four `points` keeps working for cells with four corners. A cell with another number of corners given to such an object is an error that names the cell.

The `curtain-wall-panel` object then:

- works out its `width` and `height` from the extent of the polygon in its own frame (x along the cell's `x_axis`), as the cell does. For four corners that form a rectangle or parallelogram the result equals what it gives now;
- builds its glass, spandrel and insulation as extrusions of the polygon (inset by its own edge gaps), and reports `corners` and `area`.

### 5. `curtain-wall-stick` on a face

`curtain-wall-stick` accepts a `surface` of either form of §1, so it can be upright or leaning, with a level or sloping top. It passes the face's cells to its panel class map and the segments to its frame class map as 0001 describes. A leaning baseline surface gives the same result as the equal face. Its parameters (module, spandrel height, frame and panel classes) are unchanged.

### 6. IFC export

As in 0001 §6: `IfcCurtainWall` with its members and panels. A panel with any number of corners is an `IfcPlate` (CURTAIN_PANEL) with an `IfcExtrudedAreaSolid` over an `IfcArbitraryClosedProfileDef` (its polygon). Cut members are boolean results (`IfcBooleanClippingResult` with an `IfcHalfSpaceSolid`) or extrusions with a sloped end, as in 0008.

## Drawbacks

- The grid result grows (`edges`, `lines`, `corners`, cut normals). Every implementation must clip rectangles to a polygon exactly and offset a polygon edge by edge.
- Cell ids by row and column stay, but the edge pieces get a second id scheme (`e{k}.{i}`), and ids on a sloping edge change when a grid line is added.
- Panel objects written for four corners need a small change to accept other counts.
- A leaning wall with several baseline segments is not covered in slice 1.

## Alternatives considered

- **Only allow leaning rectangles** (the fourth item in the issue). Cheaper, but the gable, the commonest case, would still be impossible. A leaning rectangle is still the first thing to implement and test, since it needs no new cell shape.
- **A new operation for sloping grids.** Rejected: it is `grid` on a different surface; a second operation would repeat the layout and ids.
- **Cut every cell to a rectangle by a stepped edge.** Rejected: it gives wrong areas and visible steps in the glass.
- **Let each application cut cells to the polygon.** Rejected for the same reason as in 0026: the numbers (cell areas, member lengths) must be the same everywhere.

## Conformance tests

New cases for `grid-stick-wall.json`, with fixture panels and members that are boxes. Tolerance 1e-6 for lengths and areas.

**Gable** (upright, corners (0,0), (6,0), (6,3), (3,4.5), (0,3); `u`: columns of 1.5 m, `v`: one bay, no transoms):

| | Expected |
|---|---|
| Area of the face and of all cells together | 22.5 m² |
| Lengths of the five lines of mullions (`lines`, direction v) | 3, 3.75, 4.5, 3.75, 3 m |
| Length of each sloping edge (`edges`) | 3.354102 m |
| Cells | 4, each with `corners` = 4 |

- The same with one transom at 3 m: the two outer cells above it have `corners` = 3 (area 0.5625 m² each: ½ × 1.5 × 0.75); the two inner cells above have 4; cell areas still add up to 22.5 m².
- A transom exactly at 4.5 m (through the apex): no sliver cell.
- A mullion that meets a sloping edge with a boundary member 0.05 m wide: `trim_end` = 0.025 / cos(26.565°) = 0.027951 m, and `end_cut_normal` is square to the edge in the plane of the surface (pointing up and outwards from the mullion).
- At the apex, the two boundary members are cut by the vertical plane x = 3 (normal (1, 0, 0) for the left member, (−1, 0, 0) for the right), the bisector plane of the symmetric gable.
- A convex face of five corners with no horizontal or vertical edge (a sloping trapezoid roof light): cell areas add up to the face area.

**Leaning** (baseline 6 m, 3 m high upright, `lean` 10° outwards, columns of 1.5 m):

| | Expected |
|---|---|
| Length of a mullion line | 3.046280 m |
| Area of the face and of all cells together | 18.277679 m² |
| The top edge stands out by | 0.528981 m |

- The same surface given as a face of four corners gives the same cells, ids and numbers.
- `within` levels at 1.5 m and 3.0 m (vertical heights) give transoms at slope distances 1.523140 m and 3.046280 m.
- Negative `lean` leans back: the top edge is 0.528981 m behind the base.

**Panels:** a triangular cell given to a panel object: `corners` = 3, `width` and `height` from the extent, glass volume = area × thickness; a panel object with four `points` given a three-corner cell is refused with a message naming the cell. Insets: a gable cell with edge members of different widths: the panel outline's edges are 0.5 × face width inside each edge.

**Refused:** a non-planar face; a face that crosses itself; a non-convex face (slice 1); `lean` of 80° or more; `lean` with a baseline of several segments (slice 1).

## Open questions

1. **Non-convex faces** (an L-shaped or notched outline). A grid rectangle cut by a non-convex polygon can fall into two pieces, and a cell then has two outlines. *Recommendation: refuse non-convex faces in slice 1 with a clear error. Later, allow them by giving each piece its own cell (ids `c3.1a`, `c3.1b`) and describe it in a follow-up.*
2. **Lean with several baseline segments.** Each segment's plane is tilted, so two neighbouring planes meet at a sloped corner line that is not vertical, and the corner between mullions is a mitre. *Recommendation: slice 1 allows `lean` for one straight segment only; a polyline lean (or any leaning corner) is built from `face` surfaces, one per wall.*
3. **Grid origin on a face.** The proposal puts u = 0 and v = 0 at the lower left of the bounding box. A grid that should start at a chosen point needs an origin. *Recommendation: the bounding box for now, and an optional `origin` point for the grid in a later change, because 0001's `fixed` layouts already accept `origin: start | end | center`.*
4. **Sloping boundary frame and the meaning of `boundary` class.** Should a sloping edge always get a frame (class `boundary`), or can it be a plain cut edge of glass (structural glazing)? *Recommendation: always a segment of class `boundary`; an object that wants none maps the class to a zero-width member, as for upright walls.*
5. **Dependency on proposal 0008.** Cut ends and mitres at a sloping edge need the plane end cuts of 0008, which is still a draft. *Recommendation: advance 0008 to stage 2 first (or together), and let this proposal's candidate state wait for it. The grid numbers (trims, cut normals, areas) do not depend on it and can be built and tested earlier.*
6. **Sliver cells.** A cell may be very small where a grid line passes close to a vertex (for example 1 mm from the apex). *Recommendation: drop cells under 1e-9 m² only; warn through a check when a panel's inset outline is empty or smaller than a stated size, and leave the rest to the user (as for rectangles).*
