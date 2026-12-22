---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/library#136"
spec_version: "0.2"
---

# 0034. Roof planes over any boundary: the weighted straight skeleton

## Summary

Adds a recipe function `roof_planes(boundary, slopes, options)`. For a closed polygon of straight edges, a slope angle for each edge (or one for all) and an optional flat cut-off height, it returns the slopes of a hip roof as plan polygons with the height of each corner, and the lines of its ridges, hips and valleys. It is the **weighted straight skeleton** of the polygon: each edge moves inwards at a speed that gives its slope. `roof-pitched` then works over any boundary, not only a rectangle or an L with arms of the same width (library#136).

## Motivation

`roof-pitched` builds its slopes by hand for a rectangle, and for an L whose arms have the same width. Curva Lite needs a closed boundary with any number of straight edges, inside corners (valleys), one slope for each edge, a gable edge (slope 90°) and a hip cut off flat. Today there is no recipe operation that finds where two slopes meet. The same function would serve a roof of any shape, a pitched canopy and a sloping soffit.

## Design

All lengths are metres, angles degrees (decision 0005).

### 1. The function

`roof_planes(boundary, slopes, options)`:

- `boundary`: a simple closed polygon in plan (the eaves line), counter-clockwise or clockwise, without holes (holes are cut afterwards, as `roof-pitched` does with the exact solid difference of proposal 0017).
- `slopes`: one angle for all edges, or a list with one angle for each edge in order (edge *i* runs from point *i* to point *i* + 1). An angle is in (0, 90]. 90 is a **gable edge**: a vertical wall edge that the roof does not slope away from.
- `options`: `{cut_height?}`: if given, the roof is cut off flat at this height above the eaves.

Each edge defines a plane through the edge, rising towards the inside at its angle. The roof is the **lower envelope** of these planes over the polygon: at each point of the polygon the lowest of the plane heights. For one angle for every edge this is the unweighted straight skeleton. Where the polygon is not convex the envelope has valleys; where two non-adjacent edges meet the roof has a ridge.

### 2. The result

`{slopes: [{edge, pts, hz, area, normal}], ridges: [...], hips: [...], valleys: [...], top: {pts, z}?}`:

- `slopes`: one entry for each edge that has a slope in the envelope (an edge may give two pieces in a non-convex polygon; then `edge` repeats and `piece` counts). `pts` is the plan polygon of the slope, `hz` the height of each corner above the eaves, `area` the area on the slope, `normal` its unit normal.
- `ridges`, `hips`, `valleys`: lines in 3D (the meeting of two slopes). A ridge is horizontal; a hip rises to a ridge or to the top and is convex; a valley is concave.
- `top`: the flat part left by `cut_height`, when there is one.

If an edge's plane does not appear in the envelope (it is overrun by neighbours), it gets no slope and is reported in `unused_edges`.

### 3. Failure

The function returns `null` (and a recipe that uses it fails with a check) when the boundary is not a simple polygon, when an angle is outside (0, 90], or when more than three planes meet at an event with no unique answer that the engine can resolve. The engine says which.

### 4. Use in the library

`roof-pitched` keeps its present rectangle and L code for the same inputs and results, and uses `roof_planes` for every other boundary and for per-edge slopes and gable edges. Layers are measured square to the slope as now; the edge cut (plumb, level or square) is a separate step on each slope.

## Drawbacks

- A straight skeleton is a non-trivial algorithm with edge cases (several events at the same instant, parallel edges). The engine has to be tested against many shapes.
- A flat roof top reached by `cut_height` has a layer thickness that is not "square to the slope"; this proposal says nothing about it (open question 2).

## Alternatives considered

- **Keep building each roof shape by hand in the library.** Every new shape (T, U, stepped) is a new case; an arbitrary boundary is impossible.
- **Give the library only the lower envelope of planes, without the skeleton.** Enough for a convex boundary, but a valley needs the envelope's inside corner; the skeleton gives both.

## Conformance tests

(Stage 2.) The four tests of library#136: gable 10 × 6 m at 30° (ridge 10 m, 1.732 m high, slopes 69.282 m²); hip 10 × 6 m at 30° (ridge 4 m, slopes 69.282 m²); hip on an L of 10 × 10 m with arms 4 m wide (one valley from the inner corner, slopes 73.901 m²); a shed is not a skeleton and stays in the library. Per-edge slopes: a rectangle with 30° on the long sides and 45° on the short sides. A gable edge (90°) on a short side. A T-shaped boundary. A hip cut off flat at 1 m. A boundary that crosses itself returns `null`.

## Open questions

1. Is the unweighted case (one angle) enough for a first stage, with per-edge angles in a second?
2. For a flat top, is the layer thickness measured square to the slope (so thicker vertically) or kept vertical?
3. Curved edges (arcs): a later proposal, as the skeleton of arcs is not made of straight lines.

## Decisions at stage 2

1. **Per-edge angles are in the first stage**: as the design and the tests above already have them.
2. **The flat top**: the function gives the top and its height only; how a layer on it is measured is the object's business (a flat top has no slope, so "square to the slope" and "vertical" are the same there).
3. **Curved edges**: a later proposal, as recommended.

Two points the build showed:

- The sentence "the roof is the lower envelope of these planes over the polygon" holds for a convex polygon only. With an inward corner the slopes meet in a valley, where the higher plane counts; the roof is the weighted straight skeleton, as the title and summary say, and the spec text says it so. The tests of this proposal are the same.
- A gable edge that ends at a corner turning inwards is refused: its wall would have to grow along its own line into the roof. Two edges in line with different angles are refused too (they would leave a step). The result also has `gables` (the points where the roof meets each gable wall), `tops` and `top`, and edges are counted from 1, as FEEL lists are.
