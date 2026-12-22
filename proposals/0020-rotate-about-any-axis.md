---
stage: 1          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/opo#52"
spec_version: "0.2"
---

# 0020. Rotate about any axis: windows that open on a level hinge

## Summary

The recipe operation `rotate` gets an optional fourth argument, `axis`: a 3D direction, default `[0, 0, 1]`. Without it nothing changes: 3D geometry turns about the vertical line through `center`, as today. With it, 3D geometry turns about the line through `center` in that direction, by `angle` degrees, right-handed. This lets an object open a bottom-hung, top-hung or tilting sash, a roof window on a pivot, a louvre blade or a garage door, which today it cannot do with an exact solid.

## Motivation

Issue #52 asked for a window object. The library now has one, `objects/window-casement` (draft), with a frame, sashes, glass, sills and handles as separate parts, fixed, side-hung, tilt-turn, bottom-hung, top-hung and sliding panels, and the opening it cuts in its host. What #52 still lacks is "how far it is open, shown in 3D". For side-hung sashes the window does this already: its `sash_angle` turns each sash about its hinge with `rotate`, as the door does with `leaf_angle`. For the other sashes it cannot, and says so in its own parameter text: "Bottom-hung and top-hung sashes stay closed until the spec has a rotate about a horizontal axis."

The cause is in spec §4.5. `rotate` turns 3D geometry only "about the z axis through `center`". The hinge of a bottom-hung or top-hung sash, and the tilt of a tilt-turn sash, is level: it runs along the object's x axis. No other operation moves an existing solid about a level line. `revolve` sweeps a profile into a new solid; it does not turn one. An object could rebuild the open sash point by point with `loft`, but only for straight-edged parts, and the sash, its glass, its glazing bars and its handle would each need their own trigonometry.

Test case: a top-hung sash 1 m wide, 2 m high and 0.1 m deep, hinged along its top edge, opened 90° to the front.

| | Value |
|---|---|
| Sash closed | x 0 to 1, y 0 to 0.1, z 0 to 2; 0.2 m³ |
| Hinge line | through `[0, 0, 2]`, direction `[1, 0, 0]` |
| Sash opened +90° | x 0 to 1, y 0 to 2, z 2 to 2.1; still 0.2 m³ |
| Sash opened −90° | x 0 to 1, y −2 to 0, z 1.9 to 2; still 0.2 m³ |

## Design

All lengths are metres and angles degrees (decision 0005). Object axes as in §4.5: x along the host, y through the host (positive = front, the swing side), z up.

### 1. The argument

`rotate` takes `geometry`, `center`, `angle` and, new, `[axis]`:

| Operation | Arguments | Result |
|---|---|---|
| `rotate` | `geometry`, `center`, `angle`, [`axis`] | rotated copy about `center` (2D), or about the line through `center` in the direction `axis` (3D; default `[0, 0, 1]`), degrees |

- `axis` is a 3D direction `[x, y, z]`. Only its direction counts: `[0, 0, 5]` is the same as `[0, 0, 1]`.
- With `axis`, `center` must be a 3D point.
- The turn is right-handed: with the thumb along `axis`, a positive `angle` turns the way the fingers curl. Seen from the tip of `axis` looking back, a positive angle is counter-clockwise. For `axis` `[0, 0, 1]` this is exactly today's 3D rotate, seen from above.
- Called inline, the order is the table's: `rotate(sash, [0, 0, 2], 90, [1, 0, 0])`. Every existing call has three arguments and reads as before.

### 2. What is refused

The engine refuses the step, naming it, when:

- `axis` is shorter than 1e-9 m (no direction);
- `axis` is given and `center` is a 2D point;
- `axis` is given and `geometry` holds 2D items (regions, curves, text). A plan item turns in its plane; `axis` has no meaning there.

### 3. Exactness

A rotation moves a solid without changing its shape. An exact solid stays exact (decision 0029), with the same volume, and its arcs stay arcs. In IFC the turn is part of the solid's placement, so `IfcExtrudedAreaSolid`, `IfcRevolvedAreaSolid` and `IfcBooleanResult` keep their own form.

### 4. Plans, flips and voids

- A plan cut of the 3D shows the rotated parts where the cut meets them, as for any solid. A plan symbol the object draws itself (a swing arc, an opening triangle) is unchanged by this proposal.
- Flips (decision 0030) come after the object's own recipe. A sash opened by +θ about its hinge, mirrored by the engine for the other hand, is opened by −θ about the mirrored hinge. Objects do not change their angle for a flip.
- The void an object cuts in its host is its own recipe step. An object that opens a sash must not turn its void with it.

### 5. Schema

In `schema/0.1/recipe.json`, the `rotate` entry allows `axis` in its argument names; `geometry`, `center` and `angle` stay required.

## Drawbacks

- One more argument every implementation must support. The cost is small: a general rotation is a standard formula (Rodrigues), and opo-rs already uses it for `sweep` and `revolve` (`opo-recipe`, `curve_ops.rs`). I have not tested whether opo-rs's exact bodies turn correctly about a tilted line; that is stage-2 work.
- A 3D `center` that was given with two coordinates is still read as a 2D rotate, so an object that adds `axis` must also give `z` for the centre. Section 2 makes the mistake an error, not a silent wrong shape.
- Sign mistakes are easy with a level axis. The right-hand rule is the same as `revolve`'s, and the conformance tests pin it down.

## Alternatives considered

- **Named axes only (`"x"`, `"y"`, `"z"`).** Simpler to read, but a roof window sits in a sloping roof, and a louvre can run at any angle in plan. A direction covers all of them, and `revolve` already takes its `axis` this way.
- **Three angles (`rx`, `ry`, `rz`).** The result depends on the order of the turns, which must then be specified and is easy to get wrong. One axis and one angle has no order.
- **A transform matrix.** General, but it also allows scaling and shearing, which break exact solids and quantities. Hard to read in a recipe.
- **A new operation (`tilt`, `turn`).** Two operations that do nearly the same thing. Extending `rotate` keeps the vocabulary short, as §4.5 asks.
- **Rebuild the open part with `loft` and trigonometry.** Works for boxes only, repeats work in every object, and loses exact arcs.

## Conformance tests

Fixture family `rotate-axis` in `conformance/objects/rotate-axis.json`, with a fixture object `fixtures/examples/transforms/rotate-axis` whose parameters pick the case. Volumes to a relative 1e-6 (straight edges only); `exact: true` where noted.

1. **Default unchanged.** A box x 0–1, y 0–0.1, z 0–2 rotated 90° about `[0, 0, 0]` without `axis`, and with `axis` `[0, 0, 1]`: the difference of the two is empty (0 solids). Every existing fixture passes unchanged.
2. **Length of the axis does not count.** The same with `axis` `[0, 0, 5]`: empty difference with case 1.
3. **Top-hung sash, the right way.** The box of case 1 rotated +90° about `center` `[0, 0, 2]`, `axis` `[1, 0, 0]`: one solid of 0.2 m³ (`exact: true`). Cut away everything with y below 1 (difference with the box `[-1, -5, -5]` to `[2, 1, 5]`): 0.1 m³ left (x 0–1, y 1–2, z 2–2.1).
4. **The other way.** The same with −90°: the sash lies at y −2 to 0, so the same cut leaves nothing (0 solids).
5. **Opposite axis.** `axis` `[-1, 0, 0]` with +90° gives the shape of case 4: empty difference with it.
6. **An angle that is not a right angle.** A box x 0–1, y 0–0.1, z 0–1 (0.1 m³) rotated −45° about `[0, 0, 0]`, `axis` `[1, 0, 0]`. It keeps 0.1 m³. Its difference with the unrotated box is 0.095 m³: the two share a right-angled triangle of 0.005 m² in the yz plane, worked by hand (in the sash's own coordinates *s* across 0–0.1 and *t* along 0–1, the shared part is *t* ≥ *s* and *s* + *t* ≤ 0.1·√2, whose area is ∫₀^0.0707 (0.1414 − 2*s*) d*s* = 0.01 − 0.005 = 0.005), times 1 m.
7. **Two turns add up.** Case 6's box rotated −45° twice: empty difference with the box rotated −90° once.
8. **Refusals.** `axis` `[0, 0, 0]`; `axis` with a 2D `center` `[0, 0]`; `axis` on a 2D rectangle. Each is refused, naming the step.

## Open questions

1. **A direction, or named axes?** Recommendation: a direction, as written, because it matches `revolve` and covers roof windows and angled louvres. Named axes would be easier to read but need a second form later.
2. **Should the spec also name one "how far open" parameter that doors and windows share?** The door uses `leaf_angle` and the window `sash_angle` and `slide_distance`, so an application like Curva Lite cannot open any door or window with one control, and nothing says that an open state must leave the void, the quantities and the IFC data alone. Recommendation: not in this proposal (one concern each). Write a separate proposal once Curva Lite has used both objects open, so the convention comes from real use.
3. **2D geometry with an `axis` of `[0, 0, 1]`.** It means the same as no axis. Recommendation: refuse it anyway, as written, so the rule stays "axis is for 3D only". The other choice is to allow ±z for 2D, which is friendlier but adds a special case.
