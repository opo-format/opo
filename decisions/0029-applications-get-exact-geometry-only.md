---
status: accepted
date: 2026-12-06
deciders: maintainer
---

# 0029. Applications get exact geometry only; no meshes

## Context

Decision 0022 made recipes describe exact geometry, built by each application's own engine, but the reference implementation still turned recipes straight into triangle meshes. For the proof of concept in Curva the maintainer was asked whether plain meshes would do to get there faster. Answer: "No meshes. NURBS only."

## Decision

- The engine hands applications exact geometry only: curves as NURBS curves (lines degree 1, arcs rational degree 2 in quarter-turn spans), regions as areas bounded by loops of them, solids as extrusions of such areas and unions and differences of solids.
- An operation that has no exact form yet is an error naming its recipe step. A mesh never stands in.
- The proof of concept (wall and door in Curva) uses this from the start.
- Meshes remain only inside the reference implementation for its own preview pictures. Whether `.opo` files keep baked display meshes for plain viewers is a separate question, to be decided later.

## Consequences

- opo-rs carries the exact form through every operation (exact for rectangle, polygon, circle, band, union, difference, line, polyline, arc, boundary curves, extrude, box, cylinder, move, rotate, mirror; sweep, loft and revolve follow).
- A new crate, `opo-engine`, is the one entry point for applications: load, parameters, slots, evaluate, exact model, opening, plan symbols, host values, scenes of joined walls with openings cut.
- The exact solids map one to one onto IFC 4.3 extruded area solids and boolean results, so IFC exports stay exact.
