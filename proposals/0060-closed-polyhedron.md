---
stage: 1          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/opo-rs#369"
spec_version: "0.2"
---

# 0060. A closed polyhedron: flat faces joined into an exact solid

**Decided by the coordinator under the maintainer's standing delegation on 2026-12-23** (Lourenço: "your decision count as mine the owner"), not by the maintainer himself.

**Status: back to draft (2026-12-23).** The coordinator asked for a different design: the engine works out the cut of flat-faced solids itself, only on request. The text below is the first version and is under rework. Nothing in the spec, schema or conformance suite uses it now.

## Summary

A new recipe step `polyhedron(faces)` whose result is one exact solid bounded by flat polygons: a **polyhedron**. `faces` is a list of faces; each face is a list of 3D points in metres, counter-clockwise seen from outside the solid. The step is refused, naming it, unless the faces are flat, closed (every edge is shared by exactly two faces, run in opposite directions) and look outwards. The exact volume is given by the divergence theorem. IFC writes it as a faceted brep. This is a **first slice**: a polyhedron may be used alone, moved, rotated, mirrored, and in a union or collection; it is not yet the body or the cutter of a `difference`.

## Motivation

The Curva Lite plug-in (open source, Rhino 8) cannot describe a closed solid cut by flat planes, for example a sloped slab cut by a roof, unless it is a `difference`, and a Rhino boolean on it fails. It sends its own temporary wrapper kind and asks for a body kind that carries the faces (opo-rs#369). `extrude`, `revolve` and `loft` each give one family of solids; a general solid of flat faces fits none of them.

Example used below: a box of 1 × 1 × 1 m given as six faces has volume 1 m³.

## Design

All lengths are metres (decision 0005).

### The step

`polyhedron(faces)`: `faces` is a list of faces, each a list of at least three 3D points `[x, y, z]`. A closing point equal to the first is ignored (as for `loft`). The result is one exact solid, the **polyhedron**, of those faces. In the JSON of `opo exact` it is `{"kind": "polyhedron", "faces": [[[x, y, z], …], …]}`.

### Validity

The step is refused, naming it and giving the reason and the position (from 1) of the face, unless:

1. **Each loop has at least three distinct points** (points closer than 1e-9 m are the same point) and an area: a loop whose points are on a line is refused.
2. **Each face is flat**: every point is within 1e-9 m of the plane of the loop (the plane through the loop's centroid with the Newell normal).
3. **The solid is closed**: join points closer than 1e-9 m. Every directed edge *a → b* of a loop must occur once in the whole polyhedron, and so must its reverse *b → a*, in another face. An edge with no partner (an open shell), an edge used twice in the same direction (two faces that look the same way, or a doubled face) and an edge shared by three faces are refused.
4. **The faces look outwards**: the volume by the divergence theorem is greater than 0 (1e-12 m³). A negative volume (faces counter-clockwise seen from inside) is refused, never turned inside out silently.

Not checked in this slice: that faces do not cross each other, that the vertices are manifold, and that the solid is in one piece. A polyhedron that passes the rules but crosses itself has a volume with no meaning; the author is responsible for it.

### Exact volume

By the divergence theorem, a third of the sum over the faces of the integral of *p* · *n* d*A*. A flat face contributes its outward area vector **A** (the Newell sum, half of it) dotted with one of its points: *V* = ⅓ Σ *p*₀ · **A**. The result is exact up to floating-point rounding.

### Moves

`move`, `rotate` and `mirror` apply as they do to other solids. A mirror reverses every loop, so that the faces keep looking outwards. A polyhedron may be used in a `union`, a `collection` and `for_each`.

### What is refused in this first slice

A polyhedron is not the body or the cutter of a `difference`, and not the input of `extrude` or `sweep`; such a use is refused, naming the step (decision 0029), as for a loft body. It is not an entry of the `solids` list of proposal 0047 (reported and left out, with the reason). A later proposal may allow it where the engine cuts convex pieces exactly. Nothing is ever meshed in place of an exact result.

### IFC

A polyhedron is written as an `IfcFacetedBrep` (`IfcClosedShell` of `IfcFace` with one `IfcFaceOuterBound` of an `IfcPolyLoop` each), as a `Brep` representation, with the same orientation as the faces. A flat solid with many faces that share a plane is written as it is given; the engine does not merge faces.

### Drawings

First slice: the engine draws no plan cut or section of a polyhedron beyond what it draws for any exact solid it holds (its volume and its faces). A later proposal may cut it by a plane.

## Drawbacks

- A new geometry kind every consumer must handle. An application whose kernel can build a solid from faces has it easily; one that cannot should say so for that part.
- Self-crossing faces are not detected.
- No boolean yet.

## Alternatives considered

- **A mesh.** Decision 0029: the engine hands over exact geometry only; a mesh has no exact volume and no honest check of closure.
- **A loft or extrusion with more sections.** Cannot give a general solid.
- **Turn inward faces round.** Quiet repair hides a mistake of the author; refuse.
- **Triangles only.** Flat faces of many points are kept as the author gave them, so that the faces of the application stay the faces of the solid.

## Conformance tests

An object with a `mode` parameter: fixture `examples/solids/polyhedron`, cases in `conformance/objects/polyhedron.json`; volumes by hand:

1. A unit cube of six faces: 1 m³ (exact).
2. A triangular prism: triangle with legs 3 m and 4 m in plan (area 6 m²), 2 m high: 12 m³.
3. A square pyramid: base 2 × 2 m, apex 3 m above the middle: ⅓ × 4 × 3 = 4 m³.
4. A cube moved by [1, 2, 3], turned by 90 degrees about z, and mirrored: 1 m³ each, still valid.
5. A cube and a pyramid in a union: 5 m³.
   Also an L-shaped prism with concave faces (area 3 m², 1 m high): 3 m³.
6. Refused: a cube without its top face (open shell); a cube with every face reversed (inward); a face that is not flat; a loop of two points; two faces that run the same way along an edge; a `difference` with a polyhedron.

## Decisions at stage 2

1. Cutting a polyhedron stays out of the first slice, as the draft says; the IFC form is `IfcFacetedBrep`.
2. A closing point equal to the first is dropped, as for `loft`. A solid needs at least four faces.

## Open questions

1. Should a polyhedron be allowed as a cutter where the engine cuts exactly by convex pieces? Recommended: yes in a later slice, with a convexity test per piece.
2. Faces with holes (a face with an inner loop)? Recommended: not in this slice; the author joins the face with a bridge edge or splits it.
