---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "to be opened (opo)"
spec_version: "0.2"
---

# 0071. Source and status for a material's density and colour; colour written to IFC

**Approved by Lourenço on 27 December 2026** ("Agreed to everything", in answer to the coordinator's list of five changes). Stage 2: the spec text, the schema, the conformance cases and the engine follow it.

## Summary
Materials already have `density` and `colour`. This proposal does not add the fields. It lets each be given with a `source` and `status` like every other value from outside (decision 0017), says that a weight is written only where every layer's material has a density, and that a material's colour is for display only: it goes to IFC as a surface style and never changes a hatch or a drawing.

## What materials have today
(checked 27 Dec 2026)
- Spec, chapter 4: `opo::materials` has `name`, `category`, IFC name, render `colour`, `cut` (hatch), `surface`, and data: `density`, `thermal_conductivity`. Schema `materials.json`: `density` and `thermal_conductivity` are plain numbers above 0 (kg/m³, W/mK); `colour` is a colour.
- The library's `styles/materials.yaml` has 33 materials: all 33 have a `colour`, 9 have a `density` (aluminium 2700, asphalt 2400, glass 2500, gravel 1800, paving unit 2300, precast concrete 2400, reinforced concrete 2500, soil 1700, steel 7850). None carries a source or a status, so nobody can tell a measured value from a guess.
- Weights: spec chapter 7: `GrossWeight` = sum over layers of volume × density; if any layer's material has no density, the weight is not written. The writer does this today.
- Colour: the spec says render colour goes to IFC as `IfcSurfaceStyle` through `IfcMaterialDefinitionRepresentation`. The writer writes `IfcMaterial` but not yet the style (a writer gap, not a spec change).

## Design
1. **Source and status on a density and a colour.** `density` (and `thermal_conductivity`) may be a number or `{value, source, status, note}`, exactly as other values in library sources (decision 0017). The same for `colour`: `"#b5653f"` or `{value: "#b5653f", source, status}`. A plain number or colour is read as before (status "illustrative" if the library requires one). `opo check --sources` reports `to_verify` and missing sources for materials as for objects.
2. **No density, no weight** (unchanged, now stated for materials): a density is never guessed. A material without one makes every weight of an element that uses it unwritten. A material used in a quantity must therefore carry a density with a source before a stable library release lists a weight for it.
3. **Colour is display only.** The colour of a material is used for 3D views and written to IFC as `IfcSurfaceStyle` (`IfcSurfaceStyleRendering` with `IfcColourRgb`) attached to the `IfcMaterial`. It never changes a hatch, a line, the `cut` or `surface` pattern, a drawing, a quantity or an object's geometry. A drawing that needs colour uses the hatch's own `colour`.
4. **Nothing else changes.** No new field on a material; no instance override of a density or colour (a project that needs another density defines its own material in `opo::materials`).

## Drawbacks
Entries get longer when a source is given. A status on a colour is of little use for most materials; allowing it is optional.

## Alternatives considered
- A new `weight` field: duplicates density × volume, and would drift from it.
- A colour per instance: that is a project display choice; `opo::materials` already lets a project define its own material.
- A shared density table: the library's `styles/materials.yaml` is that table.

## Conformance tests
- A material with `density: {value, source, status}` is read as the number; a weight uses it.
- A material with no density: no `GrossWeight` is written for the element.
- A schema test for `{value, source, status}` on `density`, `thermal_conductivity` and `colour`.
- A drawing with two colours of one material is identical (colour changes no hatch).
- IFC check: the `IfcMaterial` has an `IfcSurfaceStyle` with the colour (after the writer gap is closed).

## Open questions
- Which of the 24 materials without a density should get one first? Needs maker or norm values; none is entered in this proposal.
