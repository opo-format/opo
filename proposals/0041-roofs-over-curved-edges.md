---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/library#136"
spec_version: "0.2"
---

# 0041. Roofs over curved edges: true cones

## Summary

Lets `roof_planes` take a boundary whose edges are lines and circular arcs, and gives the slope over an arc as a **true cone**, not a set of flat facets. First stage: one slope angle for every edge. The result describes each slope as a plane or a cone, and each ridge, hip or valley as an exact curve. Lourenço chose exact cones over facets on 22 December 2026.

## Motivation

How it works today: `roof_planes` (proposal 0034) takes a polygon of straight edges only. A curved building (a round tower, a rounded corner, a bay with an arc) has no roof object; a program would have to cut the arc into short straight edges and get a faceted roof that is not smooth and not exact.

What would change: a boundary can have arcs, and the roof over an arc is a cone about the arc's centre, exact in every program. Why it is needed: Curva Lite and Curva ask for curved edges for shed, gable and hip roofs (library#136), and decision 0029 says applications get exact geometry only.

Existing files are not affected: a boundary of straight edges gives the same result as before.

## Design

All lengths are metres, angles degrees (decision 0005).

### 1. The roof is a distance map

With one angle θ for every edge, the height of the roof at a point is `tan θ` times its plan distance to the nearest edge of the boundary (this is what 0034 already gives for straight edges). The distance to a line is a plane; the distance to an arc of centre *C* and radius *R* is `|R − |p − C||`, so the slope over an arc is a **cone** about the vertical axis through *C*: with the arc convex (centre inside) the cone rises towards *C*; with the arc concave (centre outside) it rises away from *C*. A cone is a surface of revolution, which the exact `revolve` (proposal 0015) already knows.

### 2. Input

`roof_planes(boundary, slopes, options)` accepts for `boundary` either a list of points (as now) or a closed curve with `segments` made of lines and arcs (the curve value of proposal 0012). Edges are counted along the curve, one per segment. `slopes` is one angle (stage 1) or a list with one angle for each edge (a later stage: a cone with a different angle on each side of a ridge meets the plane in a curve this proposal does not describe).

### 3. Result

`slopes` entries get `surface`: `"plane"` (as now) or `"cone"`, and for a cone `centre`, `axis` (always up), `angle` and the radii at the eaves and at the top. `pts` stays the plan outline, now as a curve with arcs. `ridges`, `hips`, `valleys` become curves: a straight line where two planes meet, an arc where two cones about the same centre meet, and in general a **conic** (ellipse, parabola or hyperbola in plan, where a plane meets a cone or two cones with different centres meet) given as an exact rational quadratic NURBS curve of the kind proposal 0012 already allows. A circle with no straight edge has a single apex.

### 4. Solids

A layer over a cone or plane is the region between two parallel surfaces cut by vertical walls along the slope's plan outline. New exact body: **a prism between surfaces**: a plan region, a lower and an upper surface each a plane or a cone. The body is exact (decision 0029); the engine gives the volume exactly by integration (closed form for planes and cones). Differences of such bodies with extrusions (holes) follow proposal 0017, in a later stage if the exact intersection of a cone and a prism is not available at once.

### 5. What stays refused

A boundary that crosses itself, arcs that cross other edges, a slope angle other than one for all edges (stage 1), a gable edge on an arc, two arcs of the same circle with different angles. `roof_planes` gives `null`, and `roof_planes_problem` says why, as in 0034.

## Drawbacks

- The skeleton of lines and arcs is harder than the one of lines: its events are between cones and planes, and its ridges are conics. The engine needs a tested algorithm (the medial axis of lines and arcs).
- A new body type has to be carried through opo-model, the IFC writer (`IfcAdvancedBrep` or a swept solid) and the exact boolean operations.

## Alternatives considered

- **Facets.** Cut each arc into short straight edges with a chord tolerance. Works at once and needs no new body, but the roof is not smooth and not exact. Not chosen.
- **Only the round case.** A roof over a full circle or a stadium with equal slopes is a `revolve` of a triangle and planes. It is a useful first slice (and needs no new body) but cannot do a general boundary.

## Staging

1. This proposal at stage 1.
2. **Done** (library `roof-pitched` 0.10.0, library#404): a convex boundary whose corners are rounded with one radius, one angle, hip form. No engine or spec change was needed. The roof is the roof of the boundary moved in by the radius, raised by `radius × tan(angle)`, with a flat strip along every straight edge and a true cone, an exact `revolve` of a parallelogram profile, over every corner. The input stays the boundary polygon plus a radius (`corner_radius`), so the general stage can read the same boundary with real arcs. Plumb cut only, no holes, no cutting roofs. Check against the proposal: 10 × 6 m, radius 1 m, 30°: slopes 68.291 m², volume 24.926 m³ (exact).
3. Any boundary of lines and arcs with one angle, in slices that each merge on their own (existing roofs build the same in every slice):
   - 3a. Engine: `roof_planes` reads a curve with arcs and gives `null` with a reason ("arcs not supported yet") instead of a wrong answer; conformance cases for the refusals.
   - 3b. **Done in the engine** (opo-rs#244, #248; spec in 04-anatomy, conformance `roof-planes-arcs-*`): the wavefront of lines and arcs, convex arcs only. Each edge moves inwards at the same speed: a line moves as a line, a convex arc keeps its centre and loses radius. Events: an arc reaches radius 0 (a cone apex), an edge shrinks to nothing, a corner meets another edge. Ridges are lines or circle arcs in this slice. Result in the shape of section 3.
   - 3c. **Done in the engine for concave arcs** (radius grows; opo-rs, spec in 04-anatomy, conformance `roof-planes-arcs-concave-*`): a concave arc gives a cone that rises away from its centre (apex below the eaves), and the ridges are the conics of the edges as before (`conic` coefficients). Where it holds: every corner turns left or is smooth, so a niche, a bite, a bay, a concave end, or an inner corner rounded by an arc all work; the circle of the arc must stay clear of the rest of the boundary. Checked against the distance to the boundary summed over a grid (within 1 %). **Not done:** a reflex corner (a corner that turns the other way) in a boundary that has an arc (the valley with an arc beside it), and the conic ridges as NURBS (3d).
   - 3d. Engine and library: the prism between surfaces as an exact body, so `roof-pitched` can build the roof over a drawn outline with arcs; the object's inputs do not change.
4. One angle for each edge, gable edges, flat cut-off. **Done for arcs** (opo-rs#318; `roof_planes` over arcs takes a list of angles and `cut_height`): each edge has its own slope (a weighted skeleton); all arcs share one angle and an arc and the edge it meets without a corner share an angle, because otherwise the roof would tear; angles may differ at corners. Gable edges (90°) over arcs, and a different slope on each arc, are not done.

## Conformance tests

(Stage 2.) A circle of 5 m radius at 30°: one cone, apex 2.887 m above the eaves, slope area `π R² / cos 30°` = 90.690 m². A rounded rectangle of 10 × 6 m with corner radius 1 m at 30°: ridge 8 m long, cone corners; slope area as plan area over cos 30° (the roof of an offset boundary plus four quarter cones). A half-round end on a 6 m wide rectangle. A concave arc. Refusals: a boundary that crosses itself, an arc that crosses another edge.

## Open questions

1. Is stage 2 (round and rounded boundaries only) worth releasing before the general medial axis?
2. How should IFC write a cone-topped layer: a swept area solid, or an advanced B-rep?
3. Do layers over a cone keep the thickness square to the slope (as on planes)? The proposal assumes yes: a parallel cone.
