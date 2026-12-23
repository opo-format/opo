---
stage: replaced   # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "library#632"
spec_version: "0.2"
---

# 0055. Items of a derived plan that are drawn from above and not cut

**Replaced by [0056](0056-cut-height-of-a-derived-plan.md) before any release. `derive.overhead_items` was removed from the schema, the spec and the engine; nothing in the library used it.**

**Decided by the coordinator under the maintainer's standing delegation on 2026-12-22** ("your decisions count as mine", 11:14 UTC), not by the maintainer himself.

## Summary

A representation derived from the 3D by `project` or `cut_or_project` may name items of its source that are drawn whole, as seen from above, in the overhead class, and are neither cut nor clipped at the cut height. Without the setting every plan is drawn exactly as before.

## Motivation

How it works today: a derived plan draws the edges of the 3D that lie below the cut height as projected lines, and the section of the 3D at the cut height as cut. An object can add overlay items, such as a break line and dashed outlines of the steps above the cut.

The problem: where the object's own drawing replaces the real cut, the real one still shows. In the library's `stair-walkline` with winders, the break line is drawn across the last straight step and every step above it is dashed. The winder steps rise through the cut plane, so the engine still draws the part of their edges below 1.2 m as solid lines: a short solid mark at the corner of winder 7 that contradicts the dashes around it (library#632). An object cannot remove it, because the plan is derived and the cut is the engine's.

What would change: the object names the items that its plan shows as seen from above (here the winder steps, their tips and the soffits under them). Why it is needed: the drawing of a stair then reads as one drawing, and an application (Curva) that draws OPO's plan itself can match it.

## Design

`derive` of a representation gets an optional list `overhead_items` of `geometry` ids of items of the representation it is derived from (`derive.from`). For each item in the list:

1. The item is not cut and its edges are not clipped at the cut height. It does not take part in the cut regions or in the projected lines of the plan.
2. Every edge of its solids that is seen from above (not hidden by another solid of the listed items) is drawn, whole, in the line class `overhead`.
3. The level-of-detail table still applies: an item whose category the table hides or draws as a symbol is not drawn, listed or not.
4. The 3D, the volumes, the quantities, the IFC body, and what the object cuts out of its host are not changed. Only the derived plan is.

Rules for the list:

- A name that is no item of `derive.from` is an error reported by validation and `opo check` (`overhead_items names 'x', which is no item of 'model.high'`).
- An empty or missing list leaves the plan as it was: no object changes unless it sets the list.
- The setting is for plans (`derive` of a plan representation). It has no effect in other contexts.
- Applications draw the same: the engine gives the listed items as `Evaluated::plan_overhead(lod)` (exact parts, like `plan_cut`), and `plan_cut` leaves them out.

Schema: `derive.overhead_items`, an array of strings (`schema/0.1/representations.json`).

Example (library `stair-walkline`):

```yaml
plan.high:
  source: derived
  derive:
    from: model.high
    method: project
    overhead_items: [winder_steps, winder_step_tips, winder_soffits]
```

## Drawbacks

One more setting on `derive`. An object that lists an item gives up the real cut of it; it must draw what it wants shown (as the stair does).

## Alternatives considered

- Naming parts instead of items: the stair's winder items share the part `Corner steps` with its landing blocks, which must stay cut, and renaming a part changes IFC. Items are the unit the stair can already name.
- Authoring the plan by hand instead of deriving it: loses the projected lines of posts and rails, and works for one object only.
- A cut-height offset per item: the mark comes from the edges crossing the cut, so a different height only moves it.

## Conformance tests

- A derived plan with `overhead_items` draws the named item's edges as overhead lines and no cut region for it (`opo-render`, `overhead_items_are_drawn_whole_from_above_and_not_cut`).
- A name that matches no item is reported.
- A plan without the setting is drawn as before (the existing derived-plan tests).

## Open questions

None for the first version. A later proposal could list parts or categories as well.
