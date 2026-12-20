---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/opo#68"
spec_version: "0.2"
---

# 0011. Cuts between elements: who keeps the space

## Summary

Where a wall, a slab, a column or a roof share space, one keeps it and the other loses it, layer by layer, by one fixed table in the spec. The application finds the pairs that overlap and may mark a pair to stay whole; the OPO engine computes the cut layers (decision 0026). The result is a solid for each layer, used for quantities and hatching, and one solid for each element. In drawings, touching parts with the same material have no line between them, beams included.

## Motivation

Curva Lite found that a scene joins walls (proposals 0006 and 0007) and cuts openings (proposal 0004), but slabs, columns and roofs take no part. The `area` template says that layers of the same material join with walls and other slabs without a line, but no engine code does it (opo-format/opo#68). Quantities are wrong where parts overlap, and drawings show lines that a builder would not draw.

Example: a wall of plaster 0.02, brick 0.2 (core) and plaster 0.02 is crossed by a slab of screed 0.06 on concrete 0.2 (core). On site the concrete runs against the brick and the plaster stops at the concrete. Today both elements are whole and the model counts the shared space twice.

The rules below were tried in VisualARQ 3.2 in 3D, and the maintainer settled the open points there (comment on #68): a stair, also one with a slab, cuts no wall or slab and is not cut by them; a roof and a wall both stay whole, with every mix of core and normal layers.

## Design

### Parts and layer classes

Every element has a **kind**, taken from its IFC class: `wall` (IfcWall), `slab` (IfcSlab), `column` (IfcColumn), `roof` (IfcRoof), `beam` (IfcBeam, IfcMember), `curtain_wall` (IfcCurtainWall), `stair` (IfcStair, IfcStairFlight). Other classes have kind `other` and never cut or get cut.

Each layer is **core** or **finish**. A layer is core when it is marked `core` or has the function `structure`. An element with no such layer is all core. A column, a beam and a curtain wall are all core. Layers of one element never cut each other.

### The table

For two overlapping layers, one **beats** the other, or both stay whole.

| Between | Who keeps the space |
|---|---|
| Wall and slab | 1. Core against core: the wall. 2. The slab's core against the wall's finishes: the slab. 3. The wall's core against the slab's finishes: the wall. 4. Finish against finish: both stay whole |
| Slab and slab | Core before finish, also when the core comes later in the list. Same class: the slab listed first |
| Column and wall | The column, against every layer |
| Roof and slab | Finish against finish: the roof. Everything else: both stay whole (open question 1) |
| Column and slab, beam, stair or curtain wall | Both stay whole |
| Beam and wall or slab | Both stay whole |
| Curtain wall and wall, slab, beam or column | Both stay whole |
| Roof and wall; stair and anything | Both stay whole (maintainer comment on #68, 15 Dec 2026) |
| Wall and wall | Proposals 0006 and 0007, unchanged |
| Same kind, anything not listed | Both stay whole |

"Listed first" is the order in which the application passes the parts. It must be stable between runs.

### Computing

Each layer loses the union of the **original** shapes of every layer that beats it. Using the original shapes makes the result independent of the order in which pairs are handled. It needs the "beats" relation to have no cycle; the table has none. A region held by two beaters is removed once. A layer that loses its whole volume stays in the result with volume zero.

Cuts use the layer solids after wall joins (proposal 0007). Overlap means shared volume: a shared face is not an overlap. The overlap is found on the exact solids in 3D, so a sloped slab, a roof and a wall of any height all work, and cuts act only over the height the parts share.

### Who does what

Following decision 0026:

- The **application** finds the pairs whose bounding boxes overlap and passes the parts in their listed order. It may also pass pairs that must stay whole (a user choice, "do not cut here"). It may not change the table.
- The **engine** computes the overlaps, applies the table and returns the result.

### Result

For each part, each layer: its solid after the cuts, its volume and its footprint region. For each part, one solid: the union of its remaining layers. The solid of a wall is still one closed solid at every level of detail (decision 0028). The layer solids are results for quantities and for hatching in plans and sections; they are not extra 3D objects for export.

Where two parts stay whole and overlap (finish against finish), their solids overlap. Decision 0028 says that one wall is one solid; it says nothing against two elements overlapping, and each element's own quantities stay right. A project that wants a total volume counts the shared space once, with the layer solids.

### Drawings

In plans and sections, the cut regions of touching parts with the same material merge, so no line is drawn between them. This applies to every pair of parts that touch or overlap, including beams. Layers of different materials keep their boundary line. This replaces the sentence in `spec/04-anatomy.md` that limits merging to walls and slabs.

## Drawbacks

- The engine now needs 3D intersection and difference of layer solids for every pair of near parts. Scenes with many slabs and walls cost more.
- Overlapping solids of finishes that stay whole look odd in a section view without hatching. The layers' own faces are not shown in 3D (decision 0028), so only quantities and drawings show it.
- A fixed table cannot fit every office's habit. A project cannot change it.

## Alternatives considered

- **The application cuts.** Rejected by the same reasoning as decision 0026: Curva, a Rhino plug-in and an IFC export would count different volumes.
- **A priority number on each layer (Revit's layer functions 1 to 5).** More control, more to learn, and objects must agree on a scale. A table for kind and class is easy to read and test. A per-layer priority can follow by proposal if needed.
- **Cut only in drawings, not in quantities.** The issue's tests are about volumes, which builders order by.
- **Make every layer its own 3D solid.** Decision 0028 says no for now.

## Conformance tests

New cases for the scene (the engine's join and cut input), each with exact volumes, within 1e-6 relative:

- **Test 1.** Wall 4 m long from z = −0.26 to 3 (plaster 0.02, brick 0.2 core, plaster 0.02, centred on y = 0) and slab 4 m long from y = −0.12 to 3, top at z = 0 (screed 0.06 on concrete 0.2 core). Wall 3.1296 → 3.0976 m³; screed 0.7488 → 0.7008; concrete 2.496 → 2.336. Plaster and screed still share 0.0096 m³.
- **Test 2.** The same, slab starting at y = −0.10. Wall 3.1296 → 3.1136; screed 0.744 → 0.696; concrete 2.48 → 2.32. Shared plaster and screed: 0.0048 m³.
- **Test 3.** Column 0.3 × 0.3 m in the middle of the wall, over its full height: wall loses 0.234720 m³, column nothing.
- **Test 4.** Two slabs of 4 × 3 m, tops at z = 0, overlapping in a strip of 1 × 3 m. First: screed 0.06 on concrete 0.2 core; second: concrete 0.2. First screed 0.72 → 0.54; first concrete 2.4 → 2.4; second 2.4 → 1.98.
- One case for each row of the table that says "both stay whole" (roof and wall, stair and slab, beam and slab, curtain wall and column): volumes unchanged.
- Order: the same scene with parts passed in a different order, where the table does not use the listed order, gives the same volumes.
- An application-supplied "whole" pair: no cut.
- Drawing: wall core and slab concrete touching in a section give one merged region without a line; a beam of the same material touching the slab merges too; different materials keep their line.

The values in tests 1 to 4 were calculated by hand from the issue and agree with its tables. They come from VisualARQ 3.2 trials and arithmetic, not from a norm.

## Open questions

1. **Roof against slab, other than finish against finish.** The issue gives only that row. *Recommendation:* both stay whole until the maintainer tries core against finish and core against core in VisualARQ.
2. **What is "core"?** Proposal 0007 says function `structure`; the class templates use a `core` flag, and the middle layer when none is marked. *Recommendation:* core is the `core` flag or the function `structure`, as written above, and the templates stop using the middle-layer fallback for cuts (an element with neither is all core). This needs a small template fix.
3. **Should a project change the table?** *Recommendation:* no. Only the application's "whole" pairs. Revisit if offices ask.
4. **Same class, same kind, same listing position** (two slabs given in no order). *Recommendation:* the application must pass an order; the engine refuses a scene without one.
5. **Does the layer solid belong in `.opo` exports or only in engine results?** *Recommendation:* engine results only (decision 0028).
