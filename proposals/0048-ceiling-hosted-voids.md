---
stage: 1          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: ""
spec_version: "0.2"
---

# 0048. Ceiling-hosted objects cut a hole in their ceiling

## Summary

Air terminals (diffuser, linear slot), downlights and other ceiling-mounted objects get the same host mechanism as doors, windows and wall fixtures: they name the hosts they sit in (ceiling covering, slab), read the underside of the host from it, and declare the void they cut. The host applies the void to its own solid. An object with no host in its scene behaves exactly as today.

## Motivation

How it works today, in two parts.

*Wall-hosted objects* (door, window, fire-hose-reel, socket, sprinkler on a wall) have a `host:` section. It names the hosts (`hosts: [IfcWall]`), reads what the wall provides (`face_front`, `thickness`, `y_min`, `y_max`), and declares a `void` solid with a `role: void` item in the models. The engine cuts the wall by that solid (proposal 0004, decisions 0028 and 0030). The wall ends up with a hole exactly the size of the object's outline.

*Ceiling-mounted objects* (air-terminal kinds `diffuser`, `linear_slot`; light-fixture kind `downlight`; sprinkler `pendent`; `surface` light) declare `host: is_host: false` and place themselves from `level.height` (the storey height), not from a ceiling. They declare no void. Their mounting text says "the ceiling host cuts a hole of the neck/face outline" (air-terminal) and "hole of cut_out" (light-fixture downlight), but nothing does it. Result in a scene with a suspended ceiling or slab: the neck, plenum box and downlight housing stand inside solid ceiling material, so they overlap it (the audit shows it), and the ceiling has no hole in 3D, plan or quantities. If the ceiling is not at `level.height`, the object floats or is buried.

What would change: a ceiling-mounted object can be placed in a ceiling, takes the ceiling's underside as its datum, and cuts it. Why it is needed: an architect puts a diffuser or a downlight into a ceiling and expects the ceiling to open; today they have to draw an opening by hand and keep it in step.

Existing files do not change: the new section is optional and additive, and an object placed without a host is evaluated as before.

## Design

**1. What an area host provides.** The area archetype (slab, covering, roof) already provides `thickness`, `top` and `bottom`. This proposal names `bottom` as the underside datum for hosted objects and adds nothing to the provides list. (For a covering hung below a slab, `bottom` is the lower face of the covering.) `IfcSlab` and `IfcCovering` (ceiling predefined type) add `IfcAirTerminal`, `IfcLightFixture` (IfcLamp in IFC 4.3: to be checked against the IFC version in `ifc-version`), `IfcFireSuppressionTerminal`, `IfcSensor` and `IfcAlarm` to their `accepts`.

**2. What the object declares.** In `host:`

```yaml
host:
  hosts: ["IfcCovering", "IfcSlab"]
  inputs:
    underside:
      type: "length"
      from: "bottom"        # the host's lower face
      default: "level.height"
    host_thickness:
      type: "length"
      from: "thickness"
      default: 0.0
  void:
    geometry: "void"
    ifc: "this element (IfcRelVoidsElement to the host), recessed kinds only"
  mounting:
    diffuser: "in_face: face flush with `underside`; void is the neck outline through the host"
```

and in the recipe `void` is a vertical prism: the neck or cut-out outline, from `underside - epsilon` up through `underside + host_thickness`. The `role: void` item is added to the model representations of the kinds that recess (diffuser, linear slot, downlight), not to surface, pendant or track kinds.

**3. Cutting.** The engine cuts an area host by each void solid's own shape (slices through the host's thickness, as for walls since opo-rs #239), which gives a hole in 3D, in the drawn plan (reflected ceiling plan) and in the host's area and volume (`holes_area`-style reductions are not needed: the void is subtracted from the solid, so the net volume is exact).

**4. Without a host.** An object with no ceiling host reads `underside` from its default `level.height` and cuts nothing. Output is identical to today.

**5. Suspended-ceiling grids.** `covering-suspended-ceiling` is a grid of tiles. The void cuts the tile it falls in; a hole larger than one tile cuts several. Replacing a whole tile with the terminal (the usual practice for a 600 × 600 diffuser) is a refinement left open below.

**6. Rules.** A check warns when the object's void reaches beyond the host (the outline is not inside the ceiling's boundary) and when the object's `underside` differs from the host's `bottom` by more than 1 mm.

## Drawbacks

- Another host kind to implement and test in the engine (area hosts, not only walls), with the reflected-ceiling-plan drawing.
- Objects that today sit at `level.height` change nothing, but an object placed in a ceiling now moves to the ceiling's underside: correct, but visible in existing drawings that mixed the two.

## Alternatives considered

- **Leave voids to the application** (the application draws an `IfcOpeningElement` in the slab). Works, but the object and the hole drift apart, and the library objects keep describing a cut they do not make.
- **A hole in the ceiling's own `holes` slot**, written by the application per terminal. Same drift; also only for slabs, not coverings.
- **Void as a bounding box** (the first engine behaviour for walls). Rejected: the box leaves gaps for round downlights; the true shape is already what walls use since #239.

## Conformance tests

`conformance/objects/`: a ceiling slab with a diffuser and a round downlight: hole areas equal the outlines, volume exact, `underside` read from the host; the same objects with no host: output unchanged; a hole beyond the boundary refused with a warning.

## Open questions

- Which IFC class names to put in `accepts` (`IfcLightFixture`, `IfcLamp`, `IfcAirTerminal`) for the pinned IFC version.
- Should a hole of a whole-tile terminal remove the tile instead of cutting it (suspended ceilings)?
- Should the host also provide a ceiling `exterior`/`face` side (up/down) so a floor register (`in_face: face on the finished floor`) uses the same mechanism?
