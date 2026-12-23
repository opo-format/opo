# Glossary

One meaning per word, used the same way in the spec, code, objects and conversations.

| Term | Meaning |
|---|---|
| **OPO** | Open Parametric Object, the format (say "oh-poh"). Write "OPO format" when the name alone is ambiguous. |
| **.opo / package** | A zip containing `object.ifcx`, optional `layers/` and `assets/`. |
| **Object** (definition) | One parametric generator, e.g. a single swing door. |
| **Source** | The YAML files an object is written in (`library/objects/<id>/`). Compiled into a package. |
| **Class template** | The generated object for one IFC class, built on an archetype; the starting point for library objects. |
| **Archetype** | One of eight geometric patterns templates are built on: point, linear, area, wall, hosted, flight, fitting, assembly. |
| **Library object** | A detailed object written from its sheet, refining a class template. |
| **Sheet** | The scope and specification part of an object (`sheet:` in `object.yaml`). |
| **Variant / type** | A named set of parameter values, e.g. "Concrete 200" wall type or "IPE 270". |
| **Size catalogue** | A layer of variants for one market or norm. |
| **System node** | The node in a size catalogue carrying that market's construction values; variants inherit it. |
| **Instance** | One placed object in a project file; not part of a package. |
| **Parameter** | A typed input value (length, choice, layers, property set…). |
| **Slot** | A drawn input (path, outline, boundary). |
| **Derived value** | A FEEL formula over parameters, slots and context. |
| **Check** | A FEEL condition with a severity and message. |
| **Rule set** | Swappable regional limits (stairs, accessibility…), switched on by a layer. |
| **Recipe** | The ordered geometry steps that build an object. |
| **Curve value** | A drawn line, loop or path given as points, as segments (`line`, `arc`, `spline`) or as a circle; operations and curve functions work on the true curve (spec §4.3, proposal 0012). |
| **Corner radius** | A radius on the inner vertices of a path of straight lines: the engine replaces each corner by the arc of that radius that touches both lines. A radius of 0 is the plain mitred corner; one that does not fit is reduced, with a note naming the vertex (spec §4.3, proposal 0026). |
| **Exact geometry** | Curves, regions bounded by them, and solids made by extrusion, sweep, revolve, union and difference, never a mesh in their place. The engine gives applications exact geometry only (decisions 0022, 0029). |
| **Loft body** | The exact solid of `loft`: closed sections with the same number of points, joined by side faces that are planar or twisted (bilinear patches), with the first and last sections, which must be flat, as caps. It may be part of a union, but not of a `difference` (spec §4.5, proposal 0027). |
| **End cut / mitred bend** | How the end of a linear member is cut: `square` (the default), `vertical`, `horizontal` or by a given `plane`; on an arc, read against its tangent. At each bend of a path of straight pieces both pieces are cut by the plane that halves the bend, so they meet face to face (spec §4.5, proposals 0008, 0025). |
| **Representation** | One drawable version of an object for a view and level of detail. |
| **LOD** | Level of detail: low (≤ 1:200), medium (1:100–1:50), high (≥ 1:20). |
| **Part category** | What a representation item is (`structure`, `insulation`, `finish`, `frame`, `leaf`, `sash`, `glass`…); a shared table says per category and level of detail whether it is drawn, hidden or shown as a symbol (spec §4.6, proposal 0005). |
| **Line class** | Semantic class of a 2D line: cut, projected, hidden, overhead, annotation. |
| **Hatch** | A fill pattern defined by line families, embedded in the object. |
| **Material** | Name, category, colour, cut hatch, surface pattern and data; embedded in the object. |
| **Port** | A connection point of a distribution element. |
| **Host** | The element a hosted object sits in and cuts: a wall, slab or roof (spec §4.7). |
| **Hosted object** | An object placed in a host that cuts a void in it: a door, window or opening. |
| **Host agreement** | The values a wall gives a hosted object (`host.thickness`, faces, cores, layers, exterior side…) and what the object gives back (its void, head and sill lines) (spec §4.7, proposal 0004). |
| **Void** | The shape a hosted object cuts out of its host. The host applies it; the hosted object draws only itself. |
| **Seat** | The plane of the host that a hosted object's y = 0 lines up with: the axis, a finished face, a core face or the core centre, plus an offset. |
| **Flip** | A named axis of a hosted object with its values, e.g. a door's hinge side (`x`) and swing side (`y`). The engine mirrors the object for each value; objects do not (decision 0030). |
| **Location line** | The reference line of a wall; its finished faces and core faces are given as offsets from it (spec §4.7). |
| **Core** | The layers of an element marked `core` or with the function `structure`; an element without such a layer is all core. Walls join and elements cut each other core to core (proposals 0007, 0011). |
| **Wall join** | Where walls of a storey meet (L, T or crossing). The application finds the joins; the engine computes the shapes, zone by zone: front finish, core, back finish (decision 0026, proposals 0006, 0009). |
| **Top line / bottom line** | Points `[distance, height]` along a wall's path that give the height of its top (or of its underside) where it slopes or steps; without one the top (or bottom) is flat (spec §4.7, proposals 0019, 0024). |
| **Top face** | A plane that cuts the top of a wall, given by its height at the start of the path and its slopes along and across it; the top is the lower of the face and the flat top or top line (spec §4.7, proposal 0024). |
| **Wrap / return** | A wall layer that wraps gains a strip beside each opening, and at each free wall end, running from its own face across the layers inside it to the far face; that strip is its return (proposal 0010). |
| **Cut between elements** | Where elements share space, one keeps it and the other loses it, layer by layer, by element kind and core (proposal 0011). |
| **Layout** | The division of a length into grid lines and bays by a pattern of sizes and a distribution rule (`layout`); a grid has one along the surface (`u`) and one up it (`v`) (proposal 0001 §1). |
| **Grid** | A surface (a baseline with heights, or a flat face) divided by two layouts into nodes, segments and cells; member objects are placed on the segments and panel objects in the cells (proposal 0001 §2). |
| **Cell** | The part of a grid between two neighbouring lines each way, with the id `c{column}.{row}`. An instance can give it another component, make it empty or lay a grid inside it (proposals 0001, 0028, 0031). |
| **Segment** (of a grid) | One piece of a grid line between two nodes, with the id `h{line}.{column}` or `v{line}.{row}`; a frame member is placed on it. Not the same as the segments of a curve value (proposal 0001 §2). |
| **Empty cell** | A cell whose component an instance sets to null: it keeps its place, id and segments, and nothing is placed in it (spec §4.4, proposal 0028). |
| **Hole** (in a grid) | An outline drawn on a grid's surface in the slot `holes`. Its inside is open: cells are cut into pieces and segments into runs, and a cell wholly inside it is empty. A hole is not a door or window (spec §4.4, proposals 0029, 0032). |
| **Support** | A member behind a grid's surface that follows no grid line, placed upright or level by a `supports` rule (spec §4.4, proposal 0030). |
| **Baked fallback** | Ready-made geometry for viewers that do not run recipes. |
| **Provenance** | `source` + `status` of a value (norm, maker, typical, illustrative, to_verify). |
| **Decision record** | A numbered file in `decisions/` recording one decision. |
| **Proposal** | A numbered file in `proposals/` changing the standard, moving through stages 0–3. |
| **Conformance suite** | Inputs and expected results every implementation must reproduce. |
