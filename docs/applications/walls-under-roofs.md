# Walls under a pitched roof

How an application ends a wall at the underside of a pitched roof, so that the wall and the roof share no space. Nothing new is needed in the format: a wall already has a **top face** (a plane) and a **top line** (a polyline), proposals 0019 and 0024. The engine cuts a wall that has either as the solid it is, so the roof keeps all of itself and the wall ends exactly on its underside.

Layers stay a hatch (decisions 0028 and 0031). The wall is one solid and so is the roof; their layers are drawn in sections, never modelled.

## What you need from the roof

The underside of a pitched roof is the top of its structure pulled down by the thickness of its layers, measured upright:

- `drop = (total layer thickness) / cos(angle)` (the roof's layers are square to the slope).
- Underside at the eaves = (height of the eaves top) − `drop`.
- Underside rises by `tan(angle)` for every metre towards the ridge.

The `roof-pitched` object in the library, with its defaults (outline 6 m by 4 m, gable, 30°, layers 0.005 + 0.16 + 0.2 = 0.365 m, ridge along the long side) and `elevation_offset` 3.0 m:

| | value |
|---|---|
| drop | 0.365 / cos 30° = 0.4215 m |
| underside at the eaves | 3.0 − 0.4215 = 2.5785 m |
| underside at the ridge (2 m in) | 2.5785 + 2 · tan 30° = 3.7332 m |

An application that has the roof's evaluated values can read these instead of working them out.

## An eaves wall (along the slope's fall)

The long wall under the eaves, path (0, 0) to (4, 0): the roof rises to the left of the path, across the wall. Give the wall a top face:

```
top_face_on: true
top_face_height: 2.5785      # the underside above the wall's axis, from the wall's base
top_face_slope_along: 0
top_face_slope_across: 30    # the roof's angle; positive rises to the left of the path
```

If the axis is not on the roof's edge, add `tan(angle)` times the distance from the edge to the axis to `top_face_height`. Draw the path so that the roof rises to its left, or use a negative `slope_across` if it rises to the right.

## A gable wall (across the slope)

The short wall under the gable, path (0, 0) to (0, 4): its top is the roof's underside along the wall, up to the ridge in the middle. Give it a top line (distance along the path, height above its base):

```
top_line: [[0, 2.5785], [2, 3.7332], [4, 2.5785]]
```

For a hipped or more complex roof, one point for each place the underside bends.

**Run the line past both ends of the path.** Beyond the first and last point the line stays level, and the corner of the wall beyond the end of its path (where it meets the eaves wall) is then higher than the roof's underside there. The result is a small wedge of wall inside the roof at each end. Add a point beyond each end that continues the slope, for example half a metre out:

```
top_line: [[-0.5, 2.2898], [0, 2.5785], [2, 3.7332], [4, 2.5785], [4.5, 2.2898]]
```

The same goes for a partition that ends at a gable or eaves wall under the roof. In the example house this leaves no shared space at any corner (opo-rs#284).

## A wall under a rounded roof corner

A roof with `corner_radius` (proposal 0041) rounds each convex corner of its outline with a cone about the corner's point on the wall line: the underside there is `z = z0 - k r`, where `r` is the distance from that point in plan, `k` the tangent of the slope and `z0` the height of the underside over the wall line. The top face of each wall (above) follows the flat roof plane. Round the corner and the cone is lower than that plane, by up to `k (r - d)`, where `d` is the distance across the wall: a wall under a 30 degree roof with a 1 m corner stands up to 18 cm into the roof if only the top face cuts it.

Cut the wall to the cone with the wedge of a cone in its `solids` list (proposal 0047, stage 4). For each corner, each of the two walls that meet there gets one entry:

- `op`: `subtract`.
- `solid`: a `revolution` about the vertical axis through the corner point on the wall lines (`center` and `axis` `[0, 0, 1]`), with `outer` the convex quadrilateral `(0, z0), (R, z0 - k R), (R, top), (0, top)` in radius and height, where `R` is a little more than the roof's corner radius and `top` is above the wall.
- The turn: `angle` is the turn of the wall line at the corner (45 degrees at a 135 degree corner), starting at the outward normal of the wall that leaves the corner and turning anticlockwise to the normal of the wall that arrives. Add 0.2 degrees on each side. The cone touches each wall's top face along the line square to the wall at the corner, and two surfaces that only touch leave slivers the engine cannot close; with the 0.2 degrees they cross.

The wedge shares space with the top face's cut; the engine takes the shared space once, exactly (opo-rs#412). The wall's layers, plan, sections, quantities and IFC volume follow the wedge, and the roof keeps all of itself. The pavilion example (`crates/opo-ifc/examples/pavilion` in opo-rs) builds these entries in `generate.py`.

A wall with arched, pointed or slanted openings takes the wedge too, where each opening passes right through the wall's two faces (opo-rs#414). An opening that meets the end of the wall or another cutter within its width is reported and the entry left out.

## What the engine does

- The wall's layers end on the face or the line, in 3D, in IFC, and in sections.
- A slab or roof cut against the wall is cut by the wall's real shape, not by its flat height. The roof loses nothing to the wall.
- `opo section` shows both with each layer hatched. Check your own result the same way.

## Checks

- The roof's underside and the wall's top agree to within rounding. If you set the wall's height by hand, the wall may leave a gap or stand into the roof: the engine does not move either.
- The top face and the top line may not slope 80° or more.
- A wall along an arc keeps its flat top (proposal 0013); curved roofs and arcs are not covered yet.
