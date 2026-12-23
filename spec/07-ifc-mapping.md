# 7. IFC mapping

Because an `.opo` is already IFCX, IFC5 tools read its IFC data directly. For IFC4.3 (the current ISO standard, STEP files), OPO defines an export mapping:

- Instance → IfcProduct of the declared class (IfcDoor, IfcWindow, IfcStair…), with its type object from the variant.
- Representations → IFC shape representations with matching contexts (Body, Plan/Annotation, target scale).
- Geometry exported as exact IFC solids/profiles where possible (e.g. opening = extruded arbitrary closed profile).
- A flat face with no thickness (proposal 0033) → `IfcShellBasedSurfaceModel` (one `IfcOpenShell` of `IfcAdvancedFace` on `IfcPlane`, arcs as B-spline edges, holes as inner bounds) in a shape representation of type `SurfaceModel`.
- A polyhedron (proposal 0060, the result of the evaluation option `flat_solids: closed`) → `IfcFacetedBrep` (`IfcClosedShell` of `IfcFace`: one `IfcFaceOuterBound` and one `IfcFaceBound` for each inner loop, each an `IfcPolyLoop`, with the orientation of the loops) in a shape representation of type `Brep`.
- Parameters also written to a property set so other tools see the data and Curva can rebuild on re-import.

## Property sets (proposal 0022)

`opo::ifc.property_sets` names, for each IFC property set, the properties an object writes in it. For each set and each name *N* listed under it, the writer takes the value in this order:

1. the expression at key `bsi::ifc::prop::N` of `opo::ifc.properties`, if there is one;
2. else the parameter named *N*, if there is one;
3. else nothing: *N* is not written, and `opo check` warns that it has no source.

- An expression that gives `null` writes nothing for *N*. A set with nothing left in it is not written.
- A key `bsi::ifc::prop::N` that is listed in a property set and is also an attribute of the element is written in both places, with the same value. A key that no set lists is written only as an attribute, where IFC has one.
- The writer types a value by the IFC property template of the set where it knows it (a length in `Pset_DoorLiningProperties` is an `IfcPositiveLengthMeasure`, `PanelWidth` an `IfcNormalisedRatioMeasure`, `PanelOperation` an `IfcLabel` from an enumeration). Otherwise it types the value by the parameter's kind, and failing that by the JSON type of the value.
- `opo check` warns when a listed name has both a key and a parameter and their values differ (the key's value is used).

## Wall quantities measured from the solid (proposal 0021)

A wall's `opo::ifc.quantities` may list `GrossFootprintArea`, `NetFootprintArea`, `GrossSideArea`, `NetSideArea`, `GrossWeight` and `NetWeight` under `from_geometry`. Lengths are metres, areas square metres, weights kilograms. The **gross solid** is the wall after joins and before openings, niches and other cuts by its hosted objects; the **net solid** is the wall after them.

- **Footprint areas.** `GrossFootprintArea` is the area of the gross solid seen from above, `NetFootprintArea` that of the net solid. An opening with wall above or below it does not change the footprint; an opening through the whole height does.
- **Side areas.** The **middle surface** of a wall is the vertical surface halfway between its two faces, at offset `left − thickness / 2` from the path; it follows the wall's kinks. `GrossSideArea` is the area of the gross solid cut by the middle surface, measured on that surface (unrolled for a curved wall); `NetSideArea` is the same for the net solid. So an opening through the whole thickness is taken off in full, a niche only where it passes the middle surface. For a wall of constant thickness whose ends are cut by straight lines in plan, `GrossSideArea` is the gross volume divided by the thickness.
- **Weights.** `GrossWeight` is the sum over the layers of the volume of the layer's part of the gross solid times the density of its material (`opo::materials`, attribute `density`); `NetWeight` the same for the net solid. If any layer's material has no density, the weight is not written. A density is never guessed (decision 0017).
- **What a writer may leave out.** A writer that cannot measure a quantity exactly does not write it. It never writes an approximation under a `from_geometry` name. A quantity also given in `values` keeps its formula.

