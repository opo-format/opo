---
stage: 1          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/library#153"
spec_version: "0.2"
---

# 0038. Free-curve outlines: offset within a stated tolerance

## Summary

Lets a drawn outline (a window or door opening, a frame profile, a sash) contain free curves (splines), not only lines and arcs. A frame that follows such an outline is built from an **offset curve**, and an offset of a free curve is not exact. The proposal says how close it must be, and where the file states it, so nobody takes it for exact. Draft: nothing is built yet.

## Motivation

How it works today: an outline is a closed curve of lines and arcs (proposals 0012 and 0026), or a circle. The offset of a line or an arc is again a line or an arc, so it is exact. For a spline the offset returns nothing, and the part that needs it used to disappear silently (the glass of a casement window did). Since library#526 the window gives a clear error instead.

What would change: a spline in the outline becomes allowed. The offset is an exact rational curve (NURBS) that stays within a stated distance of the true offset.

Why: library#153 asks for the outline as lines and arcs "and a circle too", and says free curves "can come later". The issue names no concrete free-curve object, and nobody has asked for one in the project so far. This proposal is therefore a draft kept ready, not a request to build.

## Design

All lengths are metres (decision 0005).

1. **Allowed:** `offset(curve, d)` accepts a curve with spline segments. The result is a curve of rational quadratic or cubic NURBS segments (proposal 0012 already allows them).
2. **Tolerance:** the result is within `offset_tolerance` of the true offset at every point. The default is 0.0001 m (0.1 mm). A recipe may ask for another value in the `offset` call.
3. **Where it is stated:** the result is a curve value that carries `approximate: true` and `tolerance`. A part built from it lists both in its report, the engine prints a note, and an IFC file marks the profile in a property set (as proposal 0054 does for helices). A part built from lines and arcs only carries nothing, because it is exact.
4. **Offset that crosses itself:** when the distance is larger than the smallest radius of curvature on the inner side, the true offset has loops. The engine removes the loops and keeps the outer boundary; if nothing is left, or the removal would change the topology of a shape with a hole, it refuses with a clear message naming the part and the distance. It never drops a part silently.
5. Lines and arcs keep today's exact behaviour: existing files do not change.

## Drawbacks

- The first approximate value in a format that promises exact geometry (decision 0029). The marking in point 3 is what keeps the promise honest.
- Loop removal is real engine work.

## Alternatives considered

- **Sweep along the spline plus a solid difference:** no tolerance, but the frame is built by cutting two bodies, which is much more engine work and fragile near cusps.
- **Do nothing:** keep lines and arcs only, with the clear error. Cheapest, and right if nobody needs free curves.

## Conformance tests

An outline with one spline: offset inside and outside; the result lies within the tolerance (checked by sampling); `approximate` and `tolerance` are present; an offset past the radius of curvature either gives the outer boundary or the named error.

## Open questions

- Is there a real object that needs free curves? If not, leave this at stage 1.
- Default tolerance: 0.1 mm is a guess to be checked against what Rhino and IFC readers accept.
