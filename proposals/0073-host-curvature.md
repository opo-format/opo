---
stage: 1          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "to be opened (opo)"
spec_version: "0.2"
---

# 0073. The host says whether the wall is curved

Draft for the owner's own yes. Not approved. Number 0073 was free on opo main on 27 Dec 2026.

## Summary
The host agreement (proposal 0004, §4.6) gets one more value: **`host.radius`**, which tells a hosted object whether its wall is straight or bends, and which way. An object may then refuse or warn on a curve, or choose another shape.

## Motivation
A bay window has a flat back and stands on a straight wall face. On a curved wall its frame and floor would cut into the wall, or leave a gap. The object cannot know, because the host gives it thickness, faces, layers, base and height but nothing about the path. The same holds for every object that stands proud of a wall face (a bay window, a canopy, a plinth board). They can only say "straight walls only" in their description.

## How it works today
A wall gives `host.thickness`, `face_front`, `face_back`, `exterior`, `layers`, `core_front`, `core_back`, `base` and `height` at the insertion point (§4.6). An opening in a wall along an arc is a chord (proposal 0013 §4); trim boards are scribed. An object has no way to read the curve.

## Design
`host.radius` is the radius of the wall's **location line** at the insertion point, in metres, with a sign:
- **empty (`null`)**: the wall is straight there (a line, or a point on a straight part of a path with arcs).
- **positive**: the location line bends **towards the front** (+y of the object): the centre of the arc is on the front side, so the front face is the **inner** (concave) face and the back face is the outer one.
- **negative**: the centre is on the back side: the front face is the **outer** (convex) face. A bay window on the outside of a curved building has an outer face in front and sees a negative radius.

The value is **measured to the location line**, not to a face. A second value, **`host.face_front_radius`** and **`host.face_back_radius`** (same sign rule, empty for a straight wall), gives the radius of each finished face (`radius` less or plus `face_front` and `face_back`), so an object that stands on a face need not do the sum. A wall with rounded corners (`corner_radius`, proposal 0026) gives the radius of the arc where the object stands, and empty on its straight parts.

An object may read them in its rules: `host.radius = null` for a straight wall; `abs(host.radius) < 5` for a tight curve; and a check may refuse with a message ("This bay window stands on a straight wall; the wall here bends with radius 4.2 m."). An application that gives no value leaves it `null`, like the other host values.

Nothing changes for a file that does not read it. Existing objects and their results are unchanged.

## Drawbacks
- One more value for each host to provide. For a wall along an arc it is read from the path; for other hosts (slabs, roofs) it is `null`.
- At an insertion point right on the join of a line and an arc, the value is that of the part the object's centre falls in.

## Alternatives considered
- **Only a yes/no `host.curved`**: simpler, but an object cannot tell a gentle curve (a bay may still fit) from a tight one, nor which way it bends.
- **Make every projecting object scribe to the wall** (as casings are, proposal 0013): right for thin boards, wrong for a bay window, whose frame has its own plane.
- **Say it in the description only** (today): the object quietly does not fit.

## Conformance tests
- A straight wall gives `host.radius = null`, `face_front_radius = null`, `face_back_radius = null`.
- An arc wall with the centre on the front side: `radius` positive, equal to the arc's radius; `face_front_radius = radius - face_front`, `face_back_radius = radius + face_back`; the same wall mirrored gives the negative values.
- An object with a check `host.radius = null` is refused on the arc wall, with its message, and accepted on the straight one.
- A wall with a rounded corner: the value is the corner radius on the arc and `null` on the straight parts.

## Open questions
- Whether the free-curve walls of proposal 0013 should give the radius of curvature at the insertion point (they have no single radius).
- Whether an application wants the sagitta of the chord (proposal 0013 §4) as well, for objects that must stay inside a given depth.
