# Proposals (OPO Enhancement Proposals)

Changes to the standard move through stages 0–3 (`docs/workflow.md`, decision 0018). Copy `template.md` to `NNNN-title.md` and open a pull request at stage 1.

| # | Proposal | Stage |
|---|---|---|
| [0001](0001-grid-systems-and-swappable-components.md) | Grid systems and swappable components | 2 (candidate) |
| [0002](0002-yaml-source-format.md) | YAML source format | 2 (candidate) |
| [0003](0003-loft.md) | Loft | 2 (candidate) |
| [0004](0004-host-agreement.md) | Host agreement: what a wall gives a door, and what a door gives back | 2 (candidate) |
| [0005](0005-lod-part-categories.md) | Levels of detail follow part categories | 2 (candidate) |
| [0006](0006-wall-joins.md) | Wall joins | 2 (candidate) |
| [0007](0007-layer-joins-core-to-core.md) | Layer joins: core to core | 2 (candidate) |
| [0008](0008-linear-ends-and-bends.md) | Linear members: cut ends and mitred bends | 2 (candidate) |
| [0020](0020-rotate-about-any-axis.md) | Rotate about any axis: windows that open on a level hinge | 2 (candidate) |
| [0019](0019-the-engine-reads-the-wall-top-line.md) | The engine reads the wall top line | 2 (candidate) |
| [0018](0018-layers-ending-above-or-below-the-wall.md) | Wall layers that end lower or higher than the wall | rejected |
| [0028](0028-empty-cell-in-a-grid.md) | An empty cell in a grid | 1 (draft) |
| [0029](0029-openings-of-any-size-in-a-grid.md) | Openings of any size and place in a grid | 2 (candidate) |
| [0028](0028-empty-cell-in-a-grid.md) | An empty cell in a grid | 2 (candidate) |
| [0026](0026-rounded-corners-on-paths.md) | Rounded corners on paths: a corner radius, and openings that keep their place | 2 (candidate) |
| [0025](0025-end-cuts-on-arcs-for-linear-members.md) | End cuts on arcs for linear members | 2 (candidate) |
| [0024](0024-wall-top-line-on-bent-paths-bottom-line-and-face-cut.md) | Walls: top line on bent paths, a bottom line, and a top cut by a face | 2 (candidate) |
| [0027](0027-exact-loft.md) | Exact loft: winders and other twisted solids | 2 (candidate) |
| [0041](0041-roofs-over-curved-edges.md) | Roofs over curved edges: true cones | 2 (candidate) |
| [0040](0040-overlap-area-of-two-polygons.md) | The area two polygons have in common | 2 (candidate) |
| [0070](0070-instance-ifc-properties.md) | A project gives an element its own IFC properties, with their source | 2 (candidate) |
| [0071](0071-material-density-and-colour-sources.md) | Source and status for a material's density and colour; colour written to IFC | 2 (candidate) |
| [0068](0068-slab-opening-of-a-stair.md) | A stair gives the outline of the opening it needs in the floor above | 1 (draft) |
| [0064](0064-flat-roof-falls-to-drains.md) | Falls to drain points and lines, as exact flat faces | 2 (candidate) |
| [0060](0060-closed-polyhedron.md) | Flat-faced solids handed over as one closed solid, on request (`flat_solids`) | 2 (candidate) |
| [0065](0065-frame-inside-the-outline.md) | A grid whose frame sits inside the outline (`inset`) | 2 (candidate) |
| [0063](0063-spiral-step.md) | A spiral step: a sector with a flat top and an underside that rises with the angle | 2 (candidate) |
| [0066](0066-sizes-and-turn-of-a-connection-point.md) | Sizes and turn of a connection point (shape, diameter, width, height, up) | 1 (draft) |
| [0058](0058-added-solids-are-cut-with-their-host.md) | Added solids are cut with their host | 2 (candidate) |
| [0057](0057-plan-of-the-floor-above.md) | The plan of the floor a stair arrives at | 2 (candidate) |
| [0056](0056-cut-height-of-a-derived-plan.md) | A derived plan may set its own cut height | 2 (candidate) |
| [0055](0055-overhead-items-in-derived-plans.md) | Items of a derived plan drawn from above and not cut | replaced by 0056 |
| [0050](0050-holes-may-touch.md) | Holes in a drawn area may touch each other | 2 (candidate) |
| [0048](0048-ceiling-hosted-voids.md) | Ceiling-hosted objects cut a hole in their ceiling | 2 (candidate) |
| [0047](0047-added-and-subtracted-solids-on-walls-slabs-and-roofs.md) | Added and subtracted solids on walls, slabs and roofs | 2 (candidate) |
| [0046](0046-wall-join-per-end-saved-on-the-wall.md) | How a wall meets another is saved on the wall, per end | 1 (draft) |
| [0042](0042-provenance-for-constants-and-options.md) | Provenance for constants in formulas and for options of a choice | 2 (candidate) |
| [0034](0034-roof-planes-over-any-boundary.md) | Roof planes over any boundary: the weighted straight skeleton | 2 (candidate) |
| [0033](0033-a-flat-face-as-a-part.md) | A flat face as a part: a surface with no volume | 2 (candidate) |
| [0030](0030-supports-behind-the-panels.md) | Supports behind the panels | 2 (candidate) |
| [0021](0021-wall-side-and-footprint-areas.md) | Wall quantities measured from the solid: footprint and side areas, weights by layer | 2 (candidate) |
| [0022](0022-property-set-values-from-ifc-properties.md) | Property set values come from `opo::ifc.properties` first, then from parameters | 2 (candidate) |
| [0023](0023-drawing-parts-that-overlap.md) | Drawing parts that overlap and stay whole | 2 (candidate) |
| [0017](0017-exact-solid-difference.md) | Exact solid difference: holes and level edges in sloped slabs | 1 (draft) |
| [0016](0016-curve-helpers-bounds-and-offset.md) | Curve helpers: bounds and offset | 1 (draft) |
| [0015](0015-exact-curved-sweeps.md) | Exact curved sweeps: stairs, railings and beams along arcs | 1 (draft) |
| [0014](0014-sloping-and-leaning-curtain-walls.md) | Curtain walls that lean, or have an outline that is not a rectangle | 1 (draft) |
| [0013](0013-curved-walls.md) | Walls along arcs and free curves, with openings in them | 1 (draft) |
| [0031](0031-a-grid-inside-one-cell-and-rows-of-different-heights.md) | A grid inside one cell, and rows of different heights | 2 (candidate) |
| [0032](0032-holes-in-a-grid-on-a-polygon-surface.md) | Holes in a grid on a polygon surface | 2 (candidate) |
| [0012](0012-arcs-and-curves-in-inputs.md) | Arcs and curves in drawn inputs | 2 (candidate) |
| [0011](0011-cuts-between-elements.md) | Cuts between elements: who keeps the space | 2 (candidate) |
| [0010](0010-layers-wrap-openings-and-ends.md) | Wall layers wrap round openings and wall ends | 2 (candidate) |
| [0009](0009-choose-how-walls-meet.md) | Choose how walls meet: not joined, mitre or butt | 2 (candidate) |
| [0074](0074-setting-aliases.md) | Old names of a setting keep working (aliases) | 2 (candidate) |
| [0072](0072-objects-hosted-in-two-walls.md) | Objects in two walls at a corner (corner windows) | 2 (candidate) |
| [0073](0073-host-curvature.md) | The host says whether the wall is curved | 1 (draft) |
| [0075](0075-host-top-max-and-min.md) | The highest and the lowest surface under an object (`host.top_max`, `host.top_min`) | 2 (candidate) |
