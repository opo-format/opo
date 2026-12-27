---
stage: 1          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "to be opened (opo)"
spec_version: "0.2"
---

# 0072. Objects in two walls at a corner (corner windows)

Approved by the maintainer on 27 Dec 2026 ("Agreed to everything"). Built in opo-rs (engine and IFC) and in the library (`window-corner`).

## Changed after approval (27 Dec 2026)
Wording and gaps only; the coordinator decided the third point under the maintainer's delegation, to be listed for him on 5 January 2027.
- `corner.angle` is the angle on the side the object does not face (90 for a square outside corner, 270 for a square inside corner). The approved text said "on the object's side" with "below 180 is an outside corner", which did not fit; the ranges (30 to 150, 210 to 330) and the behaviour are as approved.
- Wall order: the approved text did not say. The object faces the left of the first wall; the wrong order is refused with a message to swap `wall` and `wall2`, never swapped by the engine.
- `corner.to_host2` is dropped. The object reads `corner.origin`, `corner.x` and `corner.x2` and writes both voids in its own frame; the engine places them. It can be added later without breaking any file.

## Summary
A hosted object may be placed in **two walls that meet at a corner**. It cuts an opening in each wall and is one object with one set of values. The first use is a **corner window**: glass that runs round the outside corner of a building, with or without a post at the corner.

## Motivation
An architect draws a corner window as one window: one frame, one height, one sill, glass that turns the corner. Today a hosted object has exactly one host. The library can only offer two separate windows, one in each wall, with a solid corner post of the wall between them. That is a different building: the post is the wall's masonry, not glass, and each window has its own frame.

## How it works today
A scene object names one wall by its place in the list (`wall`) and a distance `at` along its path. The wall gives the object `host.*` (thickness, faces, layers, base, height) and receives its `void`, which it cuts from itself and its layers (§4.3, §4.6). Walls that meet are joined by proposal 0009 and cut each other by 0011. An opening that passes the end of its wall is reported and refused.

## Design

### Placement
A scene object may name **two walls**: `wall` (as now) and `wall2`. Their paths meet at one point and they are joined (mitre or butt, 0009). The object **always sits at the corner**: it has no `at` of its own. How far it reaches into each wall is its own width setting (a corner window has `width` and `width2`). So the glass always meets at the corner. Without `wall2` nothing changes.

**Zero point.** The object's origin is the **outside corner**: the point where the two **outer finished faces** meet (the faces on the side the object faces; `exterior` of each wall says which). On an inside corner (the walls bend away from the object's side) it is the point where the **inner finished faces** meet. Its height is the base of wall 1 (`host.base`), as for any object; `sill_height` is measured from there. x runs along wall 1 away from the corner, y through wall 1 towards the object's front, z up.

**Depth of the frame.** Each wall has its own thickness and layers. The object sets its frame depth and its seat in each wall from that wall's values: `host.*` for wall 1 and `host2.*` for wall 2, with `seat` (§4.6) read in each. A frame that is deeper than a wall is thick is refused with a warning, as for one host.

**Outside and inside corner.** Both work. Which one it is follows from `corner.angle`: **the angle between the two walls on the side the object does not face**, the side the walls enclose seen from the object. A square outside corner (the usual corner window, the object looks out of the room) has 90 degrees; below 180 degrees the corner points towards the object (an outside corner); above 180 it points away (an inside corner, a glazed re-entrant corner; a square one has 270). The object reads `corner.angle` and builds its mitre and glass from it. Only the origin changes (outer faces for an outside corner, inner faces for an inside corner).

**Order of the walls.** The object faces the left of the first wall seen from the corner. If the second wall lies on the other side, the walls are named the wrong way round and the object is refused with a message that says to swap `wall` and `wall2`; the engine does not swap them itself.

**When the corner changes.** If a wall is moved or turned so that the walls no longer meet at that corner, the angle leaves 30 to 150 (or 210 to 330 for an inside corner), a third wall joins there, or a wall becomes curved, the object is **refused with the message below**. It never falls back to one wall and never stays quietly in the other.

### What the object sees
The object is evaluated in the frame of wall 1 (x along it, y through it, z up), as now. It also gets:
- `host2.*`: the same values the second wall gives (`thickness`, `face_front`, `face_back`, `layers`, `base`, `height`), read as `host.*` is.
- `corner.angle`: the angle between the two walls, in degrees, on the side the object does not face (see above). 90 is a square outside corner.
- `corner.origin`, `corner.x` and `corner.x2`: the zero point in plan and the directions of the two walls away from the corner, in world coordinates, for an object that needs them. Both `void` and `void2` are written in the object's own frame (x along wall 1 away from the corner, y towards the side it faces); the engine does the turning.
An object that does not declare `hosts2` (a list of host classes, as `hosts`) cannot be given `wall2`: refused, naming the object.

### The voids
The object gives its `void` for wall 1 (as now) and, if it has `wall2`, a second geometry `void2` for wall 2, written in the object's own frame. The engine places `void2` in the world with the same placement as the object and applies it to wall 2 as it applies a void to any wall, after the joins and the cuts between elements (0009, 0011). Each wall loses what its void shares with it, layer by layer, and its plan, sections, elevations and quantities agree, as for one host. The corner mass of the walls inside both voids goes with them (a glass corner with no post); the object's own post, if it has one, is part of the object.

### Drawings
The object draws itself (plan, elevation, section, 3D) in its frame, as now; the engine shows it in both walls. Wall 2's own elevation and sections show the part of the object in it.

### Refused, with a message that names the place
- The walls do not meet at a corner, or meet in a T or with a third wall at that point.
- `corner.angle` outside 30 to 150 degrees (outside corner) or 210 to 330 degrees (inside corner).
- Either wall is curved (a path with arcs): chord openings (0013) are not combined with corners.
- A void that leaves the length of its wall, or reaches past a wall's other end.
- `wall2` the same wall as `wall`.

### The corner itself
The two walls are joined (mitre or butt, 0009) and the corner stays a closed corner: **above and below the window, and beside it where the object leaves wall, the corner mass stays**, and the layers and finishes of both walls run round it as in any joined corner. Only where the object's two voids meet is the corner mass removed, and only between the object's sill and head. A window that does not reach the floor or the ceiling therefore leaves the corner standing under it and over it, hatches and layers unbroken.

### IFC
One window, counted once in a schedule. The engine writes **one IfcWindow** with all the geometry of the object. It fills the opening in wall 1; wall 2 gets an opening element with no filling (an IfcOpeningElement voiding wall 2, with no IfcRelFillsElement), which IFC allows. Quantities are those of the whole object. The conformance test checks that the window appears once and that both walls are cut.

### Library
No object changes in this proposal. After it, a new object `window-corner` (two fixed or casement units that meet at a square corner, a corner post or none) may be added. Until then, two windows and a post work as today.

## Drawbacks
- A scene object now has two hosts: each tool that edits or moves walls must know the second one.
- In IFC the second wall's opening has no filling; a viewer shows the window in one wall's opening only.
- The corner mass inside both voids is a special case of the cuts between elements.

## Alternatives considered
- **Two ordinary windows** with a post between them: works today, but is not a corner window (the post is masonry).
- **One object in one wall with a long void** reaching round the corner: a void cannot leave its wall; the second wall would stay uncut.
- **A new host kind "corner"** (the corner as an element of its own, joining two walls): cleaner for later, but needs corners as elements in the scene, a much bigger change.

## Conformance tests
- Two walls at 90 degrees, a test object with `void` and `void2` as boxes: each wall's net volume equals its gross volume less its void.
- The same at 120 degrees.
- Width and `width2` set how far the opening reaches into each wall; the glass meets at the corner for any widths.
- Walls of different thickness: the frame seats in each by that wall's own values.
- Inside corner (angle 270 degrees): the object builds and cuts both walls; the origin is at the inner faces.
- Moving one wall so that the corner opens: the object is refused, not fitted to one wall.
- Refused cases: T-join, angle 20 degrees, angles 160, 200 and 340 degrees (between or beyond the two allowed ranges), curved wall, void too long, same wall twice, object without `hosts2`.
- The corner stays closed above and below a window that does not reach the floor or the ceiling (layers and hatches run round it), and is open only between sill and head.
- IFC: one window; two openings and one window; both walls cut in IfcOpenShell and in a second kernel.

## Open questions
- Corners of more than two walls (a three-wall bay, a turret): later, if there is a case.
- A window over two storeys.
