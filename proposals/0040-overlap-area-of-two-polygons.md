---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/library#136"
spec_version: "0.2"
---

# 0040. The area two polygons have in common

## Summary

Adds one formula function, `overlap_area(a, b)`, and with a third or more arguments `overlap_area(a, b, c, …)`: the area that two or more simple polygons share, as a number. Nothing existing changes. `roof-pitched` uses it to take a hole out of each slope of a roof whose slopes differ.

## Motivation

How it works today: `roof-pitched` cuts a hole straight down through every slope in 3D, but it only knows how much area and volume the hole takes out when all slopes are alike (the area is the hole's plan area over the cosine of one angle). With a slope for each edge, or a flat top, a hole may lie over one slope, across a ridge, or across several, and each slope has its own angle. The object refuses holes there (a check says so), because it cannot tell how much of the hole lies over each slope.

What would change: a formula can ask how much of a hole (in plan) lies inside one slope's plan outline, so the area on the slope, the net area and the volume are right for any hole. Why it is needed: Curva Lite and Curva ask for roofs with holes (chimneys, roof lights) on roofs with different slopes (library#136).

Existing files are not affected: the function is new, and no existing formula uses its name.

## Design

`overlap_area(a, b[, c, …])`: `a`, `b` and any more are closed polygons given as lists of at least three `[x, y]` points (counter-clockwise or clockwise; the closing point is not repeated), simple (not crossing themselves), in the same plane. The result is the area of the part that lies inside all of them, in the unit of the points squared (m²), always 0 or more. It is 0 when they only touch or do not meet. It is `null` when an argument is not such a list. Either polygon may be concave. The result is computed by exact polygon clipping and is within 1e-9 m² of the true area for coordinates of a few hundred metres.

With three polygons, a roof that is cut by another counts the part of a slope that lies under the other roof: the slope, the other slope and the half-plane where one is higher than the other (library#136).

Use in `roof-pitched`: for every slope with plan outline *P* and every hole *H*, the part of the hole over the slope is `overlap_area(P, H)`; the net area of the slope is its plan area minus that, over the cosine of the slope; the volume takes out the same area times the thickness over the cosine.

## Drawbacks

- One more function for every implementation. Polygon clipping is common in geometry libraries, and the result is a single number, so differences between implementations can only show in rounding.

## Alternatives considered

- **Return the clipped polygons.** More general (an implementation could also draw them), but several parts, holes in the result and orientation rules make the contract much bigger. The area is what is needed now.
- **Do it in the object with convex clipping in formulas.** Slopes are not always convex, and a formula language without recursion cannot clip a polygon.
- **Leave holes refused on such roofs.** Curva Lite and Curva ask for them.

## Conformance tests

`conformance/feel/cases.json`, cases `overlap-area-*`: two squares that overlap by 1 m²; a square inside another; disjoint polygons (0); polygons that share only an edge (0); a square across the inner corner of an L (3 m², in both orders); three polygons (the part common to all); arguments that are not polygons (`null`).

## Open questions

None.
