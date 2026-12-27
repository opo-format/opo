# Slabs and their holes

How an application draws and reads the holes of a slab (or any area with `holes`; proposal 0050).

- **A hole lies inside the slab.** It must be at least 1 mm from the boundary: a hole that touches the edge is refused. Draw it as a notch in the boundary instead.
- **Holes may touch each other.** Two holes may meet in one corner point or share part of an edge. The slab is the area left, and its quantities are exact: the net area is the gross area less the areas of the holes.
- **Holes must not overlap.** Overlapping holes are refused, and so is a gap of less than 1 mm between two holes that do not touch. If your user draws overlapping holes, unite them before you give them to the engine.
- **Messages name the slot and the holes**, for example "slot holes: holes 1 and 2 overlap". Show them next to the drawing.

## A corner that two holes share

Where two holes meet in a single point, the material on either side meets only along a vertical line of no width. The solid is valid and has the right volume, but that one edge is shared by four faces. A strict geometry kernel (a program that insists on solids with two faces to every edge) may flag it, or repair it. If your user hits this, offer to move one hole away by at least 1 mm, or to join the two holes into one outline.

## Holes cut by the objects that pass through the slab (proposal 0068)

A stair, a lift or a shaft opens the slab above it. The engine works the outline out; your application calls one function on the scene before it draws or exports it.

```rust
let report = opo_engine::resolve_slab_cuts(&mut scene)?;   // scene: serde_json::Value
for line in &report.warnings { /* show them; they never stop anything */ }
```

What it reads, and what it does:

- A slab (an entry of `elements`) lists `opened_by`: `[{"object": K, "level": "upper" | "lower", "clearance": 0.05}]`, K being the place of the object in `objects` (it needs `at`, and `angle` if turned).
- Each such object says in `slab_cut` what is cut at that level: `{"mode": "auto"}` (the object's own outline), `{"mode": "edited", "outline": [...], "auto_outline": [...]}` (the outline the user edited; `auto_outline` is the one it was edited from, to warn if the object changed since) or `{"mode": "none"}` or nothing (the slab stays whole).
- The outlines are added to the slab's `inputs.holes`, after the holes it already has. A scene without `opened_by` is left exactly as it is, so the same file comes out as before.
- An edited outline that runs past the slab's edge is refused by the slab with its usual message (`hole … is not inside boundary`); keep the outline inside the slab or move the object.

The result lists, for each slab it changed, the openers and the outlines added, in the scene's coordinates, if you want to check them against your own model. `opo scene`, `opo exact` and `opo audit` call this same function; `opo exact scene.json -o file.ifc` writes the objects that stand free (no `wall`, no `element`) beside the slab, with the slab's holes in its outline.
