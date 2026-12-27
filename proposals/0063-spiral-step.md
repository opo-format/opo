---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/opo-rs#431"
spec_version: "0.2"
---

# 0063. A spiral step: a sector with a flat top and an underside that rises with the angle

**Proposed by the stairs thread at the coordinator's request (2026-12-23), under the maintainer's standing delegation** (Lourenço: "your decision count as mine the owner"). Not yet decided by anyone; the text is for the coordinator to read before it merges.

## Summary

A new recipe step `spiral_step(...)` whose result is one exact solid: the sector of a ring (two arcs about one centre and two radial edges) with a **flat top**, and an **underside that rises evenly with the angle** from the first radial edge to the second. It is the step of a concrete spiral stair with a smooth underside. Its volume is a short formula.

## Motivation

Concrete spiral and curved stairs are normally built with a smooth underside, not with a block of fixed depth under each step. Library issue stair-spiral (library#727) uses a stepped underside because the engine has no solid for the step: `difference` of an extruded sector with a helical cutter (a `revolve` with `rise`) is refused, and a `loft` between the two radial sections has straight chords where the arcs should be (1.7 cm off the arc for a 24° tread of outer radius 0.8 m; still 0.4 mm after splitting into four, and flat facets, which decision 0029 does not allow). The solid is simple, so it is given as a step of its own instead of as a general cut.

Example used below: inner radius 0.05 m, outer radius 0.8 m, a turn of 24°, top at 0.34 m, underside at 0.02 m at the first edge and 0.19 m at the second (one riser of 0.17 m higher), so 0.32 m is left at the first edge and 0.15 m at the thinnest place, the second edge.

## Design

All lengths are metres and all angles degrees (decision 0005).

### The step

`spiral_step(center, inner, outer, start, angle, top, bottom)`:

- `center`: `[x, y]`, the axis of the ring (vertical).
- `inner`, `outer`: the two radii, `0 < inner < outer`.
- `start`: the direction of the first radial edge, degrees counter-clockwise from +x.
- `angle`: the sweep from the first radial edge to the second, degrees, `0 < |angle| ≤ 360`; negative turns clockwise.
- `top`: the height of the flat top.
- `bottom`: two heights `[b0, b1]`, the underside at the first and at the second radial edge. Along the way the underside is at `b0 + (b1 − b0) · t`, with `t` the share of the angle turned: a helicoid.

In `opo exact` JSON the result is `{"kind": "spiral_step", "center": [x, y], "inner": …, "outer": …, "start": …, "angle": …, "top": …, "bottom": [b0, b1]}`.

### Validity

The step is refused, naming it and the reason, unless the numbers above are in range and `top` is above both `b0` and `b1` by at least 1e-9 m. A step whose thickness goes to zero at one edge is not allowed (a wedge that tapers to nothing is a loft, proposal 0027).

### Exact shape

Six faces: the flat top (a sector with true arcs); the two radial faces (flat, the quadrilateral between the underside height and `top`); the inner and the outer face (parts of cylinders, each bounded above by an arc and below by a helix); and the underside (a helicoid, ruled by radial lines). Nothing is meshed (decision 0029).

### Exact volume

*V* = (`outer`² − `inner`²) / 2 · θ · (`top` − (`b0` + `b1`) / 2), with θ = |`angle`| in radians. For the example: 0.31875 · 0.418879 · (0.34 − 0.105) = 0.13351768 · 0.235 = 0.031377 m³.

### Moves

`move` applies. `rotate` about the vertical axis through any point turns `center` and adds the angle to `start`. `mirror` in a vertical plane reverses `angle` and mirrors `center` and `start`. A rotation about another axis, a mirror in a horizontal plane, and a tilt are refused, naming the step (decision 0029): the step stays a spiral step, never a mesh. The step may be used in a `union`, a `collection` and `for_each`. It is not yet the body or the cutter of a `difference`, and not an entry of the `solids` list of proposal 0047 (reported and left out, with the reason).

### The floor and the landing

The underside meets other solids flat where the author makes it so, with the steps already in the language: at the floor, the author starts the first `spiral_step` at the angle where its underside reaches the floor, and fills the angle before it with an extruded sector from the floor to the tread top (the two touch along a radial plane, no shared space); at the landing, the last step ends with its second radial edge flat, and the landing is an extruded sector under the landing top that starts there. The step does not clip itself; it never goes below `b0` or `b1`.

### IFC

A step is written as an `IfcBooleanResult` (`DIFFERENCE`) of the screw-shaped solid of proposal 0054 (an `IfcAdvancedBrep` whose helix edges and faces are B-splines within a stated distance of the true helix, written in the file's header) and an `IfcHalfSpaceSolid` above the flat top, so the top is exact and flat, and the curved faces and edges are the fitted ones. The distance is kept under 0.01 mm. Never flat facets in place of a curved face.

### Drawings and checks

- **Plan:** the outline is the sector with true arcs (the top). Edges below it are hidden by the top, as for any solid.
- **Section by a vertical plane** (`opo section`): the cut is drawn with small straight pieces, as for a revolution with a rise (the drawing only; volume and IFC stay exact), and several steps of one material in one part show one area with one hatch.
- **Overlap check** (`opo audit`): the step is cut into small convex pieces, as the engine already does for a revolution with a rise, so it is measured and never left out as "not measured".
- **Quantities:** volume exact as above; area of each face is not given in this proposal.

### Applications that do not know the step

As for the other body kinds (0060): the kind is named in the data (`"kind": "spiral_step"`). An application that cannot build it must say so for that part, naming it, and leave that part out of its model; it must not draw a stepped or flat-faced substitute as if it were the step. The engine's `Body` already is open-ended (`#[non_exhaustive]`).

### In the library

`stair-spiral` gets a structure value `slab` (today's `treads` and `blocks` stay as they are, and `treads` stays the default): each step is a `spiral_step` with `top` at the tread top and the underside rising one riser per tread. `waist_thickness` is the **smallest upright thickness**, which is at the far (second) radial edge of each step: there `top − b1 = waist_thickness`, so at the front edge the step is one riser deeper. The first block and the landing are extruded sectors as above. A library test measures the thickness where two steps meet (top of the step minus the underside of the same step at its far edge, and the same on the next step at its near edge less one riser) and fails if it is below `waist_thickness`. `stair-curved` keeps its stepped blocks: its walkline is a free curve, which a spiral step does not describe (an arc of constant radius only). A curved stair whose walkline is one arc may use the step later, in its own proposal.

## Drawbacks

- A new geometry kind every consumer must handle (as 0060). A kernel that has a helicoid (or can sweep) builds it easily; others should say so for that part.
- One shape only (constant radii, a flat top). Other spiral-like solids (a flat underside with a helical top, a tapering step) need their own steps or a general helical cut, which the engine does not have.
- No boolean yet.

## Alternatives considered

- **`difference` of an extruded sector with a helical cutter.** The engine refuses a cut by a helical solid; making it exact in general is far larger than this one shape.
- **A loft with more sections.** Straight chords instead of arcs and a twisted ruled surface instead of a helicoid; 0.4 mm off after splitting into four, and flat facets (0029).
- **A helical slab with a flat step stacked on it.** The wedge between the two cannot be cut away, so the solids overlap or leave voids.
- **Stepped blocks only** (today, library#727). Honest, exact and simple, but not how most concrete spirals are built.

## Conformance tests

`objects/spiral-step.json`: the example above (volume 0.031377 m³ to 1e-6), a negative angle, a rotated and a mirrored step (same volume), two steps of a stair meeting at a radial edge (no shared space), and refusals: `top` below `b1`, `inner` ≥ `outer`, a tilt. IFC: the advanced brep reads back with the same volume within 0.1 %.

## Open questions

- Should `bottom` be one number plus a pitch instead of two heights?
- Should an area (top, underside) be reported for quantities?
