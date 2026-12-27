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

## Properties of an instance (proposal 0070)

An instance of the project (a placed object, a wall, a slab, a roof, a covering, a curtain wall: any element of a project file) may carry its own IFC properties in the optional list `ifc_properties`, beside `values` and `inputs` (schema `ifc-properties.json`). They belong to the project, not to the library object: the same wall type has a fire rating in one building and none in the next. OPO never makes one up.

**Entry.** `{set, name, value, source?, status?, note?}`, or `{set, name, remove: true}`. `set` and `name` are the property set and property names. `value` is text, a number, a boolean or a list of these. `source` is a reference id or free text; `status` is a word of decision 0017 or `project` (a decision of the project team). Values are SI (decision 0005): metres, square metres, kilograms, degrees, W/(m²K).

**Names and types are checked.**
- A *standard set* (name starts with `Pset_` or `Qto_`) must be defined by IFC 4.3 for the element's class, and the property must be in it; otherwise the entry is an error naming the element, the set and the property, and the near name when there is one. A `Qto_` set is refused: quantities are measured, never typed. The value is checked against the template (text, measure, boolean, enumeration word, list); a wrong type is an error, never converted.
- A *custom set* (any other name) takes any property name; the type is the JSON type (text `IfcLabel`, number `IfcReal`, boolean `IfcBoolean`) or the entry's `type`. It may not be named `OPO_Parameters`.
- Two entries with the same set and name on one instance are an error.

**What wins.** For the same set and name the instance's entry replaces the object's property; the other properties of the set stay. `remove: true` leaves the object's property out. An entry may not be `null`.

**How it is written.** Each entry is an `IfcPropertySingleValue` (or `IfcPropertyEnumeratedValue`, `IfcPropertyListValue`, by the template) in the element's property set, with the typed value and, in `Description`, `source: <source>; status: <status>` when either is given. In IFC 4 an entry whose set or property does not exist there with the same type is left out and named in a warning, never silently. An implementation that has the IFC 4 property templates does this; one that has only the IFC 4.3 templates writes the entry and says in a warning that it was checked against IFC 4.3 only. A set a class does not allow is an error. A custom set is valid in both versions.

**Never filled in by OPO.** `FireRating`, `AcousticRating`, `ThermalTransmittance`, `SecurityRating`, `Status`, `Reference`, `SmokeStop`, `FireExit`, `CombustionBehaviour`, `SurfaceSpreadOfFlame`, `Compartmentation`, `HandicapAccessible`, `WaterproofingRating` and `ThermalResistance` are written only from what a person typed: an instance entry, or a text parameter of the object that is empty by default (empty means not stated; nothing is written). A library object that gives one of them a default value in `opo::ifc.properties`, or in a parameter that feeds it, is refused by `opo check`. If an instance entry and a typed-in object value differ, the instance wins and `opo check` warns, naming both. `opo check --sources` lists every entry whose status is `to_verify` and every entry without a source.

**Units.** The unit assignment of the file names every unit the file uses: metre, square metre, cubic metre, radian and kilogram, and, for an entry of a transmittance, the derived unit W/(m²K). A reader never has to guess.

**Pieces.** If an element is written as several IFC elements, each piece carries every entry.

**What does not change.** A project without `ifc_properties` gives the IFC it gave before; objects, parameters, geometry, drawings and quantities are untouched.

## Wall quantities measured from the solid (proposal 0021)

A wall's `opo::ifc.quantities` may list `GrossFootprintArea`, `NetFootprintArea`, `GrossSideArea`, `NetSideArea`, `GrossWeight` and `NetWeight` under `from_geometry`. Lengths are metres, areas square metres, weights kilograms. The **gross solid** is the wall after joins and before openings, niches and other cuts by its hosted objects; the **net solid** is the wall after them.

- **Footprint areas.** `GrossFootprintArea` is the area of the gross solid seen from above, `NetFootprintArea` that of the net solid. An opening with wall above or below it does not change the footprint; an opening through the whole height does.
- **Side areas.** The **middle surface** of a wall is the vertical surface halfway between its two faces, at offset `left − thickness / 2` from the path; it follows the wall's kinks. `GrossSideArea` is the area of the gross solid cut by the middle surface, measured on that surface (unrolled for a curved wall); `NetSideArea` is the same for the net solid. So an opening through the whole thickness is taken off in full, a niche only where it passes the middle surface. For a wall of constant thickness whose ends are cut by straight lines in plan, `GrossSideArea` is the gross volume divided by the thickness.
- **Weights.** `GrossWeight` is the sum over the layers of the volume of the layer's part of the gross solid times the density of its material (`opo::materials`, attribute `density`); `NetWeight` the same for the net solid. If any layer's material has no density, the weight is not written. A density is never guessed (decision 0017).
- **What a writer may leave out.** A writer that cannot measure a quantity exactly does not write it. It never writes an approximation under a `from_geometry` name. A quantity also given in `values` keeps its formula.

