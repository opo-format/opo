# Creating walls in an application

Non-normative guidance for applications (Curva, a Rhino plug-in) on how users create OPO walls. It follows how VisualARQ and Revit do it, so users find familiar tools.

## Layers are hatched, never modelled

An OPO wall, and every other layered element (slab, roof, covering; decision 0031), is **one closed solid** in 3D, at every level of detail (decision 0028). Its layers are not geometry. The application shows them only as a hatch, where the wall is cut in plans and sections, and takes the bands from the engine (`layers` of the scene wall). Rules for applications:

- Draw, select, move and export the wall (or slab, or roof) as one solid. Never build a solid, mesh or object for each layer, and never show layer faces in 3D or elevation.
- Write the element to IFC as one element with one body (an `IfcWall`, `IfcSlab`, `IfcRoof`…). The layers go in its `IfcMaterialLayerSetUsage` and its plan outlines, not in extra parts.
- Layer solids come from items with `role: layer_solid`; the engine skips them in 3D. The engine also gives each layer's volume and plan footprint (proposals 0010, 0011, 0021). They are for quantities and for the hatch. They are not extra 3D objects.
- A layer is as high and as long as the wall. A layer that ends higher or lower than the wall was proposed (0018) and rejected: do not offer it.

## Who does what

- **The OPO wall** says what it needs: a `path` slot (an open polyline in plan) and its parameters (layers, location line, base and top constraints, offsets). From these the OPO engine builds the wall, its drawings and its joins (decision 0026, proposal 0006).
- **The application** decides how the user gives the path, and keeps it up to date while the user edits.

Every creation tool ends the same way: the application hands the engine a path and the parameter values.

## Creation tools

| Tool | VisualARQ | Revit | What the application passes to OPO |
|---|---|---|---|
| Draw by points (start, end, and on) | `vaWall`, drawn like a polyline | Wall → Draw: Line, with Chain | the clicked points as `path`; with chain off, one wall per segment |
| Rectangle, polygon | — | Draw: Rectangle, Polygon | one wall per side, joined at the corners |
| From existing lines | Wall: From Curves | Pick Lines (Tab picks a whole chain) | each picked line or polyline as a `path` |
| Change an existing wall's path | Wall: Set Path | edit the location line | the new `path` for the same wall |
| Arcs and free curves | From Curves (any flat curve) | Draw: arcs, circle | not yet: OPO paths are straight segments; curved walls are a later proposal |

## Options while drawing

| Option | VisualARQ | Revit | In OPO or the application |
|---|---|---|---|
| Wall type | style in the insert dialog | Type Selector | the application picks the OPO wall type |
| Which line of the wall follows the cursor | Alignment: left, centre, right | Location Line (wall centre, core centre, finish or core faces) | OPO parameter `location_line` |
| Height | height in the dialog | Height: up to a level, or unconnected | OPO parameters `top_mode`, `unconnected_height`, `base_offset`, `top_offset` |
| Offset from the clicked points or picked line | — | Offset | application: it moves the path before handing it over |
| Flip sides while drawing | — | Spacebar | application: it reverses the path (layers run left to right of the direction of travel) |
| Join with other walls | automatic | Join Status: allow or disallow | engine joins by default; the application may pass a join kind per wall end (`none`, `mitre`, `butt`; proposal 0009) |
| Keep the wall linked to the picked line | no (the link is lost) | Lock | application, if it chooses to |

## After creation

Dragging path points (the wall's `handles`), splitting, extending and trimming are application tools that change the `path`. The engine rebuilds the wall and its joins from the new path.
