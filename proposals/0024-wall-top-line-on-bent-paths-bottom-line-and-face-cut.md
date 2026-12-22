---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/library#152"
spec_version: "0.2"
---

# 0024. Walls: top line on bent paths, a bottom line, and a top cut by a face

## Summary

Proposal 0019 gives a wall with a straight path a `top_line`. This proposal adds the three parts of `library#152` that 0019 left for later: (1) the top line on a **bent path** (a chain of straight segments), (2) a **bottom line**, the same as the top line for the underside, and (3) a **face cut**, a plane that cuts the top of the wall and may slope across it. Walls along arcs stay with proposal 0013.

## Motivation

`library#152` asks for walls with a top that slopes or steps (top line), walls that stand on a ramp or a stepped footing (bottom line) and walls under a roof that slopes across them (face). Proposal 0019 and the library template (`top_line`) cover the first part for straight walls. Still missing:

- A gable wall that turns a corner, or a wall under a stair that bends, has a bent path. 0019 refuses it with a check and keeps the flat top.
- A wall on a ramp or on a stepped footing has a flat bottom at `bottom`.
- A wall under a roof that slopes across it has one side higher than the other. A top line cannot say that, because it has one height at each distance.

An application can work out all three from what lies above and below the wall, so OPO needs only the values, not the roof or the slab.

## Design

All lengths are metres, angles degrees (decision 0005). Heights are measured from the wall's base, as in 0019. The text below assumes 0019 is in place.

### 1. Top line on a bent path

`top_line` keeps its form, a list of `[distance, height]`, with these changes for a path of two or more straight segments:

- `distance` is measured **along the path** through its corners, from the start. The last point is at the length of the whole path.
- The line is straight between points as before. A step is two points at one distance.
- **Corners.** At a bend the two walls meet in a mitre or a butt (proposal 0006). A point of the wall takes the height of the line at the distance of its nearest point on the path, clamped to its own segment. A piece of the wall near the corner therefore has the height the line has at the corner.
- To keep that unambiguous the line must be **level** over the corner zone of every bend: the distances from *d* − *e* to *d* + *e*, where *d* is the distance of the bend, *e* = *f* · tan(*θ* / 2), *f* the distance from the path to the farthest face of the wall, and *θ* the angle the path turns at the bend (0° is straight on). If it is not level there, a check says so and the wall keeps its flat `top`.
- Side area and volume are those of the true shape. For a wall with a mitre at each bend and a line that is level over the corner zones, *volume* = *thickness* × ∫ *h* ds along the path, where the outer face gains and the inner face loses the same length at the corner height.
- Open-ended paths only; a closed path (a chimney) may have a line with the same height at distance 0 and at the length.

Walls along arcs: the line is measured along the true length of the curve once proposal 0013 is in place. This proposal does not change 0013.

### 2. Bottom line

`bottom_line` is an optional list of `[distance, height]`, exactly like `top_line` (same rules for distances, steps, bends and corner zones). It sets the underside of the wall. Without it the underside is flat at the base (height 0).

- Heights may be negative (a footing below the base).
- The bottom line must not lie above the top (line, face or flat `top`) at any distance. Where the two touch the wall has no height, which is allowed only at a point, not along a stretch; a check says so.
- All layers start at the bottom line, as they end at the top line.
- An opening that starts below the bottom line is cut off there, with a check, as at the top.
- `Height` quantity (open question 3 of 0019): the largest vertical distance between the two lines, so a wall on a ramp reports its tallest section, not the highest point above the base.

### 3. Top cut by a face

`top_face` is an optional plane that cuts the top of a wall with a **straight** path:

```yaml
top_face:
  height: 3.0          # height of the plane above the base, on the path at distance 0
  slope_along: 0       # degrees; positive rises with the distance
  slope_across: 30     # degrees; positive rises towards the left of the path direction
```

The height of the plane at a point at distance *s* along the path and distance *n* across (positive to the left) is *height* + *s* · tan(*slope_along*) + *n* · tan(*slope_across*). Both slopes must be less than 80° in size (check).

- If the wall also has a `top_line` or a flat `top`, the top is the **lower** of the two at each point.
- Every layer ends at the face. Joins and openings work as in 0019; an opening that reaches past the face is cut off there, with a check.
- Side area is that of each face of the wall, taken separately: the two faces of a wall under a face sloping across it differ.
- `Height` is the highest point, as in 0019.
- A bent path with a face is a check and the wall keeps its flat top (open question 2).

## Drawbacks

- Three more values on the wall; bent paths with a line need the corner rule.
- The corner rule (line level at bends) is a limit. It keeps the mitre exact; a gable that starts exactly at a corner must put a flat stretch there.

## Alternatives considered

- **A `profile` polygon in elevation** (named in the archetype). More general, but harder to join and cut openings in; the lines and the face are what the issue asks first (as in 0019).
- **Measure the line along each face.** The inner and outer face have different lengths at a bend, so one value would give two shapes. The path distance is one number for the architect.
- **Let the line vary across the corner.** Gives a sloped mitre plane. Rejected for now: needs a boolean mitre of two lines of different height.
- **A face given by a normal vector.** Equal in power; two angles read better for the common roof plane.

## Conformance tests

Values are geometry, no norm values. Each to 1e-6 unless said.

1. **Bent path, top line.** Path (0,0)–(4,0)–(4,3), 0.2 m thick, one layer, centred, mitre at the bend. Top line `[[0,2],[3.5,3],[4.5,3],[7,4]]` (level over the corner zone: *e* = 0.1 × tan 45° = 0.1). Side area of the path 20.5 m² (8.75 + 3 + 8.75), volume 0.2 × 20.5 = **4.1 m³**. Outer face 21.1 m², inner face 19.9 m².
2. **Bent path, not level at the corner.** The same path with top line `[[0,2],[7,4]]` (it climbs through the corner zone). A check says so and the top is the flat `top`.
3. **Bottom line, ramp.** Wall 6 m long, 0.23 m thick, default layers, flat top at 3 m, `bottom_line` `[[0,0],[6,1]]`: side area 15 m², volume 3.45 m³. The sloping underside is 6.082763 m long.
4. **Bottom line, stepped footing.** The same wall, `bottom_line` `[[0,0],[3,0],[3,0.5],[6,0.5]]`: side area 16.5 m², volume 3.795 m³.
5. **Gable on a ramp.** The gable of 0019 (3 m, 4.5 m at the middle, 3 m) with the ramp of case 3: side area 19.5 m², volume 4.485 m³.
6. **Bottom above top.** `bottom_line` `[[0,0],[6,3.5]]` under a flat top of 3 m: a check, since the lines cross.
7. **Face across the wall.** Wall 5 m long, 0.2 m thick, one layer, centred on its path, `top_face` `{height: 3, slope_across: 30}`: height of the right side 2.942265 m, of the left side 3.057735 m; volume **3 m³**; area of the right face 14.711325 m², of the left 15.288675 m².
8. **Face and line together.** The same wall with a flat `top` at 3 m: the left side is cut at 3 m, so the cross-section loses a triangle of 0.5 × 0.1 × 0.057735 m² and the volume is 3 − 5 × 0.0028868 = **2.985566 m³**; the right side is at 2.942265 m.
9. **Face along the wall.** Wall 4 m long, 0.2 m thick, `top_face` `{height: 3, slope_along: 45}`: height 3 m at the start and 7 m at the end; volume 0.2 × 4 × 5 = 4 m³; top face length 4 × √2 = 5.656854 m.
10. **Refused.** `slope_across` 80° or more; a face on a bent path; `bottom_line` with a decreasing distance.

## Implementation (stage 2)

First slice, in spec 0.2 and opo-rs: the **bottom line** and the **top face** on straight paths, with their conformance cases (`conformance/joins/top-line.json`, `conformance/objects/wall-top-line.json`; proposal cases 3 to 10 except the bent-path top line). The **top line on a bent path** (part 1 above, cases 1 and 2) is the second slice: see below.

Choices made in the slice:

- The face is read from the wall's derived value `top_face`, a context `{height, slope_along, slope_across}` or null; the class template gets the parameters `top_face_on`, `top_face_height`, `top_face_slope_along` and `top_face_slope_across`.
- A wall with a face and no top of its own has its flat `top` above the face, as in cases 7 and 9 (an unconnected height above the face).
- Where the bottom line only touches the top at a point or along a stretch the lines do not cross and no check fires; only a bottom line above the top is a check.
- A section across a wall under a face is cut by the face where it is cut, sloped across the wall (second slice; the first slice drew it up to the face on the path).

Second slice, the top line on a bent path (cases 1 and 2, `conformance/joins/top-line.json` cases `bent-level`, `bent-climbs`, `bent-three-legs` and `bent-path`, and `conformance/objects/wall-top-line.json`):

- The check `top_line_straight` is replaced by `top_line_level_at_bends`, a warning, with the derived values `path_seg`, `path_s` and `bend_zones` (the zone of each bend as distances `a` and `b`).
- A step or a slope inside a zone fails the check; a step exactly at the edge of a zone does not.
- The engine builds a bent wall as one solid: the joined plan shape is cut along the bisector of each bend, and each part is drawn under the line measured from the start of its leg. As the line is level over every zone, the parts meet exactly.
- Bottom lines and top faces keep to straight paths.

Third slice, the bottom line and the top face on bent paths (`conformance/joins/top-line.json` cases `bottom-line-bent-level`, `bottom-line-bent-climbs`, `bent-top-and-bottom-line` and `face-on-a-bent-path-*`, and `conformance/objects/wall-top-line.json`):

- The check `bottom_line_straight` is replaced by `bottom_line_level_at_bends`, a warning, with the same rule as the top line: level over every bend zone, else the wall keeps its flat bottom and a note says so. `top_face_straight` is dropped.
- **Open question 2, answered for this slice.** The proposal's text recommended "later", so this is the simplest rule that fits it: the face on a bent path is one plane in plan, in the frame of the first leg (distance 0 at the start of the path, `slope_along` rises along the first leg, `slope_across` rises towards its left). It is the plane the proposal says is "easy in plan coordinates"; it needs nothing from proposal 0013 because a bent path (lines only) has a left side. The top is the lower of the plane and the flat top or top line. Faces on paths with arcs stay with proposal 0013.
- The template gives no side areas, volume or highest point for a bent wall under a face (null); the engine's solid gives the exact volume.

## Open questions

1. **Sloped mitre.** Should a line that changes through a corner be allowed? *Recommendation:* no; keep the level-corner rule for now.
2. **Face on a bent path.** The plane is easy in plan coordinates (a point and two slopes). *Recommendation:* later, once 0013 settles how a curved path has a left side.
3. **Names.** `top_face` against `top_plane`. *Recommendation:* `top_face`, as in the issue.
