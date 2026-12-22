---
stage: 1          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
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
- `solid`: an exact solid, **inline**: the closed solid in the form the engine uses for its exact output (decision 0029: faces on NURBS surfaces, or planar faces with straight edges). The format is the one the engine writes for `opo exact`; the stage-2 text pins it down.

An empty list or a missing slot gives exactly the object of today.

### Where it is applied

After the recipe, before everything that reads the body:

1. the recipe builds the body as today (a wall's solid with its openings cut, a slab with its holes, a roof with its planes);
2. for each entry in list order: `add` replaces the body by its union with the solid, `subtract` by its difference;
3. the result is the body.

A later solid works on the result of the earlier ones (question 3 of the issue: yes, in order). A subtract that touches nothing, or an add that lies wholly inside the body, changes nothing. A solid that is not closed is invalid: the entry is reported and left out.

### Reaching IFC, quantities and drawings

- **IFC:** the body is written as one solid, as for every wall (decision 0028). The list is not written as an entity, so no new IFC class is needed.
- **Quantities:** volumes and areas are measured on the body after the list (proposal 0021). A subtract that removes part of a wall's side face changes the side and footprint areas accordingly.
- **Plan and section:** the cut is the cut of the body at the plan height. The layer bands of a wall are cut by the subtracted solids like an opening (proposal 0011); an added solid is drawn as one part with the material of the core layer (open question 3).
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

1. A slab with the list above: volume 4.625 m³, to 1e-9.
2. The same list in the other order: the same body.
3. An empty list, and no list: the same body as without the slot.
4. A subtract that misses the body: unchanged. An add wholly inside: unchanged.
5. A later solid that depends on an earlier one: an add of a block, then a subtract that cuts the block and the slab together; the cut passes through both.
6. A wall with an opening and a subtract: the opening's cut and the subtract's cut are both in the body; the side area counts both.
7. An open (not closed) solid is reported and the body is as without it.

## Open questions

1. **Which objects.** Recommendation: walls, slabs and roofs now, then every object with one solid body.
2. **Inline or by id.** Recommendation: inline.
3. **Material and layers of an added solid in a wall.** Recommendation: the material of the core layer, one part, until a use shows the need for more.
4. **The exact form of an inline solid.** Recommendation: the form of `opo exact`, fixed in the stage-2 spec text.
