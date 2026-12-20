---
stage: 1          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/opo#70"
spec_version: "0.2"
---

# 0013. Walls along arcs and free curves, with openings in them

## Summary

A wall's `path` may be a chain of straight segments and arcs (slice 1), a closed curve such as a circle (slice 1), and later a free curve (slice 2). Faces and layer lines stay at a fixed distance from the path as true curves. Length, quantities, `point_at` and `locate` follow the curve. A door, window or opening in a curved wall stays straight: its width is a chord with both ends on the path, and its void has parallel sides. Wall joins (proposal 0006) use the tangent at the meeting point.

## Motivation

`spec/objects/archetypes.md` names "line, polyline, arc or curve" as the wall archetype's `path`, but the `path` slot of the `IfcWall` class template is a `polyline` of straight segments, and `docs/applications/creating-walls.md` leaves curved walls "to a later proposal". Curva Lite (a Rhino plug-in built on OPO) needs curved walls (opo-format/opo#70). Curved walls were left out of the first slice of the wall and door work (6 December 2026); this proposal is that later proposal.

Test case from the issue: a quarter circle with a radius of 4 m, the wall centred on it, 0.3 m thick, 3 m high, three layers of 0.1 m.

## Design

All lengths are metres, angles degrees (decision 0005). Wherever this text says "exact", it means decision 0029: the engine gives applications exact curves and solids, never meshes.

### 1. The path

The `path` slot of the wall archetype changes from `polyline` to `path`: an ordered chain of segments, each a `line` or an `arc`, where each segment starts where the one before ends. The chain may be closed (the last segment ends where the first starts).

```yaml
path:
  type: path
  closed: false
  segments:
    - { line: { start: [0, 0], end: [3, 0] } }
    - { arc:  { start: [3, 0], end: [7, 4], center: [3, 4], ccw: true } }
```

- An `arc` is given by `start`, `end`, `center` and the direction `ccw` (true or false). `start` and `end` must be the same distance from `center` within 1e-6 m. The arc is at most one full turn; a full circle is a closed path of one arc with `start` = `end`, or of two half-circle arcs.
- A polyline is a path of lines. Every existing polyline path stays valid and is read as one.
- Validity: no zero-length segments; the path does not cross itself; a closed path ends where it starts. Kinks are allowed (a corner between a line and an arc is a corner, with a mitre as for any bend of a polyline).
- The engine returns a path as exact curves (decision 0029): lines of degree 1, arcs as rational degree-2 curves in quarter-turn spans.

**Free curves (slice 2).** A segment may be `curve`: a NURBS curve of any degree (control points, weights, knots). The faces of a free-curve wall are offsets of a NURBS curve, which are not NURBS curves in general. See open question 1.

### 2. Faces, layers and plan

The wall's front face, back face and every layer line are at a fixed distance from the path (the layer's offset, as `band` already uses for straight paths). For an arc segment of radius *R* the offset at distance *d* to the left (the side where the centre is, for a counter-clockwise arc) is an arc with the same centre and radius *R* − *d*; to the right it is *R* + *d*. These are exact arcs, so the plan, the solid and the layer bands are bounded by true arcs.

`band(path, left, right)` accepts the new path. Between two segments of a path the offsets are mitred (as now) when the outer sides open, and meet at their intersection when the inner sides overlap. Where a line meets an arc without a kink (tangent), the offsets meet without a mitre.

**Tight arcs.** If an offset of an arc to the inner side is at least as large as *R*, that face has no radius left (*R* − *d* ≤ 0). The plan shape is then the annular sector with the inner radius at 0: a pie wedge, a valid region with a corner at the centre of the arc. A layer that falls wholly inside the collapsed zone has no area; its band is empty, and a check warns. The solid stays valid.

**Circle.** A closed path of one circle gives one closed wall without ends: the plan shape is an annulus (or a disc, when the inner face collapses). It has no start or end, so no end cap and no end joins.

### 3. Length, quantities, queries

- `length(path)` is the sum of the lengths of its segments: for an arc, *R* times the swept angle in radians. (Decision 0005 keeps stored angles in degrees; the conversion is internal.)
- A wall's quantities follow the exact solid: the plan area of the band, the volume (plan area times height), each layer's area, the perimeter. They are not the path length times the thickness.
- `point_at(path, t)` and `locate(path, point)` follow the curve. `t` is the fraction of the path's length, from 0 to 1, along the whole chain (as for polylines today). `locate` returns the nearest `t` and the signed distance to the path (positive to the left).

For the test wall: length 6.283185 m; plan area 1.884956 m²; volume 5.654867 m³; layer areas 0.644026, 0.628319 and 0.612611 m² from the outside.

### 4. Openings in a curved wall

A hosted object (door, window, opening) is straight (proposal 0004). In a curved wall:

1. The application gives the engine the position `s` on the path (as `t`, or as a point `locate` snaps to the path) and the opening's width *w*.
2. The engine finds two points on the path, one each side of `s`, whose straight distance (the chord) is *w*. They are at equal path lengths from `s`. Both ends of the width lie on the path.
3. The hosted object's frame has its origin at the middle of the chord, its x axis along the chord, y to the left of the chord and z up. This is the frame the engine already gives (`Evaluated::frame`). The middle of a 1.0 m opening in the test wall, halfway along, is √(4² − 0.5²) = 3.968627 m from the centre of the arc, not 4 m.
4. The void the object gives back is a prism with parallel sides along y. The engine extends it along y, both ways, until it passes right through the wall, so the object does not need to know how curved the wall is. The hole has parallel sides, not radial ones, and the wall solid is cut square to the chord. Layers are hatched where the wall is cut (decision 0028); nothing turns into the reveal.
5. The host values (`host.thickness`, `face_front`, `face_back`, `core_front`, `core_back`, the layers) are measured along y from the chord plane at the middle of the chord. At the middle of the chord the path is not on the chord plane: it is the *sagitta* away from it, on the side the arc bulges to. The engine moves every offset by the sagitta, so each is the distance from the chord plane to that face (or core face) at the middle of the chord. `host.thickness` stays the wall's real thickness. A door whose seat is `core_front` and the like therefore sits where the core really is at the middle of its width. A seat of `axis` means the chord plane (the issue's expectation); the door then sits the sagitta (0.0314 m for the test opening) off the path.

For the test wall, a 1.0 m opening halfway along removes 0.300788 m² of plan area (the strip of the band between the two parallel sides; a 1.0 m opening in a straight wall of the same thickness would remove 0.3 m²).

An opening whose chord ends do not both lie within the wall's length, or whose width is larger than the chord that the arc allows (a chord longer than the diameter of the arc), is refused by the engine; a check names it. An opening that straddles two path segments is allowed: it is placed by the same chord rule, over the chain.

### 5. Joins (proposal 0006)

Meetings are found as before: a path end within 1 mm of another wall's path. The directions used are the tangents at the meeting point.

- **L join.** The two walls are split along the line through the corner point that halves the angle between their tangents, pointing away from the corner. The split line is straight; each wall's plan shape is trimmed by it. A curved face meets the split line at the exact intersection.
- **T join.** The meeting wall runs into the other wall and stops at its far face. For a curved through-wall the far face is a curve: the meeting wall is trimmed by that exact face.
- **Crossings.** The wall placed first runs through, as before.
- **Walls that touch tangentially, or overlap along an arc,** are an ordinary overlap: the first one runs through, with a check warning.

All results are computed as regions bounded by exact lines and arcs. The engine must support exact intersection and difference of regions with arcs.

### 6. Elevations and sections

The elevation of a curved wall is its development seen from outside (decision 0024): the visible face is the outer curved face, drawn with its true projection. Sections cut a curved wall as they cut any solid; the cut band's layers are hatched.

### 7. IFC export

A curved wall exports as `IfcWall` with a swept area solid along an axis made from `IfcCompositeCurve` of `IfcPolyline` and `IfcTrimmedCurve` segments (arcs on `IfcCircle`); free curves (slice 2) as `IfcIndexedPolyCurve` with arc segments where possible, or `IfcBSplineCurveWithKnots`. `IfcMaterialLayerSetUsage` stays as for straight walls *(status: to_verify against IFC 4.3: layer usage on a curved axis)*.

## Drawbacks

- The wall's plan shape is no longer a polygon, so every wall computation (joins, openings, quantities) needs exact arc geometry in the region library. This is the largest piece of work for opo-rs; decision 0029 already requires exact arcs for other operations.
- A hole with parallel sides in a curved wall is not radial. Its layer bands are cut at an angle, and that angle grows with the width and the tightness of the arc. This is the same compromise other tools make.
- Free curves are far more work than arcs because their offsets are not exact curves.

## Alternatives considered

- **Approximate an arc with a polyline of short segments.** Rejected: it breaks decision 0029 (exact geometry) and gives wrong quantities and many extra edges.
- **A new archetype for curved walls.** Rejected: the wall archetype already names arcs and curves; only the slot type is too narrow.
- **Radial openings** (the hole follows the radius). Rejected: doors and windows are straight objects (proposal 0004), and the issue asks for parallel sides.
- **Place the opening by its middle on the path**, not its ends. Rejected: the issue's expected middle, 3.968627 m, comes from the ends on the path.

## Conformance tests

New fixtures under `conformance/` (an `IfcWall` template with the new `path` slot and the quarter-circle values). With tolerance 1e-6 for exact items:

- **Quarter circle**, R = 4 m, centred wall, 0.3 m thick, 3 m high, three layers of 0.1 m: face radii 3.85 and 4.15 m; path length 6.283185 m; plan area 1.884956 m²; volume 5.654867 m³; layer areas 0.644026, 0.628319, 0.612611 m².
- **Opening:** a 1.0 m wide opening halfway along: middle 3.968627 m from the centre; plan area removed 0.300788 m²; a 0.9 m door in a wall of radius 2 m: middle 1.948717 m from the centre (√(2² − 0.45²)).
- **Path queries:** `point_at(path, 0.5)` at radius 4 on the 45° line; `locate` of a point off the arc returns the nearest `t` and the signed distance.
- **Mixed path:** a line, then a tangent arc, then a line: length is the sum; the plan outline has no gap or overlap at the tangent joints.
- **Kinked path:** a line meeting an arc at an angle: a mitre at the kink, as for a polyline.
- **Tight arc:** R = 0.1 m, wall 0.3 m thick: a valid solid with an inner corner at the centre; plan area equals the formula for the annular sector with inner radius 0.
- **Circle:** a closed circle, R = 4 m, 0.3 m thick: one closed wall, no ends; plan area π(4.15² − 3.85²) = 7.539822 m².
- **Joins:** an L between a curved wall and a straight wall; a T where a straight wall meets a curved wall (it stops at the curved far face); a T where a curved wall meets a straight wall; two curved walls at an L; a crossing. In each case, no gap or overlap between the plan shapes.
- **Refused:** a self-crossing path; an arc whose ends are not at one radius; an opening wider than the arc allows.

## Open questions

1. **Free curves.** The offset of a NURBS curve is not a NURBS curve. Options: (a) offset by a fitted NURBS within a stated tolerance (say 1e-6 m) and say so in the spec; (b) refuse free curves and offer only arcs. *Recommendation: ship arcs and chains of lines and arcs first (slice 1). Specify free curves in a later proposal with a fitted offset and a tolerance of 1e-6 m, so quantities still agree between applications.* An application that has a free curve may fit it with arcs (biarcs) in the meantime.
2. **Tight arcs.** The proposal makes the inner face collapse to a point (a pie wedge). Another reading is to keep the swept region, which also covers the far side of the centre. *Recommendation: the wedge. It is simple, valid and matches the issue ("only that the solid is valid").* The check warning tells the user.
3. **Opening width as chord or as arc length.** The issue's numbers use the chord. *Recommendation: chord.* The hosted object's `width` is its straight width everywhere.
4. **Host offsets in the chord frame (§4, point 5).** Adding the sagitta keeps a door seated at `core_front` where the core really is at the middle of the opening. Alternative: measure offsets from the path and leave the door to cope. *Recommendation: add the sagitta; it also answers the open question in proposal 0004 (is the offset along the local normal enough for a curved wall: yes, in the chord frame, without the door needing the curve).*
5. **`t` along a mixed path.** Fraction of the whole length (as now) or per segment. *Recommendation: fraction of the whole length.*
6. **Closed paths and the start point.** For a circle, where does `t` = 0 lie? *Recommendation: the path's first point; the user's start point is kept.*
