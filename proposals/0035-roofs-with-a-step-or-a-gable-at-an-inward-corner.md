---
stage: 1          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/library#136"
spec_version: "0.2"
---

# 0035. Roofs with a step or a gable edge at an inward corner

## Summary

`roof_planes` (proposal 0034) gives no roof in two cases: two neighbouring edges in line with different slopes, and a gable edge (90°) that ends at a corner turning inwards. Both were refused on purpose in 0034. This proposal says what each would need, and **recommends keeping the refusal for now** (the BASELINE below). Nothing here is built unless the maintainer chooses an option.

## BASELINE

Nothing changes. `roof_planes` stays `null` in both cases and `roof_planes_problem` names the reason; `roof-pitched` stops with the check `roof_found` and the same text. A user splits the roof in two (two objects, each with its own boundary) or gives the in-line edges the same slope. Recommended, because both cases need a rule that no roof maker has shown us yet (see below), and because splitting the roof gives the same result.

## Motivation

Curva Lite (library#136) wants the same roofs as VisualARQ. A roof over a building with a lower wing in line with the main wall (edges in line, wing at 20°, main roof at 35°) and a gable end that runs into an L-shaped plan are the two cases the engine refuses today. We do not know whether VisualARQ makes them as one roof.

## Design

### Option A: two edges in line with different slopes

Two edges in line meet at a vertex on the same straight eaves line. Their planes both contain that line and tilt by different angles, so at every distance *d* from the eaves they differ in height by *d* (tan θ₁ − tan θ₂). The roof there has a **step**: a vertical face from the vertex up the perpendicular to the eaves line, as high as the higher plane, until the planes' regions end. Design: `roof_planes` returns the roof as now, with a new list `steps`, each `{edges, pts, hz}`, the vertical face between two slopes (a polygon in 3D, vertical, the lower slope's edge at the bottom). A step is not a slope: it has no `area` of a slope and the library draws it as a vertical wall with the thickness of the layers (a decision for the object, not the engine). `slopes` is unchanged.

### Option B: a gable edge at an inward corner

A gable edge is a vertical wall edge that the roof does not slope away from. At an inward corner its neighbour edge turns away from the roof, so the wall would have to grow along its own line into the roof, and the roof at that line is cut by a vertical plane that is not an edge of the polygon. Design: the gable wall is extended along the gable edge's line until it meets the roof of the other slopes; the extension is reported in `gables` with its points and heights, and the roof on the far side of it is the skeleton of the polygon without the gable's strip. This is a new algorithm step in the skeleton, not a small change, and a roof where the extension crosses another part of the polygon would still be refused.

## Drawbacks

Option A adds a new kind of face to the result and to every object that uses `roof_planes`. Option B changes the skeleton and may give a roof nobody expects (the gable wall running through the roof). Both need conformance cases from a real design.

## Alternatives considered

- **Keep refusing (the baseline).** The user splits the roof; no engine change.
- **Treat in-line edges with different slopes as one edge with the larger slope.** Silent change of the input; refused.

## Conformance tests

(Stage 2, only if A or B is chosen.) A: a rectangle 10 × 6 m whose long side is two edges in line, 5 m at 30° and 5 m at 20° (the step stands at 5 m from the corner; its height at the ridge is the difference of the two ridge heights). B: an L of 10 × 10 m with arms 4 m wide, a gable edge on the end of one arm and another along the inward corner's neighbour. Values to be computed before stage 2.

## Open questions

1. Should the step be part of the roof (a vertical face of layer thickness) or only reported?
2. For B, is a roof with the gable wall running through it acceptable, or should the engine refuse when the wall would cross a slope?
3. Is splitting the roof in two objects enough for Curva Lite? (Baseline: yes.)
