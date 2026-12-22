---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: ""
spec_version: "0.2"
---

# 0049. Reflected ceiling plan

**Decided by the coordinator under the maintainer's standing delegation on 2026-12-22:** option B, built as A first, with the four points below. This is not the maintainer's own approval; he reviews it, and may change it, when back.

## Summary
Add a drawing for the ceiling as an architect draws it: a plan looking up at the ceiling, with lights, diffusers, sprinklers and the tile grid, and with left and right kept as on the floor plan. Today the format names this view ("reflected plan", spec §4.6) but no object has one and no renderer draws one.

## Motivation
How it works today. A representation can be tagged with the view context "reflected plan" (§4.6). No library object declares one, and `opo render --view plan` draws from above, so a downlight shows as the top of its body, seen through the ceiling. With proposal 0048 a ceiling opens where a diffuser or downlight sits, but no drawing shows that hole and its symbol the way a ceiling plan does. Architects issue this sheet for every storey, and it is where services are coordinated.

What would change: a scene can be drawn as a reflected ceiling plan, and an object can carry its own ceiling symbol.

## Design (options)
**A. Derive only (smallest).** The renderer cuts the scene just below the ceiling's underside and looks up at it. The sheet lies exactly over the floor plan: every object is at the same x and the same y as on the floor plan, and nothing is mirrored (the reader looks at the ceiling as if it were transparent from above). Every object is drawn from its own 3D, as today's plan is. No format change; one new view in `opo render` and in opo-render. Weakness: a light is drawn as a body outline, not as the usual symbol.

**B. Authored symbols (recommended, in two steps).** Step 1 is option A. Step 2 lets an object declare a `plan.reflected` representation, authored in 2D like the floor-plan symbols (a circle with a cross for a downlight, a square with diagonals for a diffuser, a circle with a dot for a sprinkler). When it is absent the renderer falls back to A. Uses the view context that §4.6 already defines, so the schema does not change; only the library gains representations.

**C. A separate "ceiling" sheet kind in the format.** A new kind of element holding the grid and all symbols. Biggest change and duplicates what the ceiling and its fixtures already say. Not recommended.

## Drawbacks
B needs a symbol per object kind, about 3 objects now (air terminal, light, sprinkler), more later; each new symbol is a new value to verify against drawing practice. Mirroring must be tested with hosted objects that are themselves flipped.

## Recommendation
B, built as A first. It follows the plan symbols already in the library, needs no new schema, and the fallback means nothing breaks while symbols are missing. Existing files do not change; the new view is only drawn when asked.

## Conformance tests
A fixture with a ceiling, one light, one diffuser and one sprinkler; the reflected plan has each symbol at the same x and the same y as on the floor plan, in a room that is not symmetrical, with a flipped object and a rotated one; and the ceiling hole is drawn where 0048 cuts it.

## Decided points
1. **Direction.** The ceiling plan lies exactly over the floor plan: same x, same y for every object. Tested with a flipped and a rotated object in an unsymmetrical room.
2. **Tiles.** Drawn as outlines from the grid's own lines, not as a hatch.
3. **What else shows.** Walls cut just below the ceiling with their normal layer hatches. Beams above the ceiling dashed, off by default. Door swings and furniture do not show. Door and window heads show as a line across the opening.
4. **Symbols.** They start as `to_verify` (no value is entered as verified until cited); an object without one falls back to its outline.

## Open questions
- Which symbols are standard in EN/ISO drawing practice? None are entered as verified until cited.
