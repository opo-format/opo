---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/library#209"
spec_version: "0.2"
---

# 0027. Exact loft: winders and other twisted solids

## Summary
`loft` (proposal 0003) gets an exact form. The exact model gains one solid, a **loft body**: closed sections of the same number of points, point *i* of each section joined to point *i* of the next by a **ruled** (straight-line) surface, the first and last sections capped. A loft between two equal flat sections stays an extrusion (it already is). Nothing changes for recipes: `loft(sections)` means what proposal 0003 says. Applications now get the faces as exact surfaces, not as the triangles of a preview mesh.

## Motivation
`library#209`: stair-walkline with winders (`corners: winders`) cannot be built at any level of detail. The engine answers `model.medium: step winder_soffits has no exact geometry yet` (decision 0029: a mesh never stands in). The soffit of a run of winders is a `loft` through the slab's cross-section on every winder line (proposal 0003; the maintainer asked for a smooth underside, so a stepped one is not an option).

Today only a loft between two equal flat sections is exact (it is an extrusion). The winder soffit is not one: consecutive sections share the vertical line through the inner corner but fan out to different points on the outer edge, and the outer points rise one riser per winder. The four corners of each side face are not in one plane, so the face is a ruled (bilinear) surface. Those faces cannot be written as extrusions, revolutions, unions or differences, which are the only exact solids today.

Test case from `library#209`: walkline [0,0], [2.4,0], [2.4,1.8], [1.2,1.8] m, rise 3 m, width 1 m, corner winders, railings off. It must build at low, medium and high detail.

## Design
All lengths are metres, angles degrees (decision 0005). "Exact" is as in decision 0029.

**1. A new exact solid, the loft body.** It is given by `sections`, a list of two or more closed loops of 3D points, all with the same number *m* ≥ 3 of points (a closing point equal to the first is dropped, as in proposal 0003).
- Its **side faces** are one per section pair and per point pair (*i*, *i*+1): the ruled surface through the segment *i*→*i*+1 of one section and the same segment of the next. It is the bilinear patch with those four corners, which is a plane when the four corners are coplanar. An application may hold it as a degree 1 × 1 NURBS surface (rational weights all 1).
- Its **caps** are the first and last sections, which must be flat (within 1e-9 m); a section that is not flat is an error naming the step.
- The loops must not cross and the sides must not cut each other. An implementation may check this and report an error naming the step.

**2. Volume.** The volume of a loft body is exact, by the divergence theorem over its faces. A bilinear patch has a closed form, so no sampling is involved. For equal flat sections the result is the same as the extrusion's.

**3. `loft` returns it.** `loft(sections)` returns the loft body as its exact form when its sections meet §1, and the extrusion when the sections are equal and flat (as today). The mesh of proposal 0003 stays for preview pictures only.

**4. IFC.** A loft body maps to an `IfcAdvancedBrep` with `IfcBSplineSurfaceWithKnots` faces (degree 1 × 1) and planar faces as `IfcPlane`. Exporters that cannot write advanced breps report an error naming the step; they do not write a mesh.

**Schema and spec.** No change to the recipe schema (`loft` is already there). The exact-geometry chapter of the spec gains the loft body and its volume. The conformance suite gains the cases below.

## Drawbacks
- One more solid kind for every application to read, with surfaces that are not planes or cylinders. Applications that have NURBS surfaces already (decision 0029 says "NURBS only") can build it directly.
- Boolean operations (`difference`) with a loft body need surface intersections. This proposal does not require them: a loft body may be used in a union, not as the body or cutter of a difference. A difference that involves one is refused with the usual error naming the step.
- The IFC export needs advanced breps.

## Alternatives considered
- **Leave the soffit stepped** (one extrusion per winder). Exact today, but the maintainer rejected a stepped underside when proposal 0003 was written.
- **Split each twisted face into two planar triangles and return a union of tetrahedra or prisms.** This is exact for the mesh, not for the surface the recipe describes; the same loft with more sections would give a different shape. It also hands applications a faceted soffit, which decision 0029 aims to avoid.
- **Make the library build the soffit out of extrusions that approximate it.** A library workaround that gives a different shape; the same gap remains for every other twisted solid (ramps that change slope, tapered members).
- **A general exact polyhedron or B-rep solid.** More flexible, but the engine would then have to keep any such body closed and valid. A loft body is closed by construction.

## Conformance tests
- `conformance/objects/loft-exact-twisted.json`: a loft through two flat quadrilaterals that share an edge and fan out (a winder), with the volume computed from the closed form, and the faces checked as planar or ruled.
- The same loft with equal flat sections is an extrusion and has the volume of proposal 0003 (1.0 m³ in its test).
- A section that is not flat, sections with different numbers of points, and a difference with a loft body each give an error naming the step.
- In the library, stair-walkline with the settings of `library#209` builds at low, medium and high detail, and its volume equals the sum of its flights, landings and winder slabs.

## Implementation notes (stage 2)

- Spec text: `spec/04-anatomy.md`, *Exact loft*. Conformance: `conformance/objects/loft-exact-twisted.json`, case `exact` of `loft-twisted-block.json`, fixture `conformance/fixtures/examples/loft/exact-twisted`. The runner reads a new optional item key, `exact_faces` (see `conformance/README.md`).
- The loft body holds its sections counter-clockwise seen along the loft; the first section is reversed if they run the other way. A section that is not flat is refused for the first and last section (the caps) only.
- The volume formula is in the spec text. The tolerance of the conformance volumes is 1e-9 relative (open question 3).
- `difference` with a loft body is refused only where the loft body touches the other solid; a cutter that does not touch leaves the solid as it is, as for every difference (proposal 0017). Open question 1 stays open: no, for now.
- Not in this slice: the IFC advanced brep is written by `opo-ifc`; the check that the sides do not cut each other is left out (the spec says an implementation *may* check it).

## Open questions
1. Should a loft body be allowed in a `difference`? Treads and walls cut by a sloping soffit would need it, but it asks every application for surface intersections. This draft says no for now.
2. Hold the surface as bilinear patches only, or let a later proposal add smooth (curved) lofts through three or more sections?
3. Which volume tolerance do the conformance tests use for the closed form? A suggestion is 1e-9 m³.
