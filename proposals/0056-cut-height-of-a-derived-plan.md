---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "library#632"
spec_version: "0.2"
---

# 0056. A derived plan may set its own cut height

**Decided by the coordinator under the maintainer's standing delegation on 2026-12-22** ("your decisions count as mine", 11:14 UTC), not by the maintainer himself.

## Summary

A representation derived from the 3D may give `derive.cut_height`, a FEEL expression for the height in metres at which that plan is cut and projected, instead of the view's `view.cut_height`. Without it every plan is cut at the view's height as before.

## Motivation

How it works today: every plan is cut at the view's `cut_height` (1.2 m by default), set by the application for the whole drawing. An object can add overlay items, such as a break line and dashed outlines of the steps above the cut.

The problem: a stair draws its own break line across the last straight step and shows the steps above it dashed. The real cut at 1.2 m can fall elsewhere, in the winder steps, where it leaves a short solid mark beside the dashed corner, and posts and balusters between the break line and the real cut stay solid black past it (library#632, and the review of the first fix, proposal 0055). The object cannot make its drawing and the engine's cut agree.

What would change: the stair says where its plan is cut (the top of the step its break line crosses), so the real cut and the break line are the same place. Why it is needed: the plan reads as one drawing, and an application (Curva) that draws OPO's plan itself can match it.

## Design

`derive.cut_height` is an optional FEEL string evaluated like a derived value of the object (parameters, derived values and `view.cut_height` are in scope). It must give a number, in metres, of zero or more.

1. A plan with the setting is cut and projected at that height: the section at it (method `cut`) and the edges below it as projected lines (method `project`), exactly as at the view's height.
2. An expression that gives no number (or a negative number) is ignored and the view's height is used.
3. Only the derived plan it is set on is affected. The 3D, volumes, quantities, IFC and what the object cuts out of its host never change. Other plans of the object and other objects are not affected.
4. If an application draws its plan at another height (its own `view.cut_height`), the plan's `derive.cut_height` wins for this object: the object is cut at its own height. Other objects in the same drawing, such as a wall beside the stair, keep using the application's height. The setting never changes a neighbour.
5. Applications get the height from the engine: `Evaluated::plan_cut_height(lod)` is the number where the plan sets it (and `None` where it does not, so the application uses its own view height); the parts from `Evaluated::plan_cut` are cut at it.

Schema: `derive.cut_height`, a string (`schema/0.1/representations.json`).

Example (library `stair-walkline`):

```yaml
plan.high:
  source: derived
  derive:
    from: model.high
    method: project
    cut_height: "cut_n * riser + 0.005"
```

Related, in the engine only: unhatched regions of one dashed overlay item are drawn by their outlines with each shared edge once, so two dashed outlines do not fill each other's gaps. A drawing detail, not part of the format.

## Drawbacks

An object that sets the height gives up the application's choice of cut height for that plan. A plan cut lower than the view's height shows less of the object above its break line, which is the point for a stair.

## Alternatives considered

- Proposal 0055 (`overhead_items`): draws named items whole from above. It leaves posts and seams between pieces to be handled separately, and keeps the real cut where it is. It is replaced by this proposal and removed (it was never released).
- A cut-height offset per item: more settings for the same effect.
- Changing the view's height per object in the application: the application cannot know where a stair breaks.

## Conformance tests

- A derived plan whose `cut_height` equals `view.cut_height` is drawn as without it (`opo-render`, `a_derived_plan_may_set_its_own_cut_height`).
- A lower `cut_height` draws a different plan; an expression that gives no number falls back to the view's height.

## Open questions

None for the first version.
