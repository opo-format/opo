---
stage: 1          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/library#145"
spec_version: "0.2"
---

# 0017. Exact solid difference: holes and level edges in sloped slabs

## Summary

`difference(a, b)` also works on solids: it returns the solid `a` with the solid `b` cut away. The engine keeps it as an exact boolean, never as a mesh (decision 0029), and gives its volume. A sloped slab can then have holes cut straight down, and a **level** edge on its low side (a horizontal underside), both with exact quantities. The operation is general: any object may subtract one solid from another.

## Motivation

`IfcSlab` has a slope (`library#145`, first part merged in `library#165`): angle and direction, layers square to the slope, and plumb or square edges. Two things are missing, and both are a solid cut from a solid:

- **Holes.** They are counted in the net area and volume, but the 3D model has none, and the template says so in a warning. The recipe `difference` is for 2D regions only, and spec §4.5 lists "solid difference" as planned. The sloped slab is a loft of two sections, so there is no flat face to cut in 2D.
- **A level edge.** At the low edge of a sloped slab the underside is cut horizontal. In VisualARQ 3.2 only the low edge gets the level underside; the high edge stays upright (the maintainer's comment on the issue, which this proposal follows).

Decision 0029 already has the exact model: its solids are "extrusions of such areas and unions and differences of solids", and `opo-recipe` has a `Difference` body. What is missing is the recipe operation and the rule for quantities.

Test case from the issue: a slab 6 m wide, 4 m long on the slope, rising 30° along the 4 m (3.464102 m in plan), 0.3 m thick, its boundary on the top face.

## Design

All lengths are metres, angles degrees (decision 0005).

### 1. `difference` on solids

`difference(a, b)`: both arguments may be a solid or a list of solids (a list means their union, as for regions). The result is the point set of `a` minus the point set of `b`:

- if `b` does not touch `a`, the result is `a`;
- if nothing is left, the result is empty and a check warning says so. It is not an error;
- if `a` and `b` are regions (the same plane) it is the 2D operation as now. A region and a solid in one call are an error.

The result is exact: the engine keeps the two bodies and the boolean (IFC: `IfcBooleanResult` with `DIFFERENCE`). A representation that has no exact form for a solid involved is refused naming the step, as for any operation (decision 0029).

### 2. Quantities of a difference

For solids with flat faces and arcs the volume is exact:

- **Vertical (or any straight) cutter through a layer.** For a cutter that is an extrusion along a direction **d** (unit vector) and passes right through a slab of thickness *t* square to its faces, with unit normal **n**, the volume taken out is the cross-section of the cutter square to **d** times *t* / |**d**·**n**|. For a hole of plan area *A* cut straight down through a slab sloped at *α*: *A* · *t* / cos *α*.
- **In general** the volume is that of *a* minus that of the part of *b* inside *a*. An engine that cannot give the exact value of a given pair of bodies refuses it, naming the step (decision 0029).

`area`, `volume` and `perimeter` of a derived value read from the exact result, as for any solid.

### 3. Level edge cut of a sloped slab (non-normative; for the template)

`IfcSlab.edge` gains `level`. The geometry, for a slab of thickness *t* square to the slope, sloped at *α*:

- **Plumb** edge: the bottom edge is *t* / cos *α* straight below the top edge.
- **Square** edge: the bottom edge is *t* · cos *α* lower and *t* · sin *α* to the side, towards the high side.
- **Level** edge: the end face is horizontal, *t* / sin *α* wide, and ends at the top edge in a point. The wedge cut away is the plumb slab's end, a triangle with the plumb drop *t* / cos *α* and the face width *t* / sin *α*, along the whole edge.

Only a **low** edge (one whose outward normal points down the slope) that runs level, that is square to the direction of the slope (within 0.1°), can be level. Every other edge of a slab with `edge: level` stays plumb, and a check says so. This follows the issue's VisualARQ comment: the high edge stays upright.

The slab body is the plumb loft of the template; the template then subtracts one wedge prism per level edge (a `loft` of two congruent triangles along the edge) and one vertical prism per hole (`extrude` of the hole from below the bottom face to above the top face, with the full height of the slab). Layers are cut by the same cutters.

```yaml
holes_cut:
  op: difference
  args:
    a: "slab_body"
    b: "for h in holes return extrude(region(h), z_low, z_high)"
```

## Schema and engine impact

- **Schema** (`schema/0.1/recipe.json`): none in the names (`difference` exists). The argument types of `difference` widen from "region" to "region or solid". If the schema describes the result type, it gains "solid".
- **Spec:** §4.5 row `difference` ("2D region `a` minus `b`; solids: `a` with `b` cut away, exact"); "planned: solid difference" leaves the list; a short rule for quantities (§2 above).
- **opo-rs:** `Op::Difference` on solids builds the existing `Body::Difference` (`exact.rs`); the quantity rule for through-cutters in `Body::volume`; a refusal for pairs it cannot measure. The check warning for an empty result. `opo-ifc` writes the boolean.
- **Library (later, separate pull requests):** `IfcSlab` holes and `edge: level`; the same operation then serves roof openings, openings through sloped roofs (`library#136`) and slab penetrations.

## Drawbacks

- A general boolean on solids is the largest operation in the engine. Without a solid modeller, opo-rs would support the cases of §2 (cutters through flat or sloped layers) and refuse the rest. An application with a full kernel (as Curva) supports more, and the standard should not stop at what the reference engine does.
- The result of a difference has no mesh in `.opo` files; viewers that read only meshes need a display tessellation (a separate question, decision 0029).
- A level edge produces a sharp 30° point at the top edge for a 30° slope; templates should warn when *α* is below about 10° (the face would be more than 1.7 m wide for 0.3 m).

## Alternatives considered

- **A dedicated `extrude_between_planes` operation** (an extrusion between two sloped planes), as the issue comment suggests. It gives plumb holes in a sloped slab, but not a level edge, and the next object with a hole in a loft would need another operation. The general difference covers both.
- **A `cut(solid, plane)` half-space operation** for the level edge. Small and exact, but the wedge prism is already expressible once `difference` exists, and a half-space is an unbounded solid.
- **Leaving holes out of the model** (status quo). Loses the hole in sections, elevations and IFC.
- **Build the slab as an extrusion along its normal and tilt it.** Gives square edges and square holes only, as the issue says.

## Conformance tests

Fixture: `IfcSlab`-like object with the slab of the issue (6 m wide, plan depth 3.464102 m, 30°, 0.3 m, boundary on the top face), built with `loft` and `difference`. Volumes within 1e-6. Numbers are geometry, not norm values.

| Case | Expected |
|---|---|
| Plumb edges, no hole | volume 7.2 m³ (0.3 m × 24 m²); top face 24 m² (20.784610 m² in plan) |
| Plumb edges, hole 1 × 1 m in plan, well inside | removes 0.346410 m³ (1 × 0.3 / cos 30°); volume 6.853590 m³; the solid has a hole of 1 × 1 m in plan |
| Square edges, same hole, far from the edges | the same: 6.853590 m³ |
| Square edges, hole 1 × 1 m whose low side is 0.1 m from the low edge in plan | removes 0.343523 m³ (the first 0.05 m of the hole cuts only a wedge: 2.309401 × (0.15² − 0.1²) / 2 + 0.346410 × 0.95) |
| Level low edge, no hole | the underside at the low edge is a horizontal face 0.6 m wide (0.3 / sin 30°); volume 6.576462 m³ (7.2 − 6 × ½ × 0.346410 × 0.6) |
| Level low edge, hole 1 × 1 m with its low side 0.1 m from the low edge | removes 0.274241 m³ (0.577350 × (0.6² − 0.1²) / 2 + 0.346410 × 0.5) |
| Level edge with a high edge | the high edge stays plumb; a plumb drop of 0.346410 m |
| `difference` of two boxes that do not touch | the first box; volume unchanged |
| `difference` that leaves nothing | empty result and a warning |
| `difference` of a region and a solid; solid cut with a pair the engine cannot measure | refused, with the step named |
| Existing 2D `difference` cases | unchanged |

## Open questions

1. **The meaning of "level".** This text reads it as the issue's "a level face 0.6 m wide": a horizontal underside that ends at the top edge. Another reading is a horizontal end face of the slab (a cut square to gravity through the middle of the thickness). *Recommendation:* the reading above; it gives the 0.6 m of the issue (*t* / sin 30°). The maintainer should confirm it.
2. **Edges that are not square to the slope direction.** *Recommendation:* plumb, with a check (above). A horizontal face cannot contain an edge that climbs.
3. **How far the reference engine goes.** *Recommendation:* the cases of §2 (cutters through flat layers) with exact quantities, and a clear refusal for anything else; Curva uses its own kernel for the rest.
4. **Result of `difference` with a list as `a`.** *Recommendation:* the difference is taken from each solid of the list in turn, giving a list, so the layers of a slab stay separate. A union of solids stays a collection (spec §4.5).
