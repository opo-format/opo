---
stage: 1          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: ""
spec_version: "0.2"
---

# 0061. Objects hosted in a roof slope: roof windows, chimneys, pipes

**Draft for the coordinator's review (2026-12-23). Not to merge before the coordinator has read it.** It builds on proposal 0048 (ceiling-hosted objects), so there is one hosting rule for areas, not two.

## Summary

A roof window, a chimney, a flue pipe or a rooflight can be placed **in a face of a pitched roof** by two measurements an architect uses: the distance **up the slope from the eaves** and the distance **along the eaves**. The roof gives the object its height, its tilt and its thickness, so when the slope changes the object follows. The object declares the **direction of its hole** (square to the slope, or straight down) and its void; the roof cuts every layer with it, in 3D, in the plan, in sections, in quantities and in IFC (an opening in the roof, filled by the object). Roofs that have holes drawn by hand are not touched.

## Motivation

How it works today. `roof-pitched` takes `holes`: polygons in plan, cut straight down through every layer. A roof window (`window-roof`) or a chimney (`chimney-fireplace`) is a free object. Nothing links them:

- the hole is drawn by hand and has to be kept in step with the object (same outline, same place);
- a roof window must be tilted to the slope and set to the height of the roof at that point, by hand: change the slope and it floats or sinks;
- a hole straight down is wrong for a roof window, whose frame is square to the slope; the real opening is an oblique prism;
- the object has no host, so IFC has no opening filled by the window.

What would change: the roof is a host (as a ceiling is, 0048). An architect says "roof window, 2nd slope, 1.80 m up the slope from the eaves, 2.40 m along the eaves" and gets the opening, the tilt and the height. Why it is needed: roof windows, chimneys and rooflights are in almost every house with a pitched roof (the ordinary-house check of 2026-12-23).

## Design

**1. Hosting is explicit (as 0048 §1).** An object is in a roof only when the application names the roof element as its host. An object not placed in a roof reads the roof inputs as `null` and behaves as today. No existing file changes.

**2. Which face and where.** The application gives, for each hosted object:

- `face`: which face of the roof, in one of two ways:
  - `face: n`, the **edge** of the roof's boundary whose slope the object is in, counted as `edge_slopes` counts them: edge *n* runs from boundary point *n* to point *n + 1* (a roof drawn over an `outline` counts its straight edges the same way). An edge that gives two pieces in a concave roof (proposal 0034, `piece`) also takes `piece` (default 1).
  - `face_at: [x, y]`, a **point in plan** that lies in the face (the roof's own coordinates). The face is the slope over that point. This is the safer way when the roof outline may change.
- `up`: metres from the **eaves line** of that face up the slope, measured **along the slope on the top surface**, to the lower edge of a window's opening (or, for an object that goes straight down, to its middle).
- `along`: metres **along the eaves** from the start of the edge to the middle of the opening, the same measure that `at` is for a window in a wall (the distance along the wall to the middle of the opening). Never negative; as for walls, there is no counting from the other end.
- `angle`: the turn of the object in the plane of the face, degrees counter-clockwise seen from above the roof (default 0: the object's x runs along the eaves, y up the slope).

**When the outline changes.** `face: n` follows the edge number. If a corner is added to or removed from the boundary, the numbers after it shift and the object **moves to the slope of the new edge n**, which may be a different slope. The engine cannot tell. Two protections: (a) with `face_at` the object stays on the slope that is over its point, however the corners are numbered; if the point no longer lies in one face (it is on a ridge or outside), the object is refused with a warning, never moved; (b) an application that uses `face` should record `face_at` as well: when both are given and the edge `face` does not carry the slope over `face_at`, the object is refused with a warning that names both ("face 3 is not the slope over (4.2, 1.0)"), so a shifted number is caught, not silently followed. Naming edges in the boundary is left out for now (a point list has no names).

The reference point is the origin of the object's coordinates: the middle of the lower frame edge for a window (`window-roof` is to be given that origin), the centre of the flue for a chimney.

**3. What the roof provides.** The roof's `host:` gains, besides `thickness`, `top` and `bottom` (as for a slab):

| name | meaning |
|---|---|
| `slope_angle` | the angle of the face, degrees |
| `slope_normal` | unit vector out of the face, up and outwards |
| `slope_up` | unit vector up the slope, in the face |
| `slope_along` | unit vector along the eaves, horizontal |
| `top_at` | the point of the top surface at the reference point (x, y, z) |
| `thickness` | total thickness square to the slope |
| `curved` | `true` for a face over an arc (a cone) |
| `run_up` | distance along the slope from the reference point to the upper edge of the face (ridge, hip or valley) |
| `run_down` | distance along the slope from the reference point to the lower edge of the face (eaves) |

`run_up` and `run_down` were added after the first version (amendment, 2026-12-27) so that a dormer can refuse to stand where its own roof would pass the ridge. They are measured on the line up the slope through the reference point.

All come from the same `roof_planes` result the roof's own slopes come from (proposal 0034), so they cannot disagree with the drawn roof. The object reads what it needs by inputs with `from:` as in 0048 (`from: "slope_angle"`, `from: "top_at"` …).

**4. Height and tilt follow; two ways to place a vertical object.**

- **direction `normal`** (roof windows, rooflights) is always placed **on the roof**, by `face`, `up` and `along`: the object's origin is `top_at`, its z is `slope_normal`, y is `slope_up`, x is `slope_along` (then `angle` about z). Change the slope, the thickness or the boundary and the frame follows; the object keeps its `face`, `up` and `along`.
- **direction `vertical`** (chimneys, flues, pipes, vents) has two modes, chosen by what the application gives:
  1. **Standing on the roof** (`face`/`face_at`, `up`, `along`): a vent pipe or a short flue. Its origin is the point of the top surface at that place, its z is straight up; when the slope changes the point moves with the roof, so the object slides with it in plan and in height.
  2. **Standing where it is** (`cuts`: the roof element it cuts, and the object's own plan position and height as for any free object): a real chimney starts at the floor or the foundation, passes through the house and only goes through the roof. The roof does **not** move it. The roof reads its void and cuts itself; change the slope and the hole follows, the chimney stays where it is and keeps its fireplace. The object declares the same `void`; the void must reach through the roof where the roof is at that place (a void that does not reach the roof cuts nothing, with a warning naming the object).

**One host.** An object cuts **one** element in this proposal (a roof here, a ceiling in 0048). A chimney that must also open two floor slabs does not do it yet: the slabs take their holes drawn by hand (`holes`), or each slab names the chimney's void by a later proposal on objects that cut several hosts. This is stated as a limit, not worked around.

**5. The direction of the hole.** The object says in its `host:` section:

```yaml
host:
  is_host: false
  hosts: ["IfcRoof", "IfcSlab"]
  direction: "normal"      # or "vertical"
  void:
    geometry: "void"
```

`void` is a solid in the object's own coordinates (a prism along z, or any straight-edged or round extrusion of 0047 stage 3), long enough to pass through the roof from below its underside to above its top. The roof cuts every layer with it by the same exact difference as a hole (proposal 0017): for `normal` an oblique prism square to the slope, for `vertical` a vertical prism. Each layer loses what it shares with the void; layers stay hatches (0031).

**6. Edges: ridge, valley, hip.**

- `normal` (roof window): the opening must lie **within one face**, with 1 mm tolerance. If the footprint of the void crosses a ridge, hip, valley or the eaves, or reaches the edge of the face, the roof **refuses the object with a warning that names the object and the edge** (for example: "roof window 'Velux 1' in face 3: its opening crosses the ridge; it is not cut") and cuts nothing for it. The application sees the warning in `warnings()`; the object is drawn where it is, uncut. Splayed linings that cross an edge may come later.
- `vertical` (chimney, pipe): may cross a ridge, hip or valley. A vertical prism is cut through each slope it crosses, and the area and volume it takes are counted slope by slope (as `holes` do now, `overlap_area`, proposal 0040). A chimney through the ridge works.
- A `vertical` void is refused if it crosses the **eaves** (it would cut the roof's edge, not a hole) with a warning.

**7. Curved faces.** For a face over an arc (a cone, proposal 0041) the object is **refused** with the reason "the face is a cone; objects are placed in plane faces only". Roofs with `outline` over arcs may still carry objects in their straight faces.

**8. Drawings and IFC.**

- Plan: the hole is drawn through all layers at the place the roof takes it (for `normal` the outline of the oblique prism on the top surface, dashed under the roof as the roof's own hole style).
- Section: the section across the opening cuts each layer by the void; the hatches stop at the opening.
- 3D and quantities: the roof is one solid less the void (0031); net volume and the area of each slope lose the opening exactly.
- IFC: the roof gets an `IfcOpeningElement` (`IfcRelVoidsElement`) for each void. A **roof window or rooflight** fills its opening (`IfcRelFillsElement`), as a door or window does in a wall. A **chimney or pipe that passes through** the roof only gets the opening: the chimney is its own element, not related to the roof by filling.

**9. Existing files.** None change. An object without a roof as host is as today. A roof with `holes` keeps them; hosted voids are cut in addition, in list order after the holes. Library objects `window-roof` and `chimney-fireplace` get the `host:` section in their own pull requests (one object each), and only take effect when an application names a roof.

## Drawbacks

- The roof must expose the frame of each face to the engine: a new `provides` table, and a hosted-in-roof placement in the engine (a sibling of 0048's area placement, with `face`, `up`, `along`).
- A window across a hip or ridge is refused rather than cut; real windows rarely cross one, but it is a limit.
- The oblique hole is a new kind of cutter for layers (today holes are vertical).

## Alternatives considered

- **Make the application compute a hole polygon and a tilt** (today). The hole and the object drift apart; changing the slope breaks the window.
- **Place by plan position only** (`at: [x, y]`). Simple, but architects measure up the slope, not in plan; a plan position changes the distance up the slope whenever the slope changes.
- **Position-based hosting** (an object inside a roof is hosted by it). Rejected as in 0048: it would move or cut existing files, and two roofs near each other are ambiguous.
- **Always cut straight down.** Rejected for roof windows: the frame is square to the slope; a vertical hole leaves gaps or cuts too much at 45°.

## Conformance tests

`conformance/hosted/roof-voids.json` with a fixture roof and window: (1) a window 1.80 m up and 2.40 m along on a 30° gable: tilt 30°, origin on the top surface, hole square to the slope, volumes of each layer (hand-calculated); (2) the same at 45°: the object follows; (3) a chimney straight down through the ridge: the hole crosses both slopes, areas counted slope by slope; (3b) a chimney from the ground (standing where it is, `cuts`) through a 30° roof, then the same at 45°: the chimney does not move and the hole follows the roof; (3c) a vent pipe standing on the roof by `up` and `along`: it moves with the roof when the slope changes; (4) a window crossing the ridge: refused with the warning, roof unchanged; (5) a window in a cone face: refused; (6) a roof with a hand-drawn hole and a hosted window: both cut; (7) an object not named as hosted: uncut, as before; (8) IFC: opening and filling relations for a window; a chimney gets the opening only; (9) a window in a valley face of an L roof (the piece rule).

## Open questions

1. A roof window row (several windows in one face) is several objects; a pattern object is left out.
2. Flashing and the upstand round a chimney are the object's parts, not the roof's.
3. Should an edge be nameable in the boundary (a list of names beside the points) so `face` survives a change of outline? Today `face_at` does that job.

(Settled by the coordinator, 2026-12-23: reference point is the lower edge of the opening for a roof window and the middle for a vertical object; `along` as for walls, never negative.)
