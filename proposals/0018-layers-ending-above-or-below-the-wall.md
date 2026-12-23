---
stage: rejected   # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/library#154"
spec_version: "0.2"
---

# 0018. Wall layers that end lower or higher than the wall

> **Rejected (2026-12-22).** The maintainer did not approve it. Wall layers stay drawn, not modelled (decision 0028): a wall is one solid, and its layers are a hatch that follows the wall's layer set-up. A layer that ends higher or lower than the wall would turn the wall into a union of layer bodies. The text below is kept for the record. Library issue #154 is answered with this.

## Summary

Each entry of a wall's `layers` gets two optional lengths, `bottom_offset` and `top_offset` (metres, default 0). A positive value makes the layer longer at that end, a negative value shorter. The wall stays one solid (decision 0028), but that solid is now the union of the layers, so its face has a step where a layer ends. Plans and sections cut where a layer is absent do not show it. Quantities come from the true shape, and the height of the wall stays its own height.

## Motivation

A plaster stops above the floor build-up. Insulation runs down past the slab edge. Today every layer is as high as the wall, because a layer has only `material`, `thickness`, `function` and `core` (schema `parameters.json`, `additionalProperties: false`). No other parameter type holds one value per layer, so a library object cannot add this without a hack. The issue is `library#154`, found while building Curva Lite.

Test case from the issue: a straight wall, 5 m long and 3 m high, with layers of 0.015, 0.2 and 0.015 m. The front finish has `bottom_offset: -0.1`, the back finish has `top_offset: 0.2`.

| | Volume |
|---|---|
| Front finish | 5 × 0.015 × (3 − 0.1) = 0.2175 m³ |
| Core | 5 × 0.2 × 3 = 3 m³ |
| Back finish | 5 × 0.015 × (3 + 0.2) = 0.24 m³ |
| Wall | 3.4575 m³, height 3 m |

## Design

All lengths are metres (decision 0005).

### 1. Two new values on a layer

The entry in `opo::parameters` (type `layers`) gains:

- `bottom_offset`: number, default 0. The layer starts this far *below* the bottom of the wall when positive, *above* it when negative.
- `top_offset`: number, default 0. The layer ends this far *above* the top of the wall when positive, *below* it when negative.

A wall without them behaves exactly as today. A layer must keep a positive height: `top − bottom + top_offset + bottom_offset > 0`, else a check fails and the layer is dropped from the shape.

If the wall has a top line (`library#152`, see proposal 0019), the offsets count from that line, at every point along the wall. If it has a bottom line, from that line.

### 2. The solid

The layer solid of layer *i* is the band of the layer, extruded from `bottom − bottom_offset_i` to `top + top_offset_i`. The wall's body is the union of its layer solids, minus the openings. Where a layer is higher or lower than its neighbours, the face has a step. The shape stays one solid in 3D at every level of detail (decision 0028): layers are still not modelled one by one, only the outline of the union changes.

### 3. Plans and sections

A plan cut at height *z* shows the layers whose range contains *z*, each in its own band, and nothing in the band of the others. A section shows each layer's band with its own height. The wall's shape in the plan at *z* is the union of the bands present.

### 4. Quantities

Volume and area of a layer, and of the wall, are those of the true shape. `Height` of the wall stays its own height (the wall's `height`, or the highest point of its top line), not the height of the highest layer.

### 5. Joins and openings

Joins between walls (proposals 0006, 0007, 0009) work layer by layer on the layer solids as before. Openings cut every layer solid. A layer that ends above the top of an opening is cut as any layer; a layer that ends inside an opening's range is cut short there.

## Drawbacks

- The wall's side face is no longer flat when offsets are used. Renderings that assume "wall height = layer height" must read the engine's shape.
- A joined corner whose two walls have different offsets has steps that do not match; the join works layer by layer, so they stay as they are.

## Alternatives considered

- **A separate list of "layer heights" in the wall.** Two lists to keep in step. Rejected: one entry per layer is simpler.
- **Absolute levels per layer.** Breaks when the wall height changes. Offsets keep working.
- **Model it with a second wall.** Duplicates the object and its quantities, and the two joins disagree.

## Conformance tests

Fixture family `wall-layer-offsets`, each value checked to 1e-9:

1. Straight wall 5 m, 3 m high, layers 0.015, 0.2, 0.015; front `bottom_offset: -0.1`, back `top_offset: 0.2`. Volumes 0.2175, 3 and 0.24 m³; wall 3.4575 m³; `Height` 3 m.
2. The same wall cut in plan at 0.05 m: core and back finish only (front finish starts at 0.1 m). Area of the cut: 5 × 0.215 = 1.075 m².
3. The same cut at 0.15 m: all three layers, 5 × 0.23 = 1.15 m².
4. The same cut at 3.1 m: back finish only, 5 × 0.015 = 0.075 m².
5. No offsets: identical to the wall today (every existing fixture passes).
6. A layer whose range is empty: a check says so and the layer is not in the shape.
7. The wall of test 1 with an empty opening of 1 m wide and 2.1 m high from the base: the front finish loses 1 × 0.015 × 2.0 = 0.03 m³ (the opening starts at 0, the layer at 0.1, so only 2.0 m of its height lies in the opening).

## Open questions

1. **Offsets on the top line.** Recommendation: count from the top line at every point, as written in section 1. A layer that ends at a fixed level (not following the wall top) is not covered here.
2. **Wall height in the quantities when only a layer is higher.** Recommendation: `Height` stays the wall's own height, as the issue asks.
3. **Layers outside the wall's own range at a joint.** Recommendation: not special; the joined shape is the union of the joined layers.
