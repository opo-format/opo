---
status: accepted
date: 2026-12-22
deciders: maintainer (delegated: the project coordinator, under the maintainer's message of 2026-12-22 11:14 UTC)
---

# 0054. Screw-shaped parts are approximated in IFC, within a stated distance

## Context

A revolve with a rise (a helical handrail, a spiral stringer) has an exact form in OPO (proposal 0015). IFC 4.3 has no solid for a screw motion, and no exact helix curve. The IFC writer therefore refused the whole file: every spiral stair, and every curved stair with a handrail, could not be exported (found by writing every library object as IFC, 2026-12-22).

Decision 0029 says applications get exact geometry only and never a mesh; proposal 0015 section 5 says IFC has no solid for a screw motion.

## Options considered

- Keep refusing. An architect gets no file for a spiral stair.
- Write small flat faces (a mesh). Complete, but a mesh, and heavy to edit.
- Write an `IfcAdvancedBrep` with smooth B-spline faces fitted to the helix. Approximate, but smooth and editable. Chosen.

## Decision

- A screw-shaped part without holes is written as an `IfcAdvancedBrep`. Each edge of its profile sweeps one `IfcBSplineSurfaceWithKnots` (rational where the edge is an arc), the other direction a chain of cubic Béziers of at most 15 degrees; the two ends are planar faces.
- It is the only approximation the IFC writer makes. Every other part stays exact, and so does the engine's own geometry.
- The file says so: the header's `FILE_DESCRIPTION` names the approximation and the largest distance, in millimetres, between the file's faces and the true helix (about 0.01 mm for the library's stairs).
- A screw-shaped part with holes is still refused, with an error.

## Consequences

- Spiral and curved stairs export. IfcOpenShell reads them, with volumes within 0.2 % of the engine's (the difference is its own tessellation).
- Exception to proposal 0015 section 5 (no IFC solid): now there is one, approximate.
- Decision 0029 is not touched: nothing handed to an application is approximate.
