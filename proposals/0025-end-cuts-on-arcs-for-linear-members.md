---
stage: 1          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/opo#55"
spec_version: "0.2"
---

# 0025. End cuts on arcs for linear members

## Summary

Proposal 0008 gives a linear member (beam, column, member, rail) a cut at each end: `square`, `vertical`, `horizontal` or `plane`. It leaves out members whose path is an arc or a curve (its open question). Proposal 0012 added curve paths and 0015 makes a `sweep` along lines and arcs exact. This proposal says what an end cut means when the end piece of the path is an arc, so a curved beam or rail can end on a wall, a floor or another beam. Splines stay out.

## Motivation

`opo#55` asked for end cuts and mitred bends. 0008 did it for straight segments. A curved beam, an arch rib or a curved handrail also ends on something: an arch on a level springing, a curved beam on a wall that is not square to it, two curved ribs that meet. Today `end_cut` on such a path is refused or ignored.

## Design

All lengths are metres, angles degrees (decision 0005). The values `start_cut`, `end_cut`, `start_cut_normal` and `end_cut_normal` are those of 0008.

### 1. The direction at an end

For an end piece that is an arc, the direction of the path at the end is the **tangent of the arc** there. The wording of 0008 then holds without change:

- `square`: the plane square to the tangent. For an arc this is the plane through the arc's axis (a radial plane), which is also the end of the revolved piece of 0015. No cut is needed.
- `vertical`: the plane that contains the up direction and the horizontal direction square to the tangent. If the tangent is vertical (a column that curves at its foot), `vertical` is refused.
- `horizontal`: the horizontal plane through the end point.
- `plane`: the plane with the given normal. The 80-degree limit of 0008 applies to the tangent.

The cut plane passes through the end of the path, after any extension (`start_extension` and `end_extension` continue along the arc, not along the tangent).

### 2. The solid

The member's solid is the revolution (or extrusion) of 0015, **continued along the arc** past the end as far as the plane needs, then cut by the plane. It keeps the points on the inner side. This is an exact solid difference of a revolution and a half-space (proposal 0017). The path, and so its length, does not change; only the solid and the quantities do.

When the end piece is a line, 0008 applies as written. A path may have a different cut at each end, and a bend between pieces is mitred as in 0012 §3 and 0015.

### 3. Volume

A plane that contains the radial line through the end point (the line from the arc's centre through the end) changes the volume of a profile that is symmetric about that line by **zero**: the part cut off at one side of the line is added at the other, as for a straight beam in 0008. Other planes change it by an amount that the engine gets from the exact solid; the cases below give two.

### 4. Limits

- The end piece must be an arc of a circle. A free curve (spline) as an end piece with a cut other than `square` is refused with "no exact geometry yet" (as 0015).
- The extension along the arc must not pass a full turn.
- A cut plane that meets the member again further along (an arc turning back on itself) is refused.

## Drawbacks

- The solid becomes a boolean result for every cut other than `square` (as in 0008).
- Extending along the arc past its end means the member is longer than its path on one side of the profile. This is the intent, the same as for a straight member.

## Alternatives considered

- **Extend along the tangent.** Gives a kink where the member leaves the arc; the cut face would not match the neighbour's.
- **Only `square` on arcs.** Simple, but the common cases (an arch on a level springing, a curved beam on a skew wall) need the plane.
- **A `mitre` value that finds its neighbour.** Rejected in 0008: members do not know each other.

## Conformance tests

Quarter circle in plan, centre (0,0,0), radius 4 m, from (4,0,0) to (0,4,0), profile 0.2 m (radial) by 0.4 m (tall), centred on the path. The full solid has volume 0.08 × 4 × π/2 = 0.502655 m³ (0.5026548). Volumes to 1e-6.

1. `end_cut: square`: the end face lies in the plane x = 0; volume 0.502655 m³.
2. `end_cut: vertical`: the same plane (the radial plane); volume 0.502655 m³.
3. `end_cut: plane`, normal (−cos 45°, 0, sin 45°), through (0,4,0): volume **0.502655 m³** (the cut off and the added wedges are equal). The top face of the end meets the plane at x = 0.2 and the bottom face at x = −0.2; the edge of each runs from y = 3.894868 to y = 4.095119 (√(3.9² − 0.2²) and √(4.1² − 0.2²)).
4. `end_cut: horizontal`: refused, since the plane z = 0 contains the tangent (90 degrees).
5. `end_cut: plane` with a normal 85 degrees from the tangent: refused. At 80 degrees it is accepted, with volume 0.502655 m³ as in case 3.
6. **Arch on a level springing.** Arc in the plane y = 0, centre (0,0,0), radius 4 m, from 30° (the point (3.464102, 0, 2)) to 90°, profile 0.2 m radial by 0.2 m across (y), centred. Tangent at the start (−0.5, 0, 0.866025). `start_cut: horizontal` (plane z = 2). Without a cut, the volume is 0.04 × 4 × π/3 = 0.167552 m³. With the cut it is **0.167548 m³**, a change of −3.2e-6 m³, from 0.2 × ∫ *r* (π/6 − asin(2/*r*)) d*r* over 3.9 to 4.1 m, where ∫ *r* asin(2/*r*) d*r* = (*r*²/2) asin(2/*r*) + √(*r*² − 4).
7. **Spline end.** A path ending in a spline with `end_cut: plane` is refused with the step named.
8. **Vertical tangent.** An arc in the plane y = 0 from 0° whose start tangent is vertical, with `start_cut: vertical`: refused. With `horizontal` it is the plane z = 0, which is square to the tangent, and the volume equals the uncut solid.

## Open questions

1. **Splines.** Needs an exact form for the swept surface (open question 1 of 0015). *Recommendation:* later, with the same tolerance as there.
2. **End cuts on an arc with a mitre of two arcs.** Two curved ribs meeting at a point: the plane of the joint is that of 0008, but the two arcs have different centres. *Recommendation:* leave to the application, as in 0008.
