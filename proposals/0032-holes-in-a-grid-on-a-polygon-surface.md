---
stage: 1          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/library#249"
spec_version: "0.2"
---

# 0032. Holes in a grid on a polygon surface

## Summary

Proposal 0029 gives a grid the input `holes`, but only on a `baseline` surface: on a surface that is a `face` (proposal 0014: a gable, a leaning front, a glass roof) every hole is returned in `unused_holes`. This note asks what the frame of a hole on a face is, and lets the grid cut a hole from the cells and the members of such a surface.

## BASELINE

**Today.** `holes` on a `{face}` surface: all holes go to `unused_holes`, nothing is cut (opo-rs, `read_hole`). On a `{baseline, base, top, [lean]}` surface they work (0029). 0029 §1 defines the hole frame as "u: distance along the developed baseline from its start, v: height above `base`" and says a hole must lie in one straight run of the baseline. A face has no baseline and no runs. 0014 §1 gives a face its own frame (u horizontal in the plane, v steepest up the plane, origin at the lower left of the bounding box) and cuts cells to the polygon (`outline` with 3 or more corners).

**Change.** Defines the hole frame on a face and what is cut: cells become pieces of the polygon-cut cell, segments get `runs` cut by holes, as in 0029 §2.

**Asked by.** Library: curtain walls in gables and under sloping roofs need a door or a vent in the glass (library#249, 0029 left this out; found when building the 0029 slice).

**Existing files.** `proposals/0029-…` (§1 frame, §2 pieces and runs), `proposals/0014-…` (§1 surface frame, cells cut to the polygon), `spec/04-anatomy.md` (grid chapter, holes paragraph), `conformance/objects/grid-holes.json` (baseline cases only), `conformance/objects/grid-face*.json` (face cases without holes).

**Choices.**

1. *Frame of a hole on a face.* (a) The frame of 0014 §1: u and v are in the plane of the face, origin at the lower left of its bounding box, so a hole in metres means the same as a pattern origin in `u` and `v`. (b) Heights as 0029 does for a baseline surface: v is the height above the lowest point, turned into slope distance on a leaning surface as `within` is in 0014. (c) 3D outlines on the plane of the face. **Recommendation: (a)**. One frame for the grid and for holes, nothing new to explain. On a leaning face a hole drawn from a plan or section needs the slope distance; say so in the text.
2. *A hole that crosses the edge of the polygon.* Cut it to the polygon, as 0029 cuts a hole to `base`, `top` and the ends. Keep "nothing left is invalid". **Recommendation: cut.**
3. *Non-convex faces.* 0014 slice 1 is convex only. A hole can split a convex cell into pieces already (0029 case 4), so convex is enough; wait for non-convex faces to arrive on their own.
4. *Members on the edge of the polygon.* The boundary members stay unless a hole starts outside the polygon (as case 2 of 0029 for `base`). **Recommendation: same rule as 0029.**
5. *Corner lines.* Not an issue: a face is one plane.

## Motivation

A glazed gable of 6 m with a 0.9 x 2.1 m door at 1.37 m from the left edge: on a baseline wall this works (0029 case 1); on the same wall given as a face it does nothing. A hand-made face is the only way to draw a non-rectangular curtain wall, so the user cannot have both.

## Design

On a `{face}` surface, `holes` is read in the frame of 0014 §1 (choice 1 (a)). The rules of 0029 §1 apply with these changes: the outline is cut to the polygon of the face instead of to `base`, `top` and the run; there is no "one straight run" rule. 0029 §2 and §4 are unchanged: `open_area`, `pieces` (the cell cut by the polygon, less the opening), `empty`, `runs`, `holes` and `unused_holes`. `panel_outline` and `insets` of a piece follow 0014 §3 on the edges of the polygon and 0029 on the edges of a hole.

## Drawbacks

- The engine cuts cells by the polygon and by the opening in two steps; a piece with a void next to a polygon edge needs care with tolerances.
- Holes in a face and in a baseline wall use frames with different origins (bounding box, start of the baseline). Both follow the grid they belong to.

## Alternatives considered

- Keep faces without holes and say so. The user has no way to put a door in a gable.
- Turn every wall into a face internally. Hole frames would then differ from 0029 for the same wall.

## Conformance tests

To write when the frame is chosen. Cases from the geometry of a 6 x 3.3 m rectangular face: the same results as 0029 cases 1, 3, 4 and 5 (a face of four corners must give the same grid as the baseline wall, 0014 §1); a gable face with a hole cut by the sloping edge; a hole outside the face (`unused_holes`).

## Open questions

1. Choice 1 above: frame (a), (b) or (c).
2. Should a hole on a leaning face be given in heights, as `within` is?
