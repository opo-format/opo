---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/library#302"
spec_version: "0.2"
---

# 0050. Holes in a drawn area may touch each other

## Summary

Two holes of a slab (or any area with `holes`) may touch, in one point or along an edge. Proposal 0012 refused any two holes closer than 1 mm, which also refused holes that meet exactly. The rule becomes: holes may touch, must not overlap, and must not lie closer than 1 mm without touching. A hole still must not touch the boundary.

## Motivation

How it works today: a slab with the holes `[1,1]–[2,2]` and `[2,2]–[3,3]` is refused with "holes 1 and 2 touch or are within 1 mm of each other". Before proposal 0012 the `polygon_list` slot had no such check and the slab built.

What would change: Curva Lite files hold slabs with holes that meet, for example two stair or shaft holes at a corner. With the 1 mm rule those slabs can no longer be rebuilt, so Curva Lite stays on an older template (library#302). Holes that meet exactly are a normal drawing: the material between them is simply zero wide.

Existing files are not affected: every value accepted before is still accepted and builds the same. Only values that were refused (holes that touch) now build.

## Design

Change the third rule of the validity of curves (`spec/04-anatomy.md`, "Validity of curves") from "at least 1 mm from the boundary and from every other hole" to:

- a hole lies inside the boundary named by the slot's `inside` rule and at least 1 mm from it;
- two holes may **touch**: they meet in a point or along part of an edge, and curves closer than 4e-5 m count as touching (as for all curves);
- two holes must not **overlap**: their insides must not share area, and one must not lie inside another;
- two holes that do not touch and are closer than 1 mm are refused (a sliver of material a millimetre thick is almost certainly a drawing mistake).

An application that refuses a value names the slot and the holes.

Area and volume: because holes that touch share no area, `holes_area` (the sum of the areas of the holes) and the net area and volume stay exact. A slab of 6 × 4 m with holes `[1,1]–[2,2]` and `[2,2]–[3,3]` has 22 m² of slab; with layers of 0.29 m together, 6.38 m³.

The shape of the solid: where the holes share an edge they form one opening, and the solid is an ordinary solid. Where they meet in one point only, the material on either side of the point meets along a vertical line, one line of zero width: the solid is valid and has the exact volume, but that one edge is shared by four faces. In IFC the profile is an `IfcArbitraryProfileDefWithVoids` with two inner curves that touch in a point.

## Drawbacks

- A corner touch leaves one edge shared by four faces: a zero-width edge that strict geometry kernels may flag. A program that insists on a manifold solid may refuse the solid, or repair it; checked with IfcOpenShell (express rules, shape and volume), which builds it. Applications are told so in `docs/applications/slabs-and-holes.md`, and Curva Lite is asked to confirm that Rhino accepts the result (library#302).
- A hole that overlaps another stays refused; applications that want overlapping openings must unite them first.

## Alternatives considered

- **Keep refusing.** Curva Lite and others stay on the old template.
- **Unite holes that touch or overlap into one opening**, as proposal 0029 does for the holes of a grid. For overlap the area of the holes is no longer the sum of their areas, so `holes_area` and the net area in every area template would have to change (existing files change). Left for a later proposal; touching alone does not need it.
- **Accept only touching in a point, or only along an edge.** No reason to treat them differently in the check.

## Conformance tests

`conformance/objects/template-IfcSlab.json`: `curve-holes-touch-in-a-corner` (holes `[1,1]–[2,2]` and `[2,2]–[3,3]` in the default slab: 22 m², 6.38 m³), `curve-holes-touch-along-an-edge` (the same along the edge `x = 2`), `curve-refused-holes-overlap` (overlap of 0.01 m) and `curve-refused-holes-nearly-touch` (a gap of 0.5 mm). The existing `curve-refused-hole-touches-the-boundary` still holds.

## Open questions

- Should overlapping holes be united (see alternatives)? Needs a change of `holes_area` in the area templates.
