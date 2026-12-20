---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/opo#65"
spec_version: "0.2"
---

# 0012. Arcs and curves in drawn inputs

## Summary

A drawn input (a slab's `boundary` and `holes`, a beam's or railing's `path`, a curtain wall's `baseline`) can be made of lines, arcs and free curves, not only straight lines between points. A new **curve value** describes them. Recipes, formulas (area, perimeter, length), the validity check and the sweep along a path all work on the true curve. Walls along curves are not part of this proposal.

## Motivation

Architects draw slabs with rounded corners, round balconies and round holes, curved beams and curved railings and curtain walls. Today `boundary`, `holes` and `path` are point lists with straight lines between them. The recipe operations already make exact arcs and circles, and decision 0029 hands applications exact curves (NURBS; arcs as rational degree 2), so what is missing is the input and the operations on it (opo-format/opo#65).

Existing text points at the gap: `spec/objects/archetypes.md` says the `linear` archetype takes "line, polyline, arc or curve"; proposal 0001 says arc baselines come later; proposal 0008 leaves arcs out of end cuts and bends.

## Design

### 1. The curve value

A **curve** is a list of segments that join end to end. It is open or closed according to the slot. Points are `[x, y]` in plan slots and `[x, y, z]` in 3D slots.

```yaml
boundary:
  start: [0, 0]
  segments:
    - line: {to: [5, 0]}
    - arc:  {through: [5.707107, 0.292893], to: [6, 1]}   # a rounded corner
    - line: {to: [6, 4]}
    - line: {to: [0, 4]}
  closed: true
```

| Segment | Fields | Meaning |
|---|---|---|
| `line` | `to` | straight line from the end of the previous segment |
| `arc` | `through`, `to` | the circular arc from the previous end, through the given point, to `to`; less than a full turn |
| `spline` | `controls`, [`weights`], [`degree`], `to` | a NURBS curve from the previous end through its control points to `to`; `degree` default 3; clamped uniform knots; `weights` default 1 |

A circle is a closed curve with one item, `circle: {centre, radius}`. An arc through three points is used rather than a centre and angles because dragging a point never leaves the arc undefined, and it works the same in 3D.

A plain point list stays valid as shorthand for a curve of lines. Every existing object keeps working.

Control points rather than fit points keep the meaning exact and free of an interpolation method. An application that draws through points converts them to control points on save.

### 2. Slot types

`polygon` and `polygon_list` (slab `boundary` and `holes`) become `curve_loop` and `curve_loop_list`; `polyline` and `polyline3` (wall `path`, beam, member and railing `path`) become `curve` and `curve3`. The old names stay as aliases that accept straight segments only. Validity rules for loops:

- closed; no two segments touch except neighbours at their shared end (this includes tangent touching);
- every hole lies inside the boundary and does not touch it or another hole by less than 1 mm;
- an arc must not be a straight line; a `through` point on the line between the ends is an error.

The self-crossing check uses the true curves: line against line, arc and spline by subdivision to 1e-9 m.

### 3. Recipe operations

- `region` (new): a closed curve value, or a list, to a 2D region; holes through `difference` as today. `polygon` stays for point lists.
- `polyline`, `path3` and `band` accept a curve value. `band` offsets arcs as arcs and joins lines to arcs with the existing mitre rule where the segments are not tangent.
- `boundary_curves` returns the true segments. A plan of a round slab is drawn as an arc, not as a polygon (decision 0029: no meshes).
- `sweep` along a curve gives an exact solid.

**Frame of a sweep.** The profile's `u` and `v` axes are carried along the path by parallel transport. At the start, `v` is world up (+z) projected square to the path; if the path starts vertical, `v` is +y. `roll` is added to that. For a path in a horizontal plane, `v` stays up. For a path in a vertical plane (an arch), `v` stays in that plane. This matches the IFC fixed reference where that is defined, and still works where the path turns vertical.

**Bends and ends.** Where two segments of a path meet and their tangents differ, the pieces are cut by the plane that bisects the tangent directions, as in proposal 0008. A joint with the same tangent (a line running into an arc) needs no cut. The end cuts of proposal 0008 apply to the first and last tangent. The 150-degree limit applies to the angle between the tangents.

### 4. Formulas

New FEEL functions on curve values, replacing hand-written sums of points in the templates:

| Function | Result |
|---|---|
| `area(loop)` | area of the region inside a closed curve; hole areas are subtracted by the template |
| `perimeter(loop)`, `length(curve)` | length along the true curve |
| `point_at(curve, s)` | point at length `s` from the start |
| `divide(curve, n)` | `n + 1` points at equal length along the curve |
| `count_by_spacing(curve, max)` | smallest number of equal bays no longer than `max` |

For arcs the area uses the circular segment between chord and arc, r²(θ − sin θ)/2. Splines are integrated to 1e-9 relative. The `IfcSlab` template then writes `gross_area: area(boundary)` and `perimeter: perimeter(boundary)`.

### 5. Railings

Rails follow the curve as exact sweeps. Posts stand at `divide(path, count_by_spacing(path, max_post_spacing))`, so bays are equal along the **curve**. Balusters fill each bay the same way. Each post is turned to the tangent at its point. (Proposal 0001's `layout` operation measures along the curve for curved paths.)

### 6. Curtain walls

Proposal 0001's `grid` accepts a curve `baseline`. Mullion lines stand at equal lengths along it, each turned to the local normal. Panels are flat, with a straight transom between two mullions: a panel is the chord between two mullion axes, not a curved piece. Curved glass is left for later.

### 7. Walls along curves

Not here. A curved wall needs joins (proposals 0006 and 0007) and openings (proposal 0004) on a curved path, and its layers become offsets of the curve. The wall `path` slot should accept the `curve` type as soon as the first proposal for it exists, and nothing here stops that.

### 8. IFC

Curves export as `IfcCompositeCurve` of `IfcTrimmedCurve` (on `IfcCircle`) and `IfcBSplineCurveWithKnots`. Slabs use `IfcArbitraryClosedProfileDef` and `IfcArbitraryProfileDefWithVoids`. Beams and members use `IfcFixedReferenceSweptAreaSolid`; where the frame cannot be given as a fixed reference (non-planar paths) the exporter uses `IfcSectionedSolidHorizontal` or an advanced B-rep.

## Schema and engine impact

- **Schema** (`schema/`): a `curve` value type; slot types `curve`, `curve3`, `curve_loop`, `curve_loop_list`, with the old names as aliases. No change to `opo::parameters`.
- **Spec:** §4.3 (slots), §4.5 (operations, `region`, `sweep` frame), §4.4 (the FEEL functions) and the archetypes' inputs.
- **Templates (library):** `IfcSlab` slots and formulas; `IfcBeam`, `IfcMember` and the railing and curtain-wall objects take curve paths. Separate pull requests, one object each.
- **opo-rs:** a curve type in `opo-model`; segments in the exact model of `opo-recipe`; sweep along arcs and NURBS with parallel transport; self-intersection check; the FEEL functions; `boundary_curves` keeps arcs. The exact types for arcs and NURBS exist already (decision 0029).

## Drawbacks

- A larger input value than a point list, and more code in every implementation: a sweep along a curve, area by integration, intersection tests for arcs and splines.
- Applications that sketch with other curve types (ellipses, fit-point splines) convert them to arcs and NURBS on save.
- The tessellation hint `segments` still only affects display (decision 0022), so volumes of curved solids compare within a tolerance in the suite.

## Alternatives considered

- **Bulge per point** (`[x, y, b]`): compact, but 2D only and awkward for 3D paths.
- **Centre, radius and angles for arcs:** matches the `arc` recipe operation but breaks when the end point is dragged.
- **Fit points for splines:** needs a fixed interpolation method that every implementation must reproduce.
- **Arcs only now:** smaller. Splines are still on the NURBS the engine already has, and the issue asks for curves.

## Conformance tests

New cases, areas and lengths within 1e-9, volumes within 1e-6 (exact); the 0.03 tessellation tolerance applies only to mesh items.

| Case | Expected |
|---|---|
| Round slab, radius 3 m, default layers (0.29 m thick) | 28.274334 m², 8.199557 m³ |
| The same with a round hole of radius 0.5 m | 27.488936 m², 7.971791 m³ |
| Rectangle 6 × 4 m, one corner rounded at radius 1 m | 23.785398 m² |
| Plan edges of the rounded rectangle | 4 lines and 1 arc, none as a chain of short lines |
| Beam 0.2 × 0.4 m on a quarter circle of radius 4 m, centred on its path | length 6.283185 m, volume 0.502655 m³ |
| Railing on a half circle of radius 2 m, posts at most 1.2 m apart | length 6.283185 m, 6 bays of 1.047198 m along the curve, 7 posts at 30° steps |
| Curtain wall on a quarter circle of radius 10 m, 10 columns | 11 mullion lines, flat panels, 1.569182 m between mullion axes |
| Spline loop (a closed degree 3 curve) | area and perimeter against an independent calculation, to be added with the case |
| Arch beam in a vertical plane with a vertical start | profile stays in the plane; volume = area × length |
| Invalid: boundary that crosses itself through an arc; hole touching the boundary; arc with its middle point on the chord | refused, with the slot named |
| Old point lists | unchanged results for every existing case |

The numbers are those of the issue, and agree with area = πr², π·r for half circles, and the chord 2r·sin(4.5°) = 1.569182. They are geometry, not norm values.

## Open questions

1. **Arcs only, or arcs and splines in the first step?** *Recommendation:* both in the format (the engine already has NURBS), but conformance for splines may follow after arcs, in the same proposal stage.
2. **Sweep frame.** Parallel transport as above, or the IFC fixed reference only (which fails where the path turns vertical, as at the springing of a round arch)? *Recommendation:* parallel transport, with the exporter picking the IFC form.
3. **Minimum clearance between a hole and its boundary.** The text says 1 mm. *Recommendation:* keep 1 mm, as for wall meetings in proposal 0006.
4. **Curved panels in curtain walls, and balusters that follow the curve?** *Recommendation:* later, by their own proposal; flat panels meet the issue's tests.
5. **Rounded corners as an operation** (`fillet`, planned in the spec) or only in the drawn curve? *Recommendation:* the curve only. Applications fillet while sketching.
6. **Should the old slot names be removed at the next spec major?** *Recommendation:* keep the aliases; they cost nothing.
