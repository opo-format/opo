---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/library#276"
spec_version: "0.2"
---

# 0058. Added solids are cut with their host

**Decided by the coordinator under the maintainer's standing delegation on 2026-12-23** (Lourenço: "your decision count as mine the owner"), not by the maintainer himself. Changes proposal 0047, which says an added solid is not cut by the other elements.

## Summary

A solid that the `solids` list of a wall adds (proposal 0047) joins the core layer of the wall **before** the openings and the cuts between elements. So the openings of the wall cut it, through its whole depth, and the other elements cut it as they cut the core layer; a wall under a top line, a top face or over a bottom line cuts it to its shape. The result stays one solid, and layers stay hatches (decisions 0028 and 0031). An added solid that disappears completely is reported, never dropped in silence.

## Motivation

How it works today (0047, stage 3): the wall is built, cut by its openings and by the other elements, and then the list is applied. An added solid is cut by nothing. A pilaster 0.4 m wide on the front face of a wall, over a door, stands in the door opening. A pilaster 3.5 m high on a wall under a roof plane sticks through the roof. A wall that has a pilaster and a slab over it shares the space with the slab twice. IFC cannot hold this either: an opening of an IFC file voids the whole wall, the added solid too, so the exporter refuses a wall whose added solid reaches into an opening (opo-rs#363).

An architect expects the door to go through the pilaster as it goes through the wall, and the roof to cut both. IFC already works this way, so file and engine then agree.

## Design

All lengths are metres (decision 0005).

1. **An added solid is part of the core layer, before the cuts.** For the cuts between elements (proposal 0011) each solid that the list adds is one more layer of its wall, of the same kind as the core layer (it takes space from the layers the core layer takes space from, and loses space to the layers that take it from the core layer). The result does not depend on the order of the cuts. A subtract stays what it was: it takes its space out of every layer of the wall, after the cuts.
2. **Openings go through the full depth of the added solid.** An opening of the wall (a door, a window, an opening element) is the band that its footprint along the wall makes, between its lowest and highest height, **without a limit across the wall**. It cuts an added solid through the whole depth of the solid, also where the solid stands proud of the wall: a pilaster over a door loses the part in front of the opening on the front face (or the back face) and keeps the part above it. It is true on both faces of the wall.
3. **The shape of the wall cuts it.** A wall under a top line (0019), under a top face or over a bottom line (0024) cuts an added solid to the same line or face. Where the wall has no top line or bottom line, an added solid is not cut at the flat top or the base of the wall: a post may stand on the top of a wall (0047).
4. **The result stays one solid.** The cut solid is united into the core layer as one part. Layers stay hatches. The solid of the wall, its layers after the cuts, its plan, its vertical section and the volume of each layer all use the cut solid, so they agree; the net volumes of the layers add up to the volume of the solid. The gross volume of the core layer counts the added solid as it is before the openings and the cuts between elements (and after the shape of the wall).
5. **Slabs and roofs.** A slab or a roof has the list in its recipe, so the added solid is a part of its core layer when the scene cuts the elements: the cuts between elements apply to it as to the layer. An object placed in a slab (proposal 0048) cuts its host as far as its own void goes; it does not reach through a solid the list adds.
6. **Nothing drawn vanishes in silence.** An added solid that has no part left is reported, with its position in the list, in the warnings of the evaluation (`opo check`, and the notes of a wall of a scene). That is the case when:
   - it lies wholly inside the body, so it adds nothing;
   - the entries after it take all of it away; or
   - in a scene, the openings, the cuts between elements and the shape of the wall take all of it.
7. **IFC.** The wall of an IFC file is the solid before its openings (they are elements of their own) with the list; an added solid is cut by the openings of the wall through its whole depth in that solid, so the file holds what the engine builds, and nothing is refused. The cuts between elements are not part of an IFC file (as before).

## Effect on existing files

None for a file without a list: the engine builds the same geometry, byte for byte (shown on the library at the commit of this change, built by the engine before and after). A file with a list changes only where an added solid meets an opening or another element or the shape of the wall (items 1 to 3): for an added solid that overlaps none of them nothing changes. The change adds a warning where an added solid adds nothing (item 6); the two cases of `objects/solid-list-slab.json` that had an empty list of warnings for that now name it.

## Drawbacks

- An added solid that is cut by an element that beats the core layer is cut where the wall itself is cut: the result depends on how the core layer is cut (proposal 0011), which an application must follow.
- The gross volume of the core layer counts an added solid wholly (where it overlaps the core layer too), as before.

## Alternatives considered

- **Keep the list after the cuts and say so** (0047 as it is): an added solid shows in the door and under the roof; a pilaster over a door is wrong in the drawing. Rejected by the maintainer's example.
- **Cut an added solid only by the part of the opening that lies in the wall**: the part that stands proud would stay. Rejected: a door goes through the whole pilaster.
- **Write the cut as an opening that is longer in IFC**: the exporter would change the opening element, which belongs to the door. The cut is written into the wall's solid instead.

## Conformance tests

`conformance/joins/solid-list-cuts.json` (fixtures `examples/solids/solid-list-layered-wall`, `examples/solids/solid-list-top-line-wall` and `examples/door/single-swing-door`), numbers worked out by hand in the notes of each case:

- a pilaster over a door, on the front face and on the back face: 0.4 x 0.1 x 3 m, the door 2.1 m high; 0.084 m3 is cut away, 0.036 m3 is left; body 3.0513 m3; layers, section across the door and plan;
- a pilaster beside the door: unchanged by the door;
- a block wholly inside the opening: not drawn, reported; a block wholly inside the wall: adds nothing, reported;
- a pilaster under a top line (3 m rising to 4 m): 0.14 m3, body 4.165 m3; a block wholly above the line: not drawn, reported;
- a pilaster through a slab: the slab loses 0.008 m3 to the core layer (1.992 m3).

`conformance/objects/solid-list-slab.json`: the warnings of an add wholly inside the slab and of an add that a later subtract takes away.

## Open questions

None for this change. Left for later: a hosted object's void in a slab (0048) that goes through a solid the list adds to the slab.
