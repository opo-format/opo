---
stage: 1          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/library#146"
spec_version: "0.2"
---

# 0015. Exact curved sweeps: stairs, railings and beams along arcs

## Summary

Three small additions let a recipe build exact solids that follow a curve: (1) `sweep` and `revolve` return **exact** solids along lines and arcs, as decision 0029 already promises; (2) `revolve` gets an optional `rise`, a screw motion, so a profile can climb while it turns (the soffit of a curved stair, a spiral stair, a helical handrail); (3) a new curve helper, `sub_curve(curve, from, to)`, cuts a stretch out of a curve, so one tread is one stretch of the walkline. Splines are not part of this slice. Nothing here changes the curve value of proposal 0012.

## Motivation

`library#146` asks for stairs along an arc: treads of equal depth along the walkline, edges square to it, sides as true curves, a smooth underside, and a check for treads that get too narrow. `opo#65` asks for curved beams and railings: "a sweep along arcs with an exact result is probably the main part". Today:

- The curve value of proposal 0012 is in the spec, and `sweep` accepts it, but the engine answers a sweep along an arc with "no exact geometry yet" (decision 0029: a mesh never stands in).
- `revolve` is listed in decision 0029 as "to follow".
- The stair templates draw one block per step and a loft underside through straight segments. A loft between sections is faceted along an arc.
- An exact arc of a walkline can already be cut into treads with `band` and `arc`, but only by writing the angles of each tread by hand, and the walkline of a drawn stair is a curve value, not an arc.

Test case from `library#146`: a quarter circle with a radius of 3 m, 0.5 m on each side of the walkline, a rise of 3 m, 17 risers and so 16 treads.

## Design

All lengths are metres, angles degrees (decision 0005). "Exact" is as in decision 0029.

### 1. `sweep` is exact along lines and arcs

`sweep(profile, path, [roll])` keeps its meaning (spec §4.5, proposal 0012 §3: the frame is carried along the path by parallel transport). New: when every piece of `path` is a line or an arc, the result is an exact solid.

- A **line** piece is the profile extruded along the piece.
- An **arc** piece is the profile **revolved** about the axis through the arc's centre, square to the arc's plane, by the arc's angle. This is exact because parallel transport along a circle is a rotation about that axis.
- Where two pieces meet with different tangents, each piece is cut by the bisecting plane (as in proposal 0012 §3). A line running into an arc with the same tangent needs no cut.
- A path with a spline piece is refused with the usual "no exact geometry yet" error, naming the step. See open question 1.

The solid is described as a list of pieces, an **extrusion** or a **revolution** (profile, axis, angle, and rise, see §2), which is the exact model the engine already has for extrusions. The volume is the profile's area times the length of the path through the profile's centroid (already in spec §4.5); it is exact for these pieces.

### 2. `revolve` is exact, and may climb

`revolve(profile, center, axis, angle, [segments], [rise])`. The profile is turned about the axis through `center` by `angle`. The existing arguments keep their meaning, and `segments` stays a display hint (decision 0022).

New optional argument `rise` (metres, default 0): the profile also moves along the axis, by `rise` over the whole angle, in proportion to the turn (a screw motion). A positive `rise` moves it in the direction of `axis`. With `rise` 0 the solid is a revolution, as now.

The profile must not touch itself as it climbs: for a full turn, `rise` must be larger than the height of the profile along the axis. The engine refuses a solid that overlaps itself, naming the step.

**Volume.** A planar profile that lies in a plane through the axis keeps its area *A* and the distance *r*c of its centroid from the axis. The part of the motion along the axis lies in the plane of the profile, so it sweeps no volume, and

> volume = *A* · *r*c · *angle* (angle in radians), with or without `rise`.

When the profile is not in a plane through the axis (a profile square to a climbing path), the volume is *A* times the length of the path through its centroid, as for any sweep.

### 3. `sub_curve`

`sub_curve(curve, from, to)` returns the part of `curve` between the lengths `from` and `to` measured from its start (metres, `0 ≤ from < to ≤ length(curve)`). Lines stay lines, arcs stay arcs with the same centre and radius, and the result keeps the direction of travel. It is an exact curve (decision 0029). It joins the curve queries of §4.5 and the FEEL function list of §4.4 (it also works in a recipe argument, where a curve value is accepted).

`for_each` then gives one stretch per tread (going 0.294524 m, the walkline's length divided by 16):

```yaml
treads:
  op: for_each
  args:
    items: "1..16"
    do: "extrude(band(sub_curve(walkline, (each - 1) * going, each * going), 0.5, -0.5), tread_top - tread_thick, tread_top)"
```

(`band`'s ends are square to the path, so the front and back edge of a tread are square to the walkline, as the issue asks. The `from` and `to` of `extrude` are heights, as now.)

### 4. What the stair templates can then do (non-normative)

- **Treads.** One exact extrusion per stretch of the walkline, as above. A tread on an arc has two arcs and two straight edges, and the tread depth on the inner and outer side is the angle times the radius of that side.
- **Soffit.** For a stair along an arc, the waist slab is a `revolve` of its radial cross-section (a rectangle: the width of the stair by the vertical thickness) about the axis through the arc's centre, with `rise` equal to the total rise of the flight. The soffit and the top face are exact helical surfaces, with no faceting.
- **Spiral stairs** (`library#146` third part): the same `revolve` with the angle of the tread, one per tread, and a handrail as a round profile revolved with `rise`.
- **Handrails** and railings on arcs: `sweep` of the rail profile along the curve (`opo#65`).
- **Narrow treads:** `inner_going = inner_radius * angle`, a plain formula. No new function.

### 5. IFC

An extrusion is an `IfcExtrudedAreaSolid`; a revolution with no `rise` is an `IfcRevolvedAreaSolid`; an arc sweep is a chain of both. A revolution with `rise` has no IFC 4.3 solid of its own. It is exported as an `IfcSectionedSolidHorizontal` over an `IfcIndexedPolyCurve` or as an advanced B-rep with B-spline surfaces *(status: to_verify: which of the two viewers read best; the choice is the exporter's and does not change the OPO file)*. See open question 2.

## Schema and engine impact

- **Schema** (`schema/0.1/recipe.json`): `revolve` gains the optional `rise`; `sub_curve` joins the function names if the schema lists them. No new operation name. No change to `opo::parameters`.
- **Spec:** §4.5 (`sweep` is exact for lines and arcs; `revolve` and `rise`), the curve queries list, and the FEEL function table of §4.4 (`sub_curve`).
- **opo-rs:** a revolution body next to the extrusion in `opo-recipe` (`exact.rs`); `sweep` along lines and arcs builds extrusions and revolutions; `sub_curve` in `opo-feel` (`curve.rs`); the volume formulas above; the check for a self-overlapping climb. The engine already knows arcs as rational degree-2 curves (decision 0029), and a revolved arc is a rational surface of revolution, so no new curve type is needed. `opo-ifc` writes the solids of §5.
- **Library (later, separate pull requests):** `stair-walkline` accepts curve segments; a curved flight and `stair-spiral` use the above. Out of this proposal.

## Drawbacks

- A body that is a screw motion has no IFC solid of its own, so IFC export goes through a B-rep or a sectioned solid. Viewers that read only extrusions show less.
- `revolve` with `rise` can overlap itself; the engine must check it.
- Treads from `sub_curve` and `band` are correct for a flat walkline. A walkline that climbs (a ramp) needs the treads placed at heights by the template, as today.

## Alternatives considered

- **A `helix` curve segment** (centre, radius, angle, rise) for the path of a `sweep`. It reads well, but a helix is not a rational curve, so decision 0029 ("NURBS only") would need an exception with a tolerance. The screw motion of `revolve` has an exact volume and no exception. A helix segment can come later if a sweep of a profile square to a climbing path is needed.
- **A `stepped_sweep` operation** that cuts the path in steps by itself. It would hide the loop that `for_each` and `sub_curve` already give, and it would only serve stairs.
- **Loft through radial sections** (proposal 0003). Faceted along the arc; it needs many sections for a smooth look and it is not exact.
- **Angles written by hand** (`arc` with `start_angle`, `end_angle` per tread). Works for one arc, not for the walkline as a curve value with lines and arcs.

## Conformance tests

Fixtures use the objects in `examples/`; areas and lengths within 1e-9, volumes within 1e-6 (exact solids). All numbers are geometry, not norm values.

| Case | Expected |
|---|---|
| Beam 0.2 × 0.4 m on a quarter circle of radius 4 m, centred on its path, `sweep` | length 6.283185 m, volume 0.502655 m³ (0.08 m² × 6.283185 m); body is one revolution |
| The same by `revolve`: rectangle 0.2 × 0.4 m, its centre 4 m from the axis, 90° | volume 0.502655 m³ (0.08 × 4 × π/2) |
| Line, then a tangent quarter arc of radius 2 m, then a line, profile 0.1 × 0.1 m, line pieces 1 m | length 5.141593 m, volume 0.051416 m³; three pieces, no cut at the tangent joints |
| `sub_curve` of a quarter circle of radius 3 m, from 0 to 0.294524 m | an arc of 5.625° (π/32), same centre and radius; length 0.294524 m |
| Treads of the issue: radius 3 m, 0.5 m each side, 16 treads of 5.625° | each tread plan area 0.294524 m²; all 16: 4.712389 m²; depth on the walkline, inner and outer side 0.294524, 0.245437 and 0.343612 m |
| The same treads, 0.04 m thick | volume of one 0.011781 m³ |
| Riser of the same stair | 3 m / 17 = 0.176471 m |
| Waist slab of the same stair: rectangle 1.0 m wide by 0.15 m, centre 3 m from the axis, `revolve` 90° with `rise` 3 m | volume 0.706858 m³ (0.15 × 1.0 × 3 × π/2) |
| Spiral tread: sector between radius 0.05 and 0.8 m, 24° | plan area 0.133518 m² (π × (0.8² − 0.05²) × 24/360) |
| Handrail helix: round profile of radius 0.02 m, centre 0.75 m from the axis, 336°, `rise` 2.8 m | volume 0.005527 m³ (π × 0.02² × 0.75 × 5.864306) |
| Invalid: a climbing revolve whose profile is taller than the rise per turn; `sub_curve` with `from` ≥ `to` or beyond the length; a sweep along a spline | refused, with the step named |

## Open questions

1. **Splines.** Arc and line paths are exact. A sweep along a spline needs an exact form for the swept surface; offsets and frames of a NURBS are not NURBS. *Recommendation:* leave splines out of this proposal and refuse them with the usual error; a later proposal can set a fitted form with a stated tolerance (as in proposal 0013, question 1).
2. **IFC form of a climbing revolution.** *Recommendation:* the exporter chooses (sectioned solid first); the OPO file only says "revolve with rise", so the choice can change without a new version.
3. **Helix as a path.** *Recommendation:* not now (see alternatives); add a `helix` segment only if a sweep square to a climbing path is asked for.
4. **Vertical thickness of the waist slab.** A radial cross-section has one vertical thickness for every radius, so the thickness square to the slope is smaller on the inner side than the walkline value. *Recommendation:* the template states the thickness at the walkline (`t / cos(pitch)`) and says so.
