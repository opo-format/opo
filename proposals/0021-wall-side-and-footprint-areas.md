---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/opo-rs#101"
spec_version: "0.2"
---

# 0021. Wall quantities measured from the solid: footprint and side areas, weights by layer

## Summary

A wall's `opo::ifc.quantities` may list `GrossFootprintArea`, `NetFootprintArea`, `GrossSideArea`, `NetSideArea`, `GrossWeight` and `NetWeight` under `from_geometry`. Today the spec does not say how a writer measures them, so two writers can give two answers. This proposal defines each one on the wall's exact solid: footprint areas are the solid seen from above, side areas are the solid cut by its middle surface (the surface halfway through its thickness), and weights add up each layer's volume times its material's density.

## Motivation

IFC 4.3 (ISO 16739-1) defines the wall base quantities in `Qto_WallBaseQuantities` (quoted from buildingSMART's IFC 4.3 ADD2 property set definitions, CC BY-ND 4.0, at the commit in opo-rs `ifc-version`). Its words leave room:

- `GrossSideArea`: "area of the wall as viewed by an elevation view of the middle plane of the wall. It does not take into account any wall modifications (such as openings)".
- `NetSideArea`: "area of the wall as viewed by an elevation view of the middle plane. It does take into account all wall modifications (such as openings)".
- `GrossFootprintArea` / `NetFootprintArea`: "area of the wall as viewed by a ground floor view", without and with "wall modifications (like recesses)".

"Viewed" can mean a projection (everything behind counts) or a section (only what the plane passes through counts). The two give different answers for two cases OPO walls have:

1. A **niche** that goes part of the way into the wall (proposal 0010). Seen as a projection onto the middle plane, the wall behind the niche still covers it, so the area does not change. Cut by the middle plane, the area changes only if the niche reaches past the middle.
2. **Layers that end at different places** at a corner (proposals 0007 and 0009) or at different heights (proposal 0018). A projection counts the longest or highest layer; a section counts what lies on the middle surface.

`opo-rs` writes `GrossFootprintArea` and the weight of a wall whose layers share one density (opo-rs#156). It does not write the other four, because choosing between these readings is a change to what a valid export means.

Test case: a straight wall 5 m long, 3 m high and 0.2 m thick, one layer, with a door opening 1 m wide and 2.1 m high through the whole thickness, from the floor.

| Quantity | Value |
|---|---|
| `GrossFootprintArea` | 5 × 0.2 = 1.0 m² |
| `NetFootprintArea` | 1.0 m² (the wall above the door still covers the plan) |
| `GrossSideArea` | 5 × 3 = 15 m² |
| `NetSideArea` | 15 − 1 × 2.1 = 12.9 m² |

## Design

All lengths are metres, areas square metres, volumes cubic metres, weights kilograms (decision 0005). Quantity names are IFC's: `GrossFootprintArea` and `NetFootprintArea` with a small "p".

The **gross solid** is the wall after joins (proposals 0006, 0007, 0009, 0011) and before openings, niches and other cuts by its hosted objects. The **net solid** is the wall after them: the body the engine returns (decision 0028).

### 1. Footprint areas

- `GrossFootprintArea`: the area of the gross solid's projection onto a horizontal plane.
- `NetFootprintArea`: the area of the net solid's projection onto a horizontal plane.

An opening with wall above or below it does not change the footprint. An opening through the whole height does.

### 2. Side areas: the solid cut by its middle surface

The **middle surface** of a wall is the vertical surface halfway between its front face and its back face, at offset `left − thickness / 2` from the path: a plane for straight pieces, a cylinder for pieces along arcs, the same offset curve pulled up for a free curve (proposal 0013). It follows the wall's kinks.

- `GrossSideArea`: the area of the gross solid's section by its middle surface, measured on that surface (unrolled for a curved wall).
- `NetSideArea`: the same for the net solid.

So an opening through the whole thickness is taken off in full, a niche only where it reaches the middle surface, and at a stepped corner the layers that lie on the middle surface count.

For a wall of constant thickness whose ends are cut by straight lines in plan, `GrossSideArea` equals the gross volume divided by the thickness. That is the case of every wall today without proposal 0018.

### 3. Weights by layer

- `GrossWeight`: the sum over the layers of the volume of the layer's part of the gross solid times the density of its material (`opo::materials`, attribute `density`).
- `NetWeight`: the same for the net solid.

The layer parts are those of the joined wall (proposal 0007), so a finish that stops at a corner weighs less than one that runs on. If any layer's material has no density, the writer does not write the weight. It never guesses one (decision 0017).

### 4. What a writer may leave out

A writer that cannot measure a quantity exactly does not write it. It never writes an approximation under a `from_geometry` name. A quantity also given in `values` keeps its formula, as today.

## Drawbacks

- The middle-surface section differs from what some tools show as a wall's "area": the elevation of one face. A wall with a niche on its front face has the same `NetSideArea` here as without the niche, if the niche is less than half the thickness deep.
- Writers need a section of the solid by a vertical surface, which is more work than a projection for walls along curves.

## Alternatives considered

- **Projection onto the middle surface (the wall's outline seen in elevation).** Openings through the whole thickness count; niches never do; at a stepped corner the longest layer counts. Closer to the word "viewed", but a wall whose two faces have different outlines (proposal 0018) gets the area of neither face.
- **The front face's area.** Simple to explain, but the back face can differ (layer offsets, wrapped finishes at openings, proposal 0010), and IFC names the middle plane, not a face.
- **Leave the four quantities to `values` formulas.** No geometry needed, but a formula cannot see openings or joins, so `NetSideArea` would be wrong for every wall with a door.

## Conformance tests

Fixture family `wall-quantities`, the `IfcWall` class template with one layer of 0.2 m unless stated, 3 m high, each value checked to 1e-9:

1. Straight wall 5 m, no openings: `GrossFootprintArea` 1.0, `NetFootprintArea` 1.0, `GrossSideArea` 15, `NetSideArea` 15.
2. The same with a door opening 1 m wide and 2.1 m high through the whole thickness, from the floor: `NetFootprintArea` 1.0, `NetSideArea` 12.9; gross values as in test 1.
3. The same with an opening 1 m wide through the whole height and thickness: `NetFootprintArea` 0.8, `NetSideArea` 12.
4. The same with a niche 1 m wide, 1 m high and 0.05 m deep from the front face: `NetSideArea` 15 (it does not reach the middle surface at 0.1 m).
5. A half circle of radius 2 m along the wall's centre line: `GrossFootprintArea` 0.4π (π × (2.1² − 1.9²) / 2), `GrossSideArea` 6π (half the circumference at radius 2, times 3 m).
6. Two walls joined in a mitred corner, 4 m and 3 m along their centre lines: `GrossSideArea` 12 and 9.
7. Two layers of 0.1 m with materials *a* and *b* whose densities are given in the fixture's `opo::materials` with their sources: `GrossWeight` = 5 × 3 × 0.1 × (ρ*a* + ρ*b*). With *b* lacking a density: no weight written.

## Open questions

1. **Section or projection for side areas.** Recommendation: the section by the middle surface (section 2). The projection is the main alternative above.
2. **Layer offsets (proposal 0018) and the top line (proposal 0019).** Recommendation: nothing special; the section and the projection follow the solid, whatever its outline.
3. **`Length`, `Width` and `Height`.** Left to `values` formulas, as the class template does today. IFC asks for `Width` and `Height` only when constant along the wall, which a formula can say.
