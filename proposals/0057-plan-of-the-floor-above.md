---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: ""
spec_version: "0.2"
---

# 0057. The plan of the floor a stair arrives at

**Decided by the coordinator under the maintainer's standing delegation on 2026-12-22** (Lourenço, 11:14 UTC: "your decision count as mine the owner"), not by the maintainer himself.

## Summary

An object may have a second plan, `plan_above`, drawn on the floor it arrives at (the stair seen from the floor above, going down). A stair draws its whole flight, its railings and a reversed arrow. The slab of that floor draws the edge of its own opening. The drawing of a whole floor puts them together: steps seen through the opening are solid, steps under the slab are dashed.

## Motivation

How it works today: an object has one plan (`plan.low`, `plan.medium`, `plan.high`), drawn as seen from its own floor. A stair shows the flight solid up to a break line, the steps above dashed, and an arrow labelled UP (a text parameter, `arrow_label`). The plan of a whole floor (`opo scene`) draws walls and hosted objects only: it draws no slab and no stair.

The problem: an architect draws a stair on both floors. On the floor above, the flight goes down: a DN arrow, the edge of the opening in the slab, and the part under the slab hidden or dashed. OPO has no way to give that drawing, and the stair does not know where the slab's opening is, so it must not guess.

What would change: three small things, each in its own place: a context for the second plan, a drawing of a slab's opening edge, and the floor drawing that combines them. Why it is needed: every project with a stair needs both floors drawn, and applications (Curva) should not have to invent the second one.

## Design

1. **Context.** A representation may have the context `plan_above` and the ids `plan_above.low`, `plan_above.medium`, `plan_above.high` (§4.6). It is a plan for the level-of-detail table (decision 0027). It is the object seen from above, from the floor its top arrives at, at the object's own placement.
2. **Not asked, nothing changes.** An application that draws only `plan` gets exactly today's drawing. Asking for `plan_above` of an object that has none is an error that names the object and the representation (`Evaluated::plan_above(lod)` returns it), not an empty drawing.
3. **The stair** (library): `plan_above` is the whole flight as seen from above: every step drawn solid (the step lines the plan draws today, without the break line or the dashed steps), the railings, and the walking-line arrow reversed, starting at the top step and labelled by a new text parameter `arrow_label_down` (default "DN"). It is a text parameter like `arrow_label`, so it is translated the same way. The step numbers count down from the top.
4. **The slab** (archetype `area`): its plan already draws the boundary and the outlines of its holes. A hole's outline is the opening's edge. The edge is drawn in the line class `cut` where the slab is cut by the plan's cut height, and `projected` otherwise. A slab needs no new setting.
5. **The floor drawing** (`opo scene`, and the engine call an application uses): given the slabs of the floor and the objects that arrive at it, lines of an object's `plan_above` that lie under a slab (inside its footprint, outside its holes) are drawn in the line class `hidden` (dashed); lines that lie inside a hole, or outside every slab, stay solid. An application that draws a stair without a slab gets the whole flight solid. How "under" is decided is one rule, shared with the hidden lines of other drawings (see below).
6. **Hidden lines.** There is one way to hide what lies under a slab in a plan: the engine's hidden-line function, called with the slab as the thing in front. This proposal adds no second one; its exact name is given by the proposal that adds it.

Schema: `plan_above` is added to the representation `context` list and to the `id` pattern in `representations.json`.

Spec: §4.6 names the context; the floor drawing is described in the chapter on scenes.

## Drawbacks

An object gets a second plan to maintain (the stairs and ramps do; other objects need none). A floor drawing now needs the slabs, which a plan of walls alone did not.

## Alternatives considered

- A flag on `plan` ("seen from above"): one drawing cannot be both the stair going up and going down, and the two differ in lines, arrow and numbers.
- The stair draws the opening edge and the dashes itself: it would have to know the slab's outline. It would be wrong whenever the slab is edited.
- No new context, a name convention for ids (`plan.up`): the context list is the place the format already names views, and the id pattern is checked by the schema.

## Existing files

None change. An object with no `plan_above` is drawn as today; today's `plan` is not touched; library objects keep their `plan` representations. Stairs gain a parameter `arrow_label_down` with a default, so no existing file needs it.

## Conformance tests

- An object with no `plan_above` returns the clear error; one with it returns its drawing.
- A stair under a slab with a hole: lines inside the hole are solid, lines under the slab are `hidden`, lines outside every slab are solid.
- A scene without a slab draws the whole flight solid.

## Open questions

- Ramps and escalators: the same drawing; done after the stairs.
- Whether the slab's own `plan` should also draw the hidden part of the stair under it: not in this proposal.
