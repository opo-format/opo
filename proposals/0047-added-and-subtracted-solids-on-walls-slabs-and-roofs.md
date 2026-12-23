---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/library#276"
spec_version: "0.2"
---

# 0047. Added and subtracted solids on walls, slabs and roofs

## Summary

A wall, a slab or a roof gets one optional input, `solids`: an ordered list of `{op, solid}` with `op` either `add` or `subtract` and `solid` an exact solid given inline. The engine applies the list after the recipe, in order: each `add` unions the solid into the body and each `subtract` removes it. No list, or an empty list, gives the object of today. The body that results is what is drawn, written to IFC as one body and measured for quantities. The solids are data of the object, never baked into its geometry, so an application can edit or remove them.

## Motivation

Curva has VisualARQ-style Add Solids, Subtract Solids and Extract Solids. The solid must stay editable, so it is kept as data on the object. Doors and windows already cut walls through the host path (proposals 0004 and 0011), and openings in slabs through holes. A free solid (a niche, a chase, a bracket block, a cutter coming from another object) has no way in. Library#276 asks for it, and its comment adds interferences: a subtract whose solid comes from another object. OPO only needs the solid to subtract; which object it came from is the application's record (Curva's object memory), so nothing more is needed here.

Example used below: a slab of 6 × 4 m, 0.2 m thick, with `solids` = `[{op: "subtract", solid: a box of 1 × 1 × 0.5 m through the slab}, {op: "add", solid: a box of 0.5 × 0.5 × 0.1 m standing on the slab}]`. The body's volume is 6 × 4 × 0.2 − 1 × 1 × 0.2 + 0.5 × 0.5 × 0.1 = 4.8 − 0.2 + 0.025 = 4.625 m³.

## Design

All lengths are metres (decision 0005).

### The input

`solids` is a slot of a new type `solid_list` on the class templates of walls, slabs and roofs (archetypes `wall` and `area`, and the roof classes). Each entry is `{op, solid}`:

- `op`: `add` or `subtract`.
- `solid`: an exact solid, **inline**: the closed solid in the form the engine writes for its exact output (`opo exact`, decision 0029), that is the JSON of a solid: `{"kind": "extrusion", "outer": loop, "holes": [loop, ...], "direction": [x, y, z]}` or `{"kind": "union", "of": [solid, ...]}`, where a loop is a list of curves `{"degree": 1, "knots": [...], "points": [[x, y, z], [x, y, z]], "weights": [1, 1]}` that join end to end. Stage 2 supports the solids that are extrusions of flat loops of straight edges (with holes), and unions of them. Every other kind of solid the engine can write (a revolution, a loft body, a face, a difference) and any curved edge is **refused**, never meshed, with the reason and the entry's position (decision 0029). An entry may carry other keys (an id, a `ref`); the engine ignores them.

An empty list or a missing slot gives exactly the object of today.

### Where it is applied

After the recipe, before everything that reads the body:

1. the recipe builds the body as today (a wall's solid with its openings cut, a slab with its holes, a roof with its planes);
2. for each entry in list order: `add` replaces the body by its union with the solid, `subtract` by its difference;
3. the result is the body.

A later solid works on the result of the earlier ones (question 3 of the issue: yes, in order). A subtract that touches nothing, or an add that lies wholly inside the body, changes nothing. A solid that is not closed, or one the engine cannot use, is invalid: the entry is reported (its position in the list, `solids: entry 2 (subtract): …`) and left out, so the body is as it was before that entry. An entry after it is still applied.

**The result.** The result is written so that its parts never overlap ("last writer wins": each part of the body, and each added solid, is cut by the later entries that overlap it), so a union of the parts has the volume of its parts, and an application builds it with its own booleans. A subtract-only list is one difference of the body. The **layer solids** (items with `role: layer_solid`, decision 0031) follow the same list: they lose what is subtracted and what an add covers, and the core layer gains what is added, as one part of its material. So the layers still add up to the body, layers stay hatches, and an added solid is not a new layer (decisions 0028 and 0031).

### Reaching IFC, quantities and drawings

- **IFC:** the body is written as one solid, as for every wall (decision 0028). The list is not written as an entity, so no new IFC class is needed.
- **Quantities:** volumes and areas are measured on the body after the list (proposal 0021). A subtract that removes part of a wall's side face changes the side and footprint areas accordingly.
- **Plan and section:** the cut is the cut of the body at the plan height. Plans and sections derived from the model follow the changed solids. The authored cut areas of a plan (a wall's layer bands and outline) are cut by the section of the subtracted solids at the plan's cut height, like an opening (proposal 0011); the outline and the core layer gain the section of an added solid, drawn as one part with the material of the core layer. Projected lines (a slab's edges) do not change.
- **Joins and cuts between elements** (stage 3 of the work): a wall of a scene gets the list in its solid, its plan layers, the layers it keeps after the cuts between elements, its vertical section across the wall and the volume of each layer; a slab or a roof with a list takes part in the cuts between elements with the layers the list leaves. A subtract does not depend on the order of the cuts. An added solid is not cut by the other elements: where it reaches into another element both keep the space. (Changed by proposal 0058: an added solid is cut with its host.) Conformance: `joins/solid-list-scene.json`. Spec text: `spec/04-anatomy.md`.
- **Openings and doors** keep their path. Their cuts are made first; the list is applied after.

### Which objects

Walls, slabs and roofs first (open question 1: other objects with one solid body can take the same slot later without a change to the rule).

## Drawbacks

- An inline solid makes the file larger; many identical cutters repeat their data.
- Booleans on exact solids can fail for degenerate shapes; the entry is then reported with its position and the body is left as it was before it.
- A wall's layers have no place in the added solid: it takes one material.

## Alternatives considered

- **A solid by id.** The engine would need to resolve ids, which means a library of solids it does not have. The application can resolve ids itself and pass the solid inline. Recommendation: inline only; an id may be stored beside it (as a `ref` the engine ignores) for the application's use.
- **A new kind of object that the wall hosts.** More machinery; the list is the same idea as an opening, as the issue says.
- **Bake the solid into the geometry.** Not editable; the point of the issue is that it stays data.

## Conformance tests

`conformance/objects/solid-list-slab.json` and `solid-list-wall.json` (fixtures `examples/solids/solid-list-slab` and `solid-list-wall`) hold cases 1 to 7 and more: the wall's plan areas, entries with an `ref`, a hole filled again, refusals. Case 6 counts the volume of the wall and the plan areas of its layers; the side area is a quantity of IFC (proposal 0021) and follows from the volume.

1. A slab with the list above: volume 4.625 m³, to 1e-9.
2. The same list in the other order: the same body.
3. An empty list, and no list: the same body as without the slot.
4. A subtract that misses the body: unchanged. An add wholly inside: unchanged.
5. A later solid that depends on an earlier one: an add of a block, then a subtract that cuts the block and the slab together; the cut passes through both.
6. A wall with an opening and a subtract: the opening's cut and the subtract's cut are both in the body; the side area counts both.
7. An open (not closed) solid is reported and the body is as without it.

## Questions, answered at stage 2

1. **Which objects.** Walls, slabs and roofs now (the class templates `IfcWall`, `IfcSlab` and `IfcRoof` of the library), then every object with one solid body, with the same slot.
2. **Inline or by id.** Inline. An id may stand beside the solid (`ref`); the engine ignores it.
3. **Material and layers of an added solid in a wall.** The material of the core layer, one part: the core layer's solid gains it. It is not a new layer, and the other layers lose what it covers.
4. **The exact form of an inline solid.** The JSON of `opo exact`, as in *The input*. Supported: extrusions of flat loops of straight edges (with holes), and unions of them. Refused with a reason: curved edges, revolutions, loft bodies, faces, differences, loops that do not close, solids with no thickness, an entry that would leave nothing.

## Stage 4: the wedge of a cone (opo-rs#316)

A wall that ends under a roof with rounded corners (proposal 0041, true cones) is cut by the cone surface, not by a plane: at the outer corner of the wall the roof is lower than along the wall's axis. The list takes one more kind of solid for that, the **revolution of a convex profile of straight edges** (no rise, no holes, a full turn or less), most often the space above a cone. It is kept exact in volume, IFC and quantities, and drawn as 64 steps to a full turn; a section through the axis is exact, any other section is drawn in straight steps. Without the cone the wall overlapped the roof by up to 0.18 m at such a corner (the pavilion of opo-rs#312); files that have no list, or no revolution in it, do not change. Conformance: the case `cone wedge` of `joins/solid-list-scene.json`, worked out to 30 digits by the closed form of the integral.

### Stage 4, part 2: walls with arched openings (opo-rs#414)

Today a wall whose body has an arched, pointed or slanted opening (an extrusion with curved edges that is not a circle) does not take a list: every entry is reported and left out. The pavilion's hall walls under the rounded roof corners have such openings, so four of six could not follow the cone.

Change: such an opening is accepted where it passes right through the two parallel faces of the wall (its cross-section wholly inside the faces): it takes out its cross-section times the wall's thickness along its direction, exactly. The body may be several extrusions (the parts of a wall at a join). A wedge of a cone may share space with straight cuts of the wall (the top face, the openings): the shared space is taken once, exactly. Anything else that meets the end of a wall or another cutter within its width is reported as before. Existing files: none change; only lists that were refused work.
