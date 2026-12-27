---
stage: 1          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/opo#202"
spec_version: "0.2"
---

# 0059. Doors and windows hosted in a curtain wall

## Summary

A curtain wall (a grid with members and panels, proposals 0001, 0028, 0029) becomes a host, as a layered wall is (proposal 0004). A door or a window placed in it gives the grid a hole of its own outline: the panels are cut to the hole, the members inside it are left out and the members that cross it stop at it. The object seats against the members' depth. Nothing changes for a curtain wall without a hosted object, and the `holes` input of proposal 0029 stays as it is.

## Motivation

An office partition or a shopfront is a glazed run with a door in it. Today the application cuts a hole of 0.9 × 2.1 m with `holes` and places a door object at the same spot by hand, and nothing says the two are the same size: change the door's width and the hole stays. The door cannot be hosted, because only walls with layers provide a host agreement (spec §4, host agreement). Doors in curtain walls are everyday practice, so the hole and the door should know about each other.

Example used below: a straight run of 4.8 m, `module` 1.2 m, `storey_height` 2.7 m, no spandrel, one row of cells, `edge_width` 0.04 m, member depth 0.05 m. A door of 0.9 × 2.1 m placed with its middle at 2.4 m along the run, standing on the floor.

## Design

All lengths are metres (decision 0005).

### 1. What a curtain wall provides

No new flag. The standard already says who hosts whom with `hosts` (a door lists `IfcWall`; proposal 0048 added `IfcSlab` and `IfcCovering`). Here a door or window lists `IfcCurtainWall`, and a curtain wall that provides the host values is a host, as a slab is. It gives, at the placement: `thickness` (the depth of the real frame box: the mullions with any cap, the transom never being deeper), `face_front` and `face_back` (offsets of that box's faces from the baseline along +y and −y, both positive). The box is not centred on the baseline: the glass offset, `panel_place` and the cap move it, so the two offsets differ, `exterior` (`front`, `back` or `none`, from an optional input, default `none`), `layers` (empty), `core_front` and `core_back` (the same as the faces), `base` and `height`. A hosted object reads them as `host.<name>`. An object placed in a curtain wall that provides no values is refused (§6).

### 2. The hole

The placed object's void, projected along y onto the plane of the run, is a closed outline (u along the baseline, v up). It is added to the grid as one more entry of `holes`, with the id of the hosted object. Everything proposal 0029 says about a hole then applies, unchanged: panels the outline crosses are cut to its edge; a cell wholly inside it is empty (0028); members inside it are left out; members it crosses are shortened with square ends. Holes of the instance and holes of hosted objects are one union.

So there is no special rule for "in place of a cell": a door as wide and as high as a cell leaves that cell empty, one narrower than a cell cuts the panel, and one wider covers several cells. A mullion or transom that would cross the door is shortened to the door's edge (it stops at the hole) with a square cut. **Default: the door's own frame carries the cut end.** No extra member is added; the door's frame is the surround and the member butts against it. The cut end is not capped, so nothing is drawn or counted twice. An application that wants a trim member adds it as its own object.

**Grid lines.** A hole that is not on the grid leaves an L-shaped glass panel next to the door and a mullion running into the door head. The stick therefore gets an option, `lines_at_holes`, that puts a post at each jamb and a rail at the head, the lines being driven by the holes. It is on when objects are hosted and off for walls without hosted objects, so existing files do not change. Details in "Grid lines at the hole" below.

**Ends of members.** Members end square at a hole with trim 0 (proposal 0029). That is right when the object's void is the full outer outline of its frame; a void smaller than the frame leaves a gap, so the void of a door or window in a curtain wall must be its outer outline, and the main opening of §2 is that outline.

**Spandrels and fire stops.** A hole through a spandrel cell removes the spandrel's back panel as well as the glass: the back panel is part of the cut panel. The stick's fire stop (a band along the baseline at each floor) is *not* interrupted by a hole; the stick gives a warning when a hole reaches a floor level. Interrupting the stop is later work.

**Corner posts.** Corner posts are deeper than mullions. A door near a corner should clear the post, not only the end of the run. The first version only warns: when the opening comes closer to a corner than the mullion depth or width, the engine says so (opo-rs#420) and does not move the object. Automatic clearance is later work.

**The bottom track.** The sill or base track (the edge frame's sill member) stops at the hole like any member, so the threshold is clear for the full width of the door. The door brings its own threshold if it has one.

**Leaning and multi-angle walls.** The hole is a prism along y in the plane of the run, so a door is allowed only where the surface is a vertical plane per run: a run with a turn is fine if the door lies wholly in one straight run (0029 §1). A surface that leans (is not vertical) is refused with a message ("door in a leaning curtain wall"). **Upright faces (a gable or a sloping top).** A curtain wall drawn as a face (`surface.face`, proposal 0032) takes a vertical door or window wholly in its plane. The face must be upright: a leaning or horizontal face is refused. It is one straight run along its horizontal direction. The hole is given in the face's own frame: `u` from its left end, `v` up from its lowest corner. Grid lines at holes (below) work on faces the same way. The object stands on the wall's own base: the z of the face's lowest corner, or `surface.base` for a baseline wall. This is not the storey level, so a wall on a slab or a plinth is not refused for not standing at z = 0, and the door's foot is at the wall's base. Over a sloping edge the rule is as for any member: the head must clear a sloping upper edge by the width of the wall's own member there (`max(mullion width, transom width)`). Where the base of the face rises, the foot must be on or above the lower edge over the whole width of the object; otherwise it is refused ("its foot goes … below the lower edge"). Doors in leaning faces are left for a later proposal. A hole does not move when the module changes, because the object's place is in metres along the baseline.

**Which outline.** The hole is the object's *main opening*: the outline of its clear opening, without the notches a window's void has for sill boards and reveals (a curtain wall has no wall depth for them to sit in). The notches are left out. **Sill boards and other parts that sit in a notch are left off, with a warning** that names the part; the window is not refused. **Arched, round and slanted outlines:** the hole follows them. Proposal 0029 takes holes of lines and arcs, and the panels are cut to the true curve (a circle stays a circle); a free curve is refused as in 0029. **Two hosted objects whose outlines overlap are refused**, naming both. A hosted object whose outline overlaps a hole of the instance is the same union as in 0029 and is allowed.

**Curved runs.** A run along an arc is allowed only if the curtain wall builds it from flat panels (facets) and the door lies wholly within one facet; otherwise it is refused ("door across facets" or "door in a curved run").

### 3. What the object seats against

The object is placed as in a wall of thickness `host.thickness`, centred on the line between `face_front` and `face_back`. Its frame depth should not exceed the members' depth: if it does, the build gives a warning naming both depths and the object sticks out of the members by half the difference on each side (nothing is cut for it). The `y` flip of decision 0030 swaps front and back (the swing side), as in a wall. The object cuts nothing beyond the outline: its `cut_depth` is ignored (there is no solid to cut), and a void that is not a prism along y is refused.

### 4. Drawings, quantities, IFC

- **Plan.** The object's own plan symbol is drawn on its seat, as in a wall; the frame members of the curtain wall stop at the hole.
- **Elevation.** The hole is white; the object is drawn in it.
- **Section.** A section through the opening cuts the object and the members on both sides of it; the glass of the cells it replaces is not there.
- **Quantities.** The curtain wall's glazed area and member lengths lose what the hole takes (as with `holes` today); the object has its own quantities.
- **IFC.** The object is an `IfcDoor` or `IfcWindow` aggregated into the `IfcCurtainWall` with `IfcRelAggregates`; no `IfcOpeningElement` is written, because the curtain wall has no solid to open. Checked in the schemas (IfcOpenShell 0.8): in IFC4 and IFC4X3 `IfcRelAggregates` relates any `IfcObjectDefinition` to a set of them, and `IfcCurtainWall` is a building element (IFC4) or built element (IFC4X3), so the door is a legal part in both. To be read back in the test with IfcOpenShell (`element.Decomposes`).

### 5. Existing files

None change. A curtain wall without a hosted object and the `holes` input behave exactly as before. An object that lists no curtain wall in its `hosts` is not placed in one.

### 6. What is refused

Each is refused with a message that names the object and the number:

- the curtain wall provides no host values ("`<curtain wall>` is not a host");
- the surface leans, or is a face that leans or is horizontal ("not an upright face");
- the head goes past, or comes within the member width of, a sloping upper edge of a face;
- the foot goes below a rising lower edge of a face;
- the object does not list `IfcCurtainWall` in `hosts`;
- the object has no void, or its void is not a prism along y;
- the outline reaches outside the run by more than 1 mm (a door wider than the run, past its end); the part inside the run is *not* cut silently (clearance to the corner posts is not tested yet, see "Corner posts");
- two hosted objects whose outlines overlap (both named);
- a run along an arc and the object not wholly within one flat facet;
- the outline crosses a corner of the baseline (as a hole may not, 0029 §1);
- the object's frame depth is more than twice the members' depth (a warning below that).

### Grid lines at the hole, spandrel back panel and fire stops

- **Grid lines.** When objects are hosted, the curtain wall's option `lines_at_holes` is on by default (off for walls without hosted objects, so existing files do not change). The grid gets a post line at each side of the hole, set off by half the mullion width, and a rail line above the head (and below the sill if it is off the floor), set off by half the transom width. A division line within 0.1 m of a new line moves onto it, so the two become one. Border and corner lines never move. Every pane is then a rectangle. With the option off, the plain cut stays available.
- **How far the posts and rails run.** A post line is a grid line like any other: it runs the full height of the wall. A rail line runs the full width of the run, so the head rail continues across the wall to its ends. Without a head rail (no transoms), a division line that falls inside the width of the hole is left out, so the pane above the door is one piece and no mullion stands on the door head; with a head rail it stays, standing on the rail (case H).
- **A jamb close to an existing mullion.** A division line within 0.1 m of a new jamb line moves onto it, so the two become one post and no sliver pane is left. Example: a door 0.9 m wide, with its left jamb 5 cm from a mullion at 1.2 m, gets one post at the jamb; the mullion moves 5 cm to it (the module changes by 5 cm for that bay). Border and corner lines never move: a jamb within 0.1 m of one is skipped and the frame itself acts as the post.
- **Spandrel back panel.** It is part of the cut panel, so a window through a spandrel row cuts the back panel too (checked: no overlap).
- **Fire stops.** A fire stop behind the frame is not interrupted by a hole. When a hole reaches a floor level, the curtain wall gives a warning (`fire_stop_at_hole`) and the stop is closed in the detail of the door or window. Interrupting the stop is left for later.
- **Corner post clearance:** a warning only; see "Corner posts".

## Drawbacks

A door's frame and the curtain wall's members meet without a rule for the joint, and nothing seals it in this first version. By default the door is centred on the member depth. When its frame is thinner than the mullion, the architect sees the mullion's side face stay visible on each side of the door frame (a step of half the difference in depth); when it is deeper, the door frame sticks out by the same half difference and a warning is given. A shopfront with a transom over the door needs the door's height to match a transom line, or the transom is shortened at the door's edge; that is the application's choice.

## Alternatives considered

- **Only a hole, plus a hosted object that does not cut** (today, with a check). The hole and the door would still drift apart. Rejected.
- **A door as a cell component** (`overrides` with `component`): works only on the grid's lines and moves with the module. A hosted object keeps its place in metres.
- **Doors as part of the curtain wall object**: one more option set on an object that is already large, and no way to use the library's doors, their hardware and their IFC.

## Conformance tests

`hosted/curtain-wall-door.json` (numbers to be fixed when it is built):

1. The example above, no door: the grid as before (segments and cells unchanged).
2. With the door: one entry in `holes` with the door's outline; the panels the outline crosses are cut to it; the members inside are left out; the glazed area is the run's less the outline's area.
3. The door moved 0.2 m along the run: the hole moves with it; no cell id changes.
4. The door's width changed to 1.0 m: the hole is 1.0 m wide.
5. A door as wide as one cell, on its lines: that cell is empty, no panel is cut.
6. A door wider than the run, past its end, crossing a corner, an object with no void: each is refused with its message.
7. A window with sill notches: the hole is its main opening, the sill board is left off with a warning. An arched window: the hole follows the arch. Two overlapping objects: refused. A curved run: allowed within one facet, refused across.
8. The `y` flip swaps the swing side; the hole is the same.
9. A partition without transoms, a door 0.9 m wide under a mullion: posts at both jambs, the mullion over the door is left out, the pane above is one rectangle. The same with transoms: the head rail runs across and the mullion stays on it.
10. A door whose jamb is 5 cm from a mullion: one post, no pane narrower than 0.1 m.
11. A hole reaching a floor level: the warning `fire_stop_at_hole` is given.
12. A gable face (rectangle with a pointed top) with a door off the middle: the hole is in the face's frame, the grid is cut to it and the door stands at the face's lowest corner. A door whose head is too high under the slope: refused. A door on a face whose base rises (foot below the lower edge): refused with its own message. A wall on a plinth (`base` 0.3, or a face with its lowest corner at 0.2): not refused; the door's foot is at the wall's base. A leaning face: refused.

## Open questions

- Answered: a window in a spandrel cuts the back panel too, as any cell.
