---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/library#210"
spec_version: "0.2"
---

# 0033. A flat face as a part: a surface with no volume

## Summary

Adds a recipe step `face(region)` whose result is one flat, exact surface in 3D (a **face**): an outline of lines and arcs with holes, in a plane, and no thickness. A representation item may use a face like any other geometry. The engine reports it as `kind: "face"` (a solid is `kind: "solid"`), gives it an `area` and no `volume`, and leaves it out of every volume and weight. Library use: a curtain wall panel of thickness 0 (library#210).

## Motivation

VisualARQ 3.2 starts a curtain wall style with a panel thickness of 0 and draws each panel as one surface. Curva Lite has to accept 0 and keep the style as the user made it. `curtain-wall-stick` refuses `glass_thickness` under 6 mm, and cannot give a panel as a surface at all: the vocabulary has no flat face in 3D. `loft` needs two sections and a thickness, so a thickness of 0 would give two faces on one plane, a body with no volume and no exact geometry. There is also no flag on a part that tells a surface from a solid (spec 4.5, proposal 0005 categories).

## Design

### 1. The step

`face(region)` (also `face(region, holes)` when `region` is a plain closed outline). `region` is a 2D region as `region(...)`, `polygon`, `rectangle` or a `curve_loop` gives, in a recipe `plane` (`xz`, `xy`, `profile`, or the plane the step names), with its holes. The result is the same region placed in 3D: planar, bounded by the true curves (arcs stay arcs, decision 0029), with holes. It is refused, naming the step, for a region with no area.

`move`, `rotate` and `mirror` apply to a face as they do to a solid (3D). A face may be used in a `collection` and `for_each`. It may not be the body or the cutter of a `difference` or the input of `extrude` or `sweep` (these take 2D regions, not faces); such a use is refused, naming the step.

### 2. What the engine reports

For every part the engine says `kind`: `"solid"` (as now) or `"face"`. A face has `area` (the area inside the outline less the holes, m²) and `normal` (the unit normal by the right-hand rule on the outline; faces are single-sided in this proposal, drawn on both sides). It has no `volume`. A part that holds both (a collection of a solid and a face) is two parts.

Volumes, weights and layer quantities add up solids only. A face counts in areas where a quantity is an area (glazed area, panel area).

### 3. IFC

A face is written as an `IfcCurveBoundedPlane` (bounds as `IfcCompositeCurve` of lines and trimmed circles, holes as inner bounds) in the representation type `Surface` (`IfcShellBasedSurfaceModel` of one open shell, or `IfcFaceBasedSurfaceModel`; chosen in stage 2). An exporter that cannot write it refuses the object naming the step and never writes a mesh (decision 0029).

### 4. Baked fallback (IFCX) and meshes

The baked item has `kind: "face"` and a mesh of one or two triangles per ear-clipped part of the outline, with the normal. Application code reading only meshes can tell a face by the missing closed volume and the item's `kind`.

### 5. Library follow-up (not part of the standard)

`curtain-wall-stick` and `curtain-wall-panel` allow `glass_thickness` 0: each panel is one `face` at the middle of the glazing line, in the place of the middle of the glass unit. A new parameter `glass_pocket` (default 0.006 m, the old minimum) sets the pocket of the frame, so that the frame does not depend on the panel thickness. Frame, mullions and transoms are unchanged.

## Drawbacks

- A new geometry kind that every consumer must handle: viewers, quantity takers, IFC exporters. A consumer that ignores `kind` and expects a volume will see a mesh without a closed volume.
- Faces are single-sided: a renderer must draw both sides or the application must decide.

## Alternatives considered

- **Allow `loft` or `extrude` with thickness 0 and let the engine make a face.** Fewer words, but then the same step gives a solid or a face depending on a number, and a thickness that reaches 0 by a typo changes the kind of the part. Explicit is safer.
- **A flag `surface: true` on the representation item.** The geometry would still be a solid with no volume and no exact form. The flag would not work in `collection`s or IFC.
- **A face only for curtain walls (a panel `component` kind).** Other objects (a glass wall of a shower, a roof membrane, a sail) need it too.

## Conformance tests

(Stage 2.) A face from a rectangle in `xz` of 1.5 × 2.4 m: `kind` `face`, `area` 3.6, no `volume`. A face with a circular hole (r 0.2 m): area 3.6 − 0.125664 = 3.474336. A face made from an arch outline: area from the true curve. `extrude(face)` and `difference` with a face are refused, naming the step. A part list with a solid and a face: the volume of the object is that of the solid.

## Open questions

1. Single-sided or two-sided faces? Recommended here: single-sided with a normal, drawn on both sides.
2. IFC: `IfcShellBasedSurfaceModel` or `IfcFaceBasedSurfaceModel`?
3. Should a face be allowed as the cutter of `difference` for cutting a hole (a zero-thickness cut)? Recommended no.

## Decisions at stage 2

1. **Single-sided**, with a normal, drawn on both sides: as recommended.
2. **IFC:** `IfcShellBasedSurfaceModel` of one `IfcOpenShell`. Each face is an `IfcAdvancedFace` on an `IfcPlane`, so arcs stay arcs (an `IfcFaceBasedSurfaceModel` of polygon loops would turn them into chords). The shape representation has the type `SurfaceModel`.
3. **A face is not the cutter of a `difference`**: no, as recommended; a zero-thickness cut is refused, naming the step.

`face` also takes `holes` (a list of regions taken away first), and a baked face carries the attribute `opo::kind` = `"face"` (§5.1 of the spec): a baked mesh has no other way to say it is not a solid.
