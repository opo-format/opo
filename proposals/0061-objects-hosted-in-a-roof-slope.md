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

- `face`: the **edge** of the roof's boundary whose slope the object is in, counted as `edge_slopes` counts them: edge *n* runs from boundary point *n* to point *n + 1*. A roof drawn over an `outline` counts the straight edges the same way. An edge that gives two pieces in a concave roof (proposal 0034, `piece`) takes `piece` (default 1).
- `up`: metres from the **eaves line** of that face up the slope, measured **along the slope on the top surface**, to the object's reference point.
- `along`: metres from the start of that edge, **along the eaves** (horizontal, parallel to the edge), to the reference point.
- `angle`: the turn of the object in the plane of the face, degrees counter-clockwise seen from above the roof (default 0: the object's x runs along the eaves, y up the slope).

The reference point is a point of the object's own choosing (the middle of the opening for a window, the centre of the flue for a chimney); it is the origin of the object's coordinates. A face is also named by its place if the application prefers: `at: [x, y]` in plan names the face that point is in (the object is placed there, not hosted by position: the application still names the roof).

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

All come from the same `roof_planes` result the roof's own slopes come from (proposal 0034), so they cannot disagree with the drawn roof. The object reads what it needs by inputs with `from:` as in 0048 (`from: "slope_angle"`, `from: "top_at"` …).

**4. Height and tilt follow.** The engine puts the object's origin at `top_at` and turns it so that:

- **direction `normal`** (roof windows, rooflights): the object's z is `slope_normal`, y is `slope_up`, x is `slope_along` (then `angle` about z);
- **direction `vertical`** (chimneys, pipes, vents): the object's z is straight up, and `up`/`along` give its plan position; it stands on the roof at that point.

Change the slope, the thickness or the boundary and `top_at` and the frame change with them; the object keeps its `face`, `up` and `along`.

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

- `normal` (roof window): the opening must lie **within one face**, with 1 mm tolerance. If the footprint of the void crosses a ridge, hip, valley or the eaves, or reaches the edge of the face, the roof **refuses the object with a warning that says which edge** and cuts nothing for it. The application sees the warning in `warnings()`; the object is drawn where it is, uncut. Splayed linings that cross an edge may come later.
- `vertical` (chimney, pipe): may cross a ridge, hip or valley. A vertical prism is cut through each slope it crosses, and the area and volume it takes are counted slope by slope (as `holes` do now, `overlap_area`, proposal 0040). A chimney through the ridge works.
- A `vertical` void is refused if it crosses the **eaves** (it would cut the roof's edge, not a hole) with a warning.

**7. Curved faces.** For a face over an arc (a cone, proposal 0041) the object is **refused** with the reason "the face is a cone; objects are placed in plane faces only". Roofs with `outline` over arcs may still carry objects in their straight faces.

**8. Drawings and IFC.**

- Plan: the hole is drawn through all layers at the place the roof takes it (for `normal` the outline of the oblique prism on the top surface, dashed under the roof as the roof's own hole style).
- Section: the section across the opening cuts each layer by the void; the hatches stop at the opening.
- 3D and quantities: the roof is one solid less the void (0031); net volume and the area of each slope lose the opening exactly.
- IFC: an `IfcOpeningElement` in the roof (`IfcRelVoidsElement`) filled by the hosted object (`IfcRelFillsElement`), as for doors and windows in walls. A `vertical` object that does not fill the opening (a chimney passing through) voids the roof and is related by `IfcRelFillsElement` if it fills it, else only the opening is written.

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

`conformance/hosted/roof-voids.json` with a fixture roof and window: (1) a window 1.80 m up and 2.40 m along on a 30° gable: tilt 30°, origin on the top surface, hole square to the slope, volumes of each layer (hand-calculated); (2) the same at 45°: the object follows; (3) a chimney straight down through the ridge: the hole crosses both slopes, areas counted slope by slope; (4) a window crossing the ridge: refused with the warning, roof unchanged; (5) a window in a cone face: refused; (6) a roof with a hand-drawn hole and a hosted window: both cut; (7) an object not named as hosted: uncut, as before; (8) IFC: opening and filling relations; (9) a window in a valley face of an L roof (the piece rule).

## Open questions

1. Reference point: the middle of the opening, or the lower edge of the frame (architects often dimension the sill)? Proposed: the object chooses; `window-roof` uses the middle of the lower frame edge, to be confirmed.
2. Should the roof offer `along` from either end of the eaves edge (negative = from the end)? Proposed: yes, a negative `along` counts from the end of the edge.
3. A roof window row (several windows in one face) is several objects; a pattern object is left out.
4. Flashing and the upstand round a chimney are the object's parts, not the roof's.
