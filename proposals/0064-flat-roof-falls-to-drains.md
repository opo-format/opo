---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "to be opened (opo)"
spec_version: "0.2"
---

# 0064. Falls to drain points and lines, as exact flat faces

Approved by the coordinator on 2026-12-27, under the owner's message of 2026-12-22 11:14 UTC ("your decision count as mine the owner"), with the corrections now in this text. The maintainer has not read it himself. Number 0064 was free on opo main on 27 Dec 2026.

## Summary
A new recipe step `falls_solid` builds the body of a flat roof (or any level-underside slab) whose top falls towards one or more **low places**: drain points, or drain lines (a gutter line, a valley). The top is made of flat faces that meet in exact lines. The insulation takes up the slope, the layers above follow it at constant thickness, the underside is level. With it, the library object `roof-flat` gets a second way of falling, `drains`, beside today's fall to one edge, which stays the default.

## Motivation
Most flat roofs fall to a drain inside the roof, or to a gutter line, or in two directions meeting in a valley. `roof-flat` falls in one plane only. It cannot be built today as a recipe: a `union` of one loft per plane adds volumes instead of merging them (a 6 × 4 m roof with one drain measured 35.04 m³; the correct volume is about 9.4 m³), there is no `intersect`, and a ridge between two drains cannot be written by hand. (The union fault itself is being fixed in the geometry-testing thread; this proposal does not depend on that, because the new step does its own exact cutting.)

## How it works today
`roof-flat`: one `loft` between a level underside and a top that falls in one plane to a low edge (`fall`, `fall_direction`). Layers above the first insulation layer follow the top; the insulation takes up the fall; layers below are level. Thickness is measured upright. Holes are cut straight down. Drain objects (`drainage-roof-drain`) sit with their top at the roof surface and cut a hole.

## Design

### What the architect gives
- **Low places** `lows`: a list; each is a point `[x, y]` (a drain) or a segment `[[x1, y1], [x2, y2]]` (a gutter line or a valley). All lows are at the same level, `top_z` (the finished top at the low place).
- **The fall**, in one of two ways, which give different roofs (see "Two ways to give the fall"): `fall` (a ratio, 0.02 = 2 %: one slope on every face) or `rise` (the height of every outline edge above the low places: level edges, slopes that differ from face to face). Giving both is an error.
- **`min_thickness`**: the least thickness of the layer that takes up the fall (the insulation), at the low places.
- The outline (see "Which outlines"), optional holes (rooflights, cut straight down), level of the underside.

### The shape
Let `S` be one low place (a point or a segment) and `E` the straight edges of the outline, each with its outward unit normal `n_e` and the line `n_e · x = c_e`. With `fall`, the rise of the top above the low level at a point `p` is

    rise_S(p) = fall · max over e in E of ( n_e · p − max over q in S of n_e · q )

Each term is a plane through the low place that rises square to one outline edge: a flat face. **For a segment, two more terms are added**, the planes rising square to the segment itself: with `m` the unit normal of the segment (both signs) and `q0` a point of it, `m · (p − q0)` and `−m · (p − q0)`. Reason: without them a slanted line breaks the formula. Square roof from (−5, −5) to (5, 5), line from (−2, −2) to (2, 2): at (1, −1) every edge term is −1, so the roof would drop below its own gutter and hold water. With the two extra terms the maximum is 0 on the line (the edge terms are ≤ 0 there, the extra ones are 0) and positive everywhere else (one of `±m · (p − q0)` is positive off the line), so the rise is never negative and the segment is the lowest place. A line parallel to an outline edge gets the same plane from the edge term and from the segment term, so those roofs come out as before. The maximum of planes is a funnel with a low point (or low line) and creases (valleys) running from the low place towards the outline's corners. With several low places the top is the lowest funnel: `rise(p) = min over S of rise_S(p)`. Where two funnels are equal there is a **ridge**. Every face is a convex polygon, every edge a straight line, and every corner is where three or more planes meet exactly. The top is `top_z + rise(p)`. Nothing is approximated; no mesh.

Special cases fall out of the same formula:
- A **point** in the middle of a rectangle: four triangular faces, valleys to the corners (a hip roof turned inside out).
- A **segment** along the roof (a valley line, or a gutter line): two long faces falling to the line and a face at each end. A segment that runs from edge to edge makes **two falls meeting in a valley**; the end faces lie outside the outline and disappear. Two falls to a gutter line come out of the same step.
- A segment **on an outline edge** (a gutter line): one plane falling to that edge, which is today's single fall. So today's `fall` to an edge is the special case with the low segment on the edge, and gives the same volumes.
- A drain near an edge: allowed. The face nearest the edge is then very short; no rule refuses it.

### Two ways to give the fall
- **`fall`: one slope everywhere.** Every face rises at the same ratio. The outline edges then end at **different heights** when a drain is off centre. Example: roof 10 × 10 m, one drain at (2, 5), fall 2 %, so the rise is `0.02 · max(|x − 2|, |y − 5|)`. Only the edge x = 10 is level, at 0.16 m. The edge x = 0 is 0.04 m only between y = 3 and y = 7 and climbs to 0.10 m at the corners. The edges y = 0 and y = 10 are 0.10 m up to x = 7, then climb to 0.16 m at the corner. This decides the height of a parapet or an edge trim that follows the top: it is not level; use it when the slope is the thing that matters (a maker's minimum fall).
- **`rise`: level edges, slopes differ.** Each face's plane is scaled so that it reaches `rise` exactly on its outline edge: `rise_S(p) = rise · max over e of ( (n_e · p − max_q n_e · q) / (c_e − max_q n_e · q) )`, left out for an edge the low place touches (its denominator is 0). For a segment the two planes square to it are scaled to reach `rise` at the outline point farthest from the line on their side (a side with no outline point is left out), so no outline point goes above `rise`. For a convex outline every term is at most `rise` on every outline edge and exactly `rise` on its own, so **every outline edge is level at `rise`**, whatever the drains. Same roof, drain at (2, 5), rise 0.10 m: the edge x = 0 is level at 0.10 m and its face falls 5 % (0.10 / 2 m), the edge x = 10 is level at 0.10 m and its face falls 1.25 % (0.10 / 8 m), the faces to y = 0 and y = 10 fall 2 % (0.10 / 5 m). Use it when the edges must be level (a parapet of one height, a roof meeting a wall at one level). The fall of each face is reported.
- When the drain is in the middle of a rectangle the two ways agree if `rise = fall · half-width`. With a concave outline `rise` is accepted only if every outline edge comes out level (checked by the engine, within 1e-9 m); otherwise refused with the edge named and "give a fall instead".

### Which outlines
- **Convex outline of straight edges**: always accepted.
- **Concave outline (an L, a U, a T) and holes**: accepted when **every point of the roof can see the drain it falls to**, that is, the straight segment from the point to the low place of its funnel stays inside the outline (holes do not block it: water goes round a rooflight kerb and the hole is cut straight down). Why this is enough: along that segment the top drops steadily towards the low level, because on the funnel of one low place every term of the maximum is zero at the low place and linear along a line through it, and the term of the outline edge the line leaves through is positive. So the roof has no pond: its only lowest points are the low places. The formula is the same on a concave outline; reflex edges simply have planes too.
- **Refused when some part of the roof cannot see its drain**, with the place named: "this part of the roof, near (x, y), has no drain it can fall to; add a drain here". Example: an L with a drain in one leg only, the far end of the other leg is refused; with a drain in each leg it is accepted. The check is made on every face: every corner of the face must see the low place of its funnel, and no outline corner may lie inside the fan from the low place over the face.
- **The ridge near the inner corner**: the ridge between the two drains of an L is where the two funnels are equal; it is a straight line in each face pair and can pass the inner (reflex) corner on either side. Every point on either side sees its own drain (the check above), so a ridge near the corner is accepted; one that would put part of the corner's arm on the funnel of a drain it cannot see makes that part invisible and the roof refused with the place named, so the architect moves or adds a drain. Full falls to L-shaped roofs without the condition (water running round a corner) stay an open question.
- **Low place outside the outline** or farther than 1 mm outside: refused. On or inside it: accepted.
- **Low place inside a hole**: warning (the water has nowhere to go).
- **Holes** (rooflights, drains, pipes): cut straight down through every layer, as today. Exact, because the engine cuts flat-faced solids exactly (0060).
- **Two low places closer than 1 mm**: refused (merge them).
- **`min_thickness` of 0**: accepted; the tapered layer then has a knife edge at the low place (the engine reports a warning).
- **`fall` of 0, or `rise` of 0**: warning, as now (water would stand on it).
- **Curved outlines**: refused as today.

### Layers
The roof stays **one solid** in 3D and IFC, layers are hatches (decisions 0028, 0031). Layer solids exist for the engine only and follow the same faces.
- The **underside** is level. Layers below the tapered layer are level.
- The **tapered layer** (first with function `insulation`, as now) has its top on the roof's top shifted down by the layers above it, and its bottom level. Its thickness at `p` is `min_thickness + rise(p)` (with `rise(p)` the rise of the top above the low level, by whichever way the fall is given), so it is never thinner than `min_thickness`, and it is thickest at the ridges and the highest edge.
- Layers **above** it follow the top at constant thickness. Each is the top surface shifted down upright by the total of the layers above. Because every shift is a vertical move of the same planes, creases and ridges stay on the same lines in plan, so layers meet in clean lines with **no gaps and no overlaps** between them.
- **Thickness is measured upright**, as `roof-flat` does today. (`roof-pitched` measures the depth of the reference square to the slope, over the cosine; for falls this changes the upright thickness by a factor `1/cos α`, which is below 0.1 % for falls up to 3 %.) A face steeper than 20 % is refused: that is a pitched roof.

### Drawings
- **Plan**: the outline, ridge lines and valley lines (thin dashed), a fall arrow on each face pointing downhill, and the low places marked. Level underside not drawn.
- **Section**: through the cut, each layer is one hatched area; the tapered layer's top face is the sloping layer boundary. The section follows the faces exactly (the cut of a plane is a line). "Keep wall layers as hatches" owns the section drawing; this proposal asks for nothing new there but that a sloping layer boundary is drawn.
- **Elevation**: unchanged (the roof's top is hidden by the parapet).

### IFC and volume
- IFC: one `IfcRoof` with a faceted solid (a closed polyhedron, proposal 0060), exact; layers by their material layer set, unchanged. Quantities by layer are exact: volume of each layer solid is the integral of its thickness over the plan.
- **Volume by hand, test case**: a roof 10 × 10 m, outline centred on the origin, one drain at `[0, 0]`, fall 0.02, `min_thickness` 0.05 m, underside at 0, tapered layer only (no layers above, so the top is the top of the insulation). The rise is `0.02 · max(|x|, |y|)`, so the rise at the edge midpoints and at the corners is 0.1 m and the highest points are the four corners of the outline. Volume of the wedge above the low level: `0.02 · ∫ max(|x|, |y|) dA = 0.02 · (8 · 5³ / 3) = 0.02 · 333.333 = 6.6667 m³`. Insulation volume `= 0.05 · 100 + 6.6667 = 11.6667 m³`. Four faces, each a triangle in plan of area 25 m² (drain at the apex, an outline edge as base), true area `25 · sqrt(1 + 0.02²) = 25.0050 m²`.
- **Two drains** at `[−2.5, 0]` and `[2.5, 0]`, same roof (x and y from −5 to 5), fall 0.02, min thickness 0.05 m: the rise is `0.02 · min over i of max(|x − x_i|, |y|)`. For x ≥ 0 the nearer drain is (2.5, 0), so the wedge is `2 · 0.02 · ∫∫ max(|u|, |y|) dy du` over `|u| ≤ 2.5`, `|y| ≤ 5` (u = x − 2.5), which is `4 · ∫ from 0 to 2.5 of (12.5 + u²/2) du = 4 · (31.25 + 2.6042) = 135.417`; wedge `= 0.04 · 135.417 = 5.4167 m³`. Insulation volume `= 0.05 · 100 + 5.4167 = 10.4167 m³`. The ridge is the part of the line `x = 0` where `|y| ≤ 2.5`; beyond that the two funnels give the same plane, so there is no crease. The highest points are 0.10 m, at the corners and at (0, ±5); the rise at (0, 0) is 0.05 m.

### Existing files
None change. The step is new. `roof-flat` keeps its fall to an edge as the default; the new option (`fall_mode: drains`) is added in the library after the engine step exists, with before/after renders of every existing option showing zero differences.

## Drawbacks
A new recipe step to implement and conform to. Water running round a corner is left for a later stage.

## Alternatives considered
1. **A fix of `union`/an exact `intersect`** so a library recipe can build the funnel itself. Needs a general solid-intersection for planes (a big engine job) and every library object would repeat the recipe. Rejected: the shape is one clear, exact formula.
2. **Hand-built facet pieces for one drain** (as `roof-pitched` does with `pieces`). Works for one drain only; the coordinator ruled it out.
3. **Cones (round funnels)**. Exact but not flat; layers and IFC would be curved; ridges between drains curved. Not what roofs are built as.

## Conformance tests
`objects/falls-solid.json`, fixtures under `examples/solids/`. All numbers by hand, exact to 1e-9:
1. 10 × 10 m, one drain in the middle, as above (11.6667 m³, four faces, volumes by layer for a three-layer build-up).
2. Same roof, drain moved to a corner: planes degenerate, faces and volume by hand.
3. Two drains: ridge on `x = 0` for `|y| ≤ 2.5`, wedge 5.4167 m³, insulation 10.4167 m³.
3b. A slanted line from (−2, −2) to (2, 2) in a 10 × 10 m roof: the rise is 0 on the line and never negative anywhere (tested on a grid and at every face corner), the point (1, −1) is above the line's level; volume by hand. Also a slanted line with no parallel edge on one side.
4. A valley line edge to edge (two falls): volume by hand; same result as a gutter line on each edge reached by symmetry.
5. A gutter line on one edge: equals today's `roof-flat` single fall, volume and body (regression with the library's roof-flat).
6. Hole (rooflight) cut straight down through a face and across a ridge.
7. Accepted: an L with a drain in each leg (volumes by hand, ridge named); `rise` mode with an off-centre drain (edges level, face slopes 5 %, 1.25 %, 2 %, 2 %). Refused: an L with a drain in one leg (the far end named), low place outside, low place inside a hole (warning), two lows closer than 1 mm, `fall` and `rise` both given, a face steeper than 20 %.
8. Default unchanged: the 492 library renders stay identical.

## Notes from stage 2 (what the spec text fixes that this text left open)
- **Arguments.** `falls_solid(outline, lows, top, [bottom], [fall], [rise], [holes], [layer], [draw])`. The layer variant is `layer: {kind, above, thickness}` with `kind` `"follow"`, `"taper"` or `"level"`; `min_thickness` is the `thickness` of the taper layer. `draw` (`"arrows"`, `"creases"`, `"lows"`) gives the plan marks as lines, from the same faces.
- **The fall of each face is reported** by the fall arrows of the plan, which stand on the sloping faces the solid really has; the step has no other output.
- **Faces need not be convex.** Where one funnel's face is cut by another funnel (a drain whose cone lies inside the face of another), a face can have a notch. The engine does not assume convex faces: it cuts exactly and merges the pieces, so such a face is one flat face with its true outline. The "every face is a convex polygon" of the text above holds for one low place and for the usual layouts.
- **A low place that is a line** sees as a drain if the face can see any point of the line.

## Open questions
1. Settled by the coordinator: the step is called `falls_solid`, one step; the layer variant is an argument of it.
2. L-shaped roofs where some part cannot see a drain: water would have to run round a corner. Left for a later stage (straight-skeleton falls?).
3. Drains at different levels (a roof stepping down). Not in this stage.
4. Reuse: the cutting of flat-faced solids in opo-rs#433 (proposal 0060) should be used for the faces and for the holes; "Clear the open opo issue backlog" has been asked who owns the engine side.
5. Engine route (from the 0060 owner): `flat_solids` only closes differences and unions of flat-faced bodies. The funnel for one low place is the prism minus a convex cutter (the space above all its planes), and several low places are a union of such parts split at the ridges. So the engine side can be: the new step builds the convex cutters and ridge parts from the planes, and 0060 closes the result. The roof thread owns this; 0060 owner owns the polyhedron kind (opo-rs#433, waiting for 0.6.1).
