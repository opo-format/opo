---
stage: 1          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/library#153"
spec_version: "0.2"
---

# 0016. Curve helpers: `bounds` and `offset`

## Summary

Two functions on curve values and regions, both exact: `bounds(shape)` gives the box around the true outline (not around its control points), and `offset(shape, distance)` gives the outline moved a fixed distance square to itself. Lines stay lines and arcs stay arcs. Together they let a window, an opening or a drawn profile (proposal 0012) use an outline with arcs: fix its width and height, its justification and roll, and a frame of equal width all round. Free curves (splines) are out of this slice.

## Motivation

Proposal 0012 put arcs into drawn inputs. Two library requests then stopped for the same two missing helpers:

- **Round and arched windows and openings** (`library#153`). `window-casement` and `IfcOpeningElement` take an `outline`. With arcs it must give the opening width and height from the true curve, check `fits_host`, and draw the frame "the same width all round, measured square to the outline", with the glass and the `surround` inside it as true curves.
- **A drawn profile for columns and beams** (`library#149`). Justification and roll "from the box around the outline"; arcs "could come with `opo#65`".

Neither can be done with the functions of proposal 0012 (`area`, `perimeter`, `length`, `point_at`, `divide`). The width of an arched outline is not the width of its points: the top of a half circle lies on an arc, not on a point of the list. And an inner frame outline is not the outline scaled: a scaled rectangle with a half circle on top changes the width of the frame at the sill and at the sides.

## Design

All lengths are metres (decision 0005). Arguments may be curve values (proposal 0012 §1), the result of `region`, `polygon`, `circle` or `band`, or a list of them.

### 1. `bounds(shape)`

Returns a context with the axis-aligned box around the **true** curves of `shape`:

```
{ min: [x, y], max: [x, y], size: [width, height], centre: [x, y] }
```

(`[x, y, z]` for 3D curves.) The extremes are found on the curve itself:

- a line: its end points;
- an arc: its end points, and the points at 0°, 90°, 180° and 270° that the arc passes through;
- a spline: the roots of the derivative of each coordinate, to 1e-9 m. (The control polygon is not the box.)

For a region, the box of its outer boundary (holes lie inside it). For a list, the box of all of it. A shape with no curve in it (an empty region) is an error. The box is in the coordinates of the slot or step, not turned to the outline.

### 2. `offset(shape, distance)`

Returns the outline moved by `distance`, square to itself.

- **Closed curve or region.** A positive distance grows the shape (the outline moves outwards), a negative one shrinks it. The result is a closed curve or a region of the same kind. The outer boundary moves outwards and the holes of a region move so that the region grows (a hole shrinks).
- **Open curve** (as `band`). A positive distance moves to the left of the direction of travel. The result is an open curve.

**Pieces.** A line moves along its normal. An arc moves to an arc about the same centre: its radius *R* becomes *R* + *d* where the outline moves away from the centre, *R* − *d* where it moves towards it (the rule of `band`, spec §4.5). A circle likewise.

**Corners.** Where two pieces meet at a corner, the offset pieces are:
- *cut to their intersection* where they overlap (the inner side of a corner): always;
- on the open side (the outer side of a corner), *extended to their intersection* (a sharp corner, as `band` mitres lines) when the optional argument `join` is `"mitre"` (the default), or *joined by an arc of radius `|distance|` about the corner* when `join` is `"round"`.

A joint where the two tangents agree (a line running into an arc) stays smooth.

**Collapse.** Where an offset piece would have no length or no radius (an arc with *R* − *d* ≤ 0), it vanishes; parts of the outline that turn inside out are cut away (the true parallel outline). A shape that has no area left gives an empty region and a check warning; it is not an error, so a frame wider than half the opening can be reported by a check. Offsets of regions may split into several regions.

**Splines** are refused with the usual "no exact geometry yet" error (decision 0029), as the offset of a NURBS curve is not a NURBS curve (proposal 0013, question 1).

### 3. Use in templates (non-normative)

```yaml
opening_box:    "bounds(outline)"
opening_width:  "opening_box.size[1]"
opening_height: "opening_box.size[2]"
inner_outline:  "offset(outline, -frame_width)"
glass_area:     "area(inner_outline)"
```

`fits_host` compares `opening_box` with the host's width and height. The drawn profile of a column or beam takes its justification and roll from `bounds(profile_outline)`.

### 4. Recipe operations

The same two functions are recipe operations with the same names, so a step can build the frame as `difference(region(outline), region(offset(outline, -frame_width)))`. In a recipe argument they may be called inline, like `circle(...)`.

## Schema and engine impact

- **Schema** (`schema/0.1/recipe.json`): `offset` and `bounds` join the operation names, with arguments `shape`, `distance`, [`join`] and `shape`. Their FEEL form is added to the function list.
- **Spec:** §4.4 (FEEL functions `bounds`, `offset`) and §4.5 (curve queries: "offset (planned)" and "fillet, offset of regions" leave the planned lists; the rules above).
- **opo-rs:** `opo-feel` (`curve.rs`) already holds lines, arcs and splines and extracts them for `area`/`length`; `bounds` is arc and spline extremes there. The offset of lines and arcs goes next to `band` in `opo-recipe` (`curve_ops.rs`), which already offsets arcs; the new part is closed loops and the corner rule. Regions stay exact (`Profile`, decision 0029).
- **Library (later, separate pull requests):** `window-casement`, `IfcOpeningElement` and the drawn profile of `IfcColumn`, `IfcBeam`, `IfcMember` (`library#153`, `library#149`).

## Drawbacks

- Two more functions for every implementation. Offsetting a loop with collapse and splitting is the largest part: it is a small polygon-offset algorithm done on lines and arcs.
- The offset of a spline is not available, so a frame around a free-curve outline has to wait.
- `bounds` is of the axes, not of the outline's own direction. A window turned 30° needs its width taken in its own frame, before it is turned.

## Alternatives considered

- **Scale the outline** for the inner frame edge. Wrong for any outline that is not a circle: the frame width changes round the opening.
- **`inset(shape, d)`** as a second function for the inward case. Rejected: a sign of the distance is enough and matches `band`.
- **`bounds` from the points of the curve** (control points). Wrong for arcs and splines; the issue's arched window would be 1.2 × 1.0 m instead of 1.2 × 1.6 m.
- **A rounded corner (`fillet`) instead of `join: "round"`.** Fillet is a different operation (it changes the outline). It stays planned.

## Conformance tests

New cases; areas and lengths within 1e-9. The numbers are those of `library#153` and `library#149` and are geometry, not norm values.

| Case | Expected |
|---|---|
| `bounds` of a circle, diameter 1 m, centre (0.5, 0.5) | min (0, 0), max (1, 1), size 1 × 1 |
| `bounds` of the round arch: straight sides 1.2 m apart up to 1.0 m, half circle of radius 0.6 m on top (an arc through (0.6, 1.6)) | min (0, 0), max (1.2, 1.6), size 1.2 × 1.6; the highest point is on the arc, not a listed point |
| `bounds` of a pointed arch: width 1 m, straight sides to 1.0 m, two arcs of radius 1 m centred on the opposite springing point | size 1 × 1.866025 (apex √3/2 = 0.866025 above the springing) |
| `bounds` of a stadium: straight sides 0.4 m long, end caps of radius 0.1 m | size 0.6 × 0.2 |
| `bounds` of a quarter circle of radius 1 m from 90° to 180° | min (−1, 0), max (0, 1) |
| `offset(circle of diameter 1 m, −0.07)` | circle of radius 0.43 m; `area` 0.580880 m² |
| `offset(round arch, −0.07)` | closed curve of 2 lines, 1 arc (radius 0.53 m) and the sill; `area` 1.427037 m² (1.06 × 0.93 + π × 0.53² / 2) |
| Round arch: area of the hole, and taken out of a 0.2 m wall | 1.765487 m², 0.353097 m³ (before the offset) |
| `offset(rectangle 1.0 × 2.0 m, −0.3)` | rectangle 0.4 × 1.4 m, area 0.56 m² |
| `offset(rectangle 1.0 × 2.0 m, 0.1)` with `join: "mitre"` and `"round"` | areas 2.64 m² (1.2 × 2.2) and 2.631416 m² (2 + 6 × 0.1 + π × 0.1²) |
| `offset(rectangle 1.0 × 2.0 m, −0.5)` and `offset(circle of radius 0.5 m, −0.5)` | empty region, with a warning |
| `offset(open arc of radius 3 m, 0.5 m)` to the left of a counter-clockwise arc | arc of radius 2.5 m, same centre and angles |
| Drawn profile with arcs (the stadium above), column 3 m high | area 0.111416 m², volume 0.334248 m³; justification from `bounds` |
| Invalid: `offset` of a spline; `bounds` of an empty region | refused, with the step named |

## Open questions

1. **Sign of the distance on closed shapes.** Positive grows the shape. `band` uses "left of travel", which for a counter-clockwise loop is inwards. *Recommendation:* growth for closed shapes (it is what drawing programs do), left of travel for open curves, and say both in the spec.
2. **Default corner join.** *Recommendation:* `mitre`, as `band`; `round` on request.
3. **Splines.** *Recommendation:* arcs and lines now; a fitted offset with a stated tolerance of 1e-6 m in a later proposal, together with proposal 0013's free curves.
4. **`bounds` in a turned frame** (the box of the outline in its own axes). *Recommendation:* no; the template builds the outline before it turns it.
5. **Return value as a context.** `bounds(x).size[1]` needs FEEL contexts with path access; the evaluator has contexts already. *Recommendation:* keep the context, as it reads better than four numbers.
