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

## What the engine does

- The wall's layers end on the face or the line, in 3D, in IFC, and in sections.
- A slab or roof cut against the wall is cut by the wall's real shape, not by its flat height. The roof loses nothing to the wall.
- `opo section` shows both with each layer hatched. Check your own result the same way.

## Checks

- The roof's underside and the wall's top agree to within rounding. If you set the wall's height by hand, the wall may leave a gap or stand into the roof: the engine does not move either.
- The top face and the top line may not slope 80° or more.
- A wall along an arc keeps its flat top (proposal 0013); curved roofs and arcs are not covered yet.
