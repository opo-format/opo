---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: ""
spec_version: "0.2"
---

# 0048. Ceiling-hosted objects cut a hole in their ceiling

**Decided by the coordinator under the maintainer's standing delegation on 2026-12-22.** The five questions of the draft were settled in the coordinator session while the maintainer is away: hosting is explicit (§1), the void goes only as deep as the object declares (§3), lights are `IfcLightFixture` (§2), suspended grids cut the tiles for now (§5), and floor registers are out of this proposal. This is not the maintainer's own approval of the proposal; the stage is 2 (candidate) because the spec text and the conformance cases are merged here and the engine is implemented in opo-rs; the maintainer reviews it, and may change it, when back.

## Summary

Air terminals (diffuser, linear slot), downlights and other ceiling-mounted objects get the same host mechanism as doors, windows and wall fixtures: they name the hosts they sit in (ceiling covering, slab), read the underside of the host from it, and declare the void they cut. The host applies the void to its own solid, as far as the void goes. An object that is not placed in a ceiling behaves exactly as today.

## Motivation

How it works today, in two parts.

*Wall-hosted objects* (door, window, fire-hose-reel, socket, sprinkler on a wall) have a `host:` section. It names the hosts (`hosts: [IfcWall]`), reads what the wall provides (`face_front`, `thickness`, `y_min`, `y_max`), and declares a `void` solid with a `role: void` item in the models. The engine cuts the wall by that solid (proposal 0004, decisions 0028 and 0030). The wall ends up with a hole exactly the size of the object's outline.

*Ceiling-mounted objects* (air-terminal kinds `diffuser`, `linear_slot`; light-fixture kind `downlight`; sprinkler `pendent`; `surface` light) declare `host: is_host: false` and place themselves from `level.height` (the storey height), not from a ceiling. They declare no void. Their mounting text says "the ceiling host cuts a hole of the neck/face outline" (air-terminal) and "hole of cut_out" (light-fixture downlight), but nothing does it. Result in a scene with a suspended ceiling or slab: the neck, plenum box and downlight housing stand inside solid ceiling material, so they overlap it (the audit shows it), and the ceiling has no hole in 3D, plan or quantities. If the ceiling is not at `level.height`, the object floats or is buried.

What would change: a ceiling-mounted object can be placed in a ceiling, takes the ceiling's underside as its datum, and cuts it. Why it is needed: an architect puts a diffuser or a downlight into a ceiling and expects the ceiling to open; today they have to draw an opening by hand and keep it in step.

## Design

**1. Hosting is explicit.** An object uses a ceiling only when the application places it in that ceiling, naming the element as its host. Being near, under or inside a ceiling never moves or cuts anything. An object that is not placed in a ceiling reads `underside` as `null`, which its formulas turn into the storey height (§2), and cuts nothing: its output is what it is today. So no existing file changes.

**2. What the object declares.** In `host:`

```yaml
host:
  is_host: false
  hosts: ["IfcCovering", "IfcSlab"]
  inputs:
    underside:
      type: "length"
      from: "bottom"        # the host's lower face
      default: null         # not placed in a ceiling
    host_thickness:
      type: "length"
      from: "thickness"
      default: 0.0
  void:
    geometry: "void"
    ifc: "this element (IfcRelVoidsElement to the host)"
```

`from` names the value the host provides; the object reads it under the name of the input (`host.underside` is the host's `bottom`). An input whose name is its `from`, as every wall-hosted object has, is read as before. In the recipe the object reads where it stands:

```yaml
rules:
  derived:
    underside: "if host.underside = null then level.height else host.underside"
```

and `void` is the solid the object declares, in its own coordinates, with a `role: void` item in the model representations of the kinds that recess (diffuser, linear slot, downlight), not in surface, pendant or track kinds. A vertical prism or cylinder of the neck or cut-out outline, from a little below `underside` up as far as it must go: a housing of 0.1 m, `underside + 0.1`; a neck that passes through the host, `underside + host_thickness` and a little beyond, so that it shares no face with the host.

The IFC classes: `IfcSlab` and `IfcCovering` (ceiling predefined type) add `IfcAirTerminal`, `IfcLightFixture`, `IfcFireSuppressionTerminal`, `IfcSensor` and `IfcAlarm` to their `accepts`. In the IFC version of `ifc-version`, `IfcLightFixture` is the luminaire and `IfcLamp` is the light source inside it (the bulb), so lights use `IfcLightFixture`; the other four classes exist there under those names.

**3. The hole goes only as deep as the void.** The void solid is what the object declares, and its z extent decides what is cut. A downlight in a thick slab makes a pocket: its void ends inside the host, the material above is whole. A duct neck that passes through makes a hole through the full thickness. Where a void crosses several layers of the host, each loses what it shares with the void; a layer the void goes right through loses the area of the hole in its plan area, a layer the void stops in keeps its plan area. The host is one solid with hatched layers (decisions 0028 and 0031); nothing about that changes.

**4. Cutting.** The engine cuts an area host by each void solid's own shape (as for walls since opo-rs #239), which gives a hole or a pocket in 3D, in the drawn plan (reflected ceiling plan) and in the host's area and volume (the void is subtracted from the solid, so the net volume is exact). The void is taken as it is: a void that lies partly outside the host cuts the part inside; one wholly outside cuts nothing.

**5. Suspended-ceiling grids.** `covering-suspended-ceiling` is a grid of tiles. The void cuts the tile it falls in; a hole larger than one tile cuts several. Replacing a whole tile with the terminal (the usual practice for a 600 × 600 diffuser) is left to a later proposal (open question 1).

**6. Rules.** A check warns when the object's void reaches beyond the host (the outline is not inside the ceiling's boundary) and when the object's `underside` differs from the host's `bottom` by more than 1 mm. (Application checks; the engine of this proposal does not enforce them.)

**7. Out of this proposal.** Floor registers (`in_face` on the finished floor) are not covered: the host of a floor is read from its top, and the mechanism is the same; a later proposal adds it (open question 2).

## Drawbacks

- Another host kind to implement and test in the engine (area hosts, not only walls), with the reflected-ceiling-plan drawing.
- An application must say which ceiling an object is in. That is the point (§1), and it is one more thing for an application to record.
- A void that stops inside a thick slab leaves the object's own geometry above the cut to be drawn by the object; the host does not know the object's body, only its void.

## Alternatives considered

- **Leave voids to the application** (the application draws an `IfcOpeningElement` in the slab). Works, but the object and the hole drift apart, and the library objects keep describing a cut they do not make.
- **A hole in the ceiling's own `holes` slot**, written by the application per terminal. Same drift; also only for slabs, not coverings.
- **Void as a bounding box** (the first engine behaviour for walls). Rejected: the box leaves gaps for round downlights; the true shape is already what walls use since #239.
- **Find the ceiling by position** (an object under or in a ceiling is hosted by it). Rejected (decision of 2026-12-22): it would move existing objects when a ceiling is drawn, and two ceilings near each other would be ambiguous. The object's file names its host.
- **Always cut the full thickness.** Rejected: a downlight in a thick slab is a pocket; a through hole would be wrong in 3D, in quantities and in the structure.

## Conformance tests

`conformance/hosted/area-voids.json` with the fixture `conformance/fixtures/examples/hosted/ceiling-terminal`: a ceiling slab with a square and a round terminal. The cases: the slab alone; a neck through the whole thickness (volume, each layer's volume and plan area); a housing that stops inside (a pocket: the plan areas are whole); a void that goes through the core and into the finish; a round neck (the true circle, not its box); a void half off the slab; a void wholly off it; an object that is not named as the host (cuts nothing, sits at the storey height); the plate on the underside when named; two objects and a turn.

## Open questions

1. Should a hole of a whole-tile terminal remove the tile instead of cutting it (suspended ceilings)? A later proposal.
2. Should the host also provide a ceiling `exterior`/`face` side (up/down) so a floor register (`in_face: face on the finished floor`) uses the same mechanism? A later proposal.
