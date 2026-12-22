---
status: accepted
date: 2026-12-22
deciders: maintainer
---

# 0031. Every layered element is one solid; its layers are drawn, not modelled

## Context

Decision 0028 made a wall one closed solid, with its layers shown as hatching where it is cut. Slabs, pitched roofs and the other objects built from the same layered template (coverings, plates, pavements) still gave every layer its own 3D solid, so their IFC body held one solid per layer and their 3D view showed the layer faces. The maintainer asked on 2026-12-22 for them to follow the wall ("roofs and slabs make them the way as walls").

## Options considered

- Keep layer solids in 3D for these elements: the two kinds of object differ, and applications must handle both.
- One solid in 3D; the layers kept as solids for hatching, cuts between elements (proposal 0011) and quantities only. Applications and the engine already need those solids, so nothing is lost.

## Decision

- Any element with layers (wall, slab, roof, covering and every other object built from a layered template) is **one closed solid in 3D** at every level of detail and in IFC.
- Its layers are hatches where it is cut, and layer solids for the engine's cuts and quantities. A layer solid is a representation item with `role: layer_solid`. It is left out of the 3D view, the elevation view and the IFC body; plan and section cuts are made from the layer items alone when there are any.
- The material layer set stays in IFC (`IfcMaterialLayerSetUsage`); quantities per layer stay.
- Plans, sections and quantities do not change.

## Consequences

- Library objects change: the 3D body becomes one solid, the layer solids get `role: layer_solid` (pull requests in `library`).
- The engine (opo-rs) skips `role: layer_solid` items in the model and reads them for the layers of an element and for cuts.
- Objects without any `role: layer_solid` item keep working as before: their model solids are their layers.
- The guide for applications says it (`docs/applications/creating-walls.md`).
