---
stage: 1          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: ""
spec_version: "0.2"
---

# 0068. A stair gives the outline of the opening it needs in the floor above

## Summary

An object that arrives at a floor above (a stair, a ramp, an escalator) names two geometries in `host.slab_opening`: `upper`, the outline of the opening it needs in the floor it arrives at, and `lower`, the outline in the floor under its base (a pit). Each is a closed region in plan, in the object's own coordinates. The engine gives it back, placed, with an optional clearance added. A stair makes it from its own geometry and a headroom, for every kind of stair, with the last riser made by the floor or not. The user decides, per stair and per level, whether the cut is automatic, edited by hand, or off.

## Motivation

How it works today: `host.slab_opening` is a free object with a `note`. For stairs the note says "the application cuts the upper slab over the run plus headroom". Only the escalator and the moving walkway name drawn geometries (`plan_open_upper`, `plan_open_lower`) and only in the note, in prose.

The problem: in a three-storey test (two stacked concrete U stairs, a lift, slabs, guards) the opening of each slab had to be drawn by hand from the stair's footprint. The footprint is safe but too big: it also opens the floor above the start of flight 1, where the floor is wanted (the upper flight starts there). The right length depends on the stair: a steeper stair needs a shorter opening, a shallower one a longer one (worked numbers in the design). The application cannot know. Every application (Curva) would write the same geometry and get it wrong in the same places.

What would change: the object says where the opening is. The application takes it, places it and cuts it.

## Design

1. **Names.** `host.slab_opening` may have `upper` and `lower`: each is the id of a geometry of the object. Schema `host.json`: the object keeps `type: object`; `upper` and `lower` are strings that must name a geometry of the object; `note` stays. An object without them is as today.
2. **The geometry** is a closed region in the object's plan plane (z is ignored): one outline, or several outlines that do not touch (when a clearance makes them touch they become one), with no holes. It is the shape to cut through the whole thickness of the slab. It is part of the object's geometry list; it is not drawn in any representation unless the object says so.
3. **The engine** (`Evaluated::slab_opening(Level::Upper | Level::Lower, clearance)`) returns the outlines in the object's own plan coordinates (the application places them with the object's `at`, `angle` and `elevation`), each grown outwards by `clearance` metres (default 0; mitred corners; never smaller than 0). Outlines that touch or overlap after the clearance are one outline. `opo scene` uses it for slabs that name the object as an opening host.
4. **What a stair gives for `upper`.** The part of the stair's plan where a person on it would not have the headroom under the floor, up to the edge of the arrival:
   - the floor's underside is the total rise (the height of the floor's top) minus `floor_thickness`. The opening starts where the line of step edges (the nosing line) is exactly `headroom` below that underside: at that point, not at the next step edge, so the clearance at the edge of the opening is at least `headroom`, measured to the line of step edges as stair rules do. For a stair with a constant slope, **on a flight, its length along the walking line, counted back from the arrival edge, is (`headroom` + `floor_thickness`) / slope**, with slope = riser / going (a flat landing in between is inside the opening as a whole, so a turning stair is longer in plan than this figure). A steeper stair has a shorter opening and a shallower stair a longer one. Worked: headroom 2.0 m, thickness 0.2 m: at 0.17 / 0.28 (slope 0.607) the opening is 2.2 / 0.607 = 3.62 m long; at 0.19 / 0.25 (slope 0.76) it is 2.2 / 0.76 = 2.89 m;
   - `headroom` is a new length parameter, **default 2.0 m, status to_verify** (illustrative; not taken from a norm or a maker here). When the active stairs rule set gives a headroom value, that value is the default instead. `floor_thickness` is a new length parameter, default 0.2 m, illustrative;
   - **the arrival edge** is where the stair ends at the floor. With `floor_makes_last_riser` on, it is the face of the last riser (the floor's edge, the nosing of the step below). With it off, the last tread is level with the floor and belongs to the stair: the opening ends at the far edge of that tread, not at its nosing, so tread and slab never share space. Where the stair's solid continues behind a flush last tread (under the floor's edge), the opening ends at the far end of that solid. The edge therefore moves by one going between the two settings;
   - **the well and the middle belong to the opening.** The outline is one outline that includes the well between flights, the column of a spiral stair and the middle of a winder. It never leaves a strip of slab between two parts of the stair that is narrower than 0.3 m (a value to verify; e.g. the 0.2 m well of a U stair);
   - for a stair that turns, it is that outline for every flight and landing that passes the test; for a curved or spiral stair, the plan over the angle where the stair passes it;
   - a stair that does not reach the headroom line (a low stair) gives no `upper` (an empty list).
   - **Stacked stairs.** The part of the stair before the opening is not opened. Worked on the real U stair (3.0 m rise, 17 risers of 0.176 m, going 0.28 m, landing after riser 9, floor makes the last riser): the line is at 3.0 - 0.2 - 2.0 = 0.8 m, which the line of step edges passes between step 4 (0.71 m) and step 5 (0.88 m), 0.53 of the way, 0.99 m from the start of flight 1. The opening starts there (the headroom at its edge is exactly 2.0 m) and runs over the rest of the 8 treads of flight 1 (1.25 m), the landing and flight 2 to the floor. The first 0.99 m of flight 1 stays under slab. The first step of the stair on the floor above stands at the start of flight 1, which is over those four steps: on slab, not over the opening. A test checks this for every stair kind: the first tread of a stair stacked on itself is outside the opening of the stair below. A drawing of the opening of each kind is in [figures/0068-openings.png](figures/0068-openings.png) (illustration from the first draft: it shades whole steps, so each opening there starts up to one step later than the rule; computed from the plan of each stair, not by the engine).
   - **The slab may be thicker than the stair was told.** `opo scene` and the engine call warn, naming the object and the slab, when a slab that names the object as its opening host is thicker than the object's `floor_thickness`: the opening would be too short for the headroom.
5. **The user decides: automatic, edited, or none.** Each placed object that has a slab opening carries, in the file, one setting per level: `slab_cut.upper` and `slab_cut.lower`. Where: on the object's placement, the entry of a placed free object in a scene (the same entry that has `at`, `angle`, `elevation` and `plan`; `opo scene` reads it there and the engine takes it as an argument), so each stair is decided on its own and every application reads the same place. The schema is the new file `schema/0.1/slab-cut.json`.
   - `mode: "auto"`: the opening is the object's own outline (items 3 and 4). It follows the stair when the stair changes (new height, new going, a flip) or moves.
   - `mode: "edited"`: the user has changed where the cut happens. The setting stores `outline` and `auto_outline` (the automatic outline at the moment of the edit), both **in the object's own coordinates**, never in the file's: when the stair moves, turns or is flipped, the edited cut goes with it, and `auto_outline` still equals the automatic outline, so no "stair changed" warning appears. Arcs stay arcs (a vertex `[x, y, bulge]`). The engine returns the stored `outline` placed, with no clearance added (the user's outline is final), and never rewrites it. An application that lets the user drag an edge starts from the automatic outline and writes these two fields.
   - `mode: "none"`: the slab is not cut for this object. `opo scene` and the application leave the slab whole. **A stored `outline` and `auto_outline` are kept**, so switching the cut off and on again does not lose the user's work; going from `none` to `edited` uses them again.
   - **Default: no `slab_cut` means `none`.** A file that says nothing gets no cut, as today, so no existing file changes. An application that places a new stair writes `auto` (or asks the user).
   - **An edited outline is never overwritten silently.** Changing the stair changes nothing in an `edited` outline. Warnings never block; the user decides. The engine call gives: (a) the current automatic outline differs from `auto_outline` ("the stair changed since the cut was edited"); (b) the edited outline does not cover all of the current automatic outline, i.e. the part where headroom is missing (the uncovered area is named, in m²). `opo scene`, which sees the slabs and the other objects, gives two more: (c) the slab that is left by the edited outline shares space with the stair itself (the stair would pass through the floor); (d) the edited outline takes away the slab under the first tread of a stair that stands on that floor (that tread must stand on slab, as in the rule of stacked stairs above).
   - **The way back.** Setting `mode` to `auto` drops `outline` and `auto_outline`: the cut follows the stair again. That is the only change that drops them.
   - **One engine call.** `Evaluated::resolve_slab_opening(level, slab_cut, clearance)` takes the setting (none or missing counts as `none`), returns the outlines to cut, in the object's own coordinates (empty for `none`), and the warnings (a) and (b), so every application gets the same answer; `slab_opening` of item 3 stays as the automatic outline.
6. **Other objects.** A ramp gives `upper` the same way (its surface instead of its nosing line). The escalator and the moving walkway name their existing `plan_open_upper` and `plan_open_lower`; their drawings do not change.
7. **Not in this proposal:** the opening for a lift shaft (the shaft gives its own outline in a later step), and cutting through several slabs.

## Drawbacks

Two new parameters on every stair. The outline depends on a slab thickness the stair does not own, so the application must pass the same value on both sides.

## Alternatives considered

- The application takes the stair's footprint: safe, but it opens floor that is needed and cannot follow headroom.
- The application computes the opening from the stair's solid and a headroom: every application writes the same code; the object knows its own shape best.
- A slab thickness given by the host (`host.floor_thickness`): it is what the application knows, but a host-driven value changes the object per scene; a parameter does not and is how all other sizes are given.

## Existing files

None change. A file without `slab_cut` gets no cut, as before; `schema/0.1/slab-cut.json` is new and nothing refers to it yet. `slab_opening` stays an object with a `note`; objects that do not name `upper` or `lower` are as they are. Stairs gain `headroom` and `floor_thickness` parameters with defaults, so no existing file needs them. Drawings, 3D and quantities of every library object stay the same: the opening geometry is not drawn.

## Conformance tests

- An object with `host.slab_opening.upper` returns its outline placed, with `clearance` 0 and with 0.05 (the second is the first grown by 0.05 m).
- Straight stair, headroom 2.0 m, thickness 0.2 m: at riser 0.17 / going 0.28 the rectangle is 3.62 m long (counted back from the arrival edge); at 0.19 / 0.25 it is 2.89 m. A steeper stair is shorter.
- U and L stairs: the union of the parts that pass the test; a flight that stays under the headroom line is left out.
- `floor_makes_last_riser` on and off: the arrival edge moves by one going; off, the opening ends at the far edge of the last tread and does not share space with it.
- U stair: the well between flights is inside the outline (no 0.2 m strip); spiral: the column is inside; winder: the pivot is inside.
- Two stairs stacked on each other: the first tread of the upper stair is outside the opening of the lower one.
- A slab thicker than `floor_thickness` gives a warning that names the object and the slab.
- `headroom` default: 2.0 m with no rule set; the rule set's value when one is active.
- A stair too low to reach the headroom line returns no outline.
- An object without `slab_opening.upper` returns an error that names the object (as `plan_above` does in 0057).

- `slab_cut` auto: the opening is computed from the stair as in item 4 (as before).
- `slab_cut` none or missing: the slab is whole; auto: cut; edited: the stored outline is cut exactly, with no clearance added.
- Edited outline: move and turn (and flip) a stair that has an edited cut: the cut goes with it exactly, and there is no "stair changed" warning.
- Edited outline: change the stair's height or going: the outline is unchanged and the warning (a) appears; an outline that leaves headroom uncovered gives (b) with the uncovered area; none of them changes the outline.
- `opo scene`: an edited outline whose slab shares space with the stair gives (c); one that removes the slab under the first tread of a stair standing on that floor gives (d).
- `none` with a stored outline: no cut, the outline is still in the setting; set to `edited` again, the same outline is cut. `auto` drops the stored outline.
- A file with no `slab_cut` builds the same as before this proposal (volume and plan of the slab unchanged).

## Changes after approval

- 2026-12-27: the formula is the rule. The worked U-stair example started the opening at the first step edge above the line, which leaves 1.918 m at the slab's edge instead of 2.0 m; it now starts where the line of step edges meets the headroom line (item 4). A flush last tread (or the solid behind it) ends the opening at the far end of the stair (item 4, arrival edge), where the straight stair stopped 0.22 m short. The six library stairs were corrected and a scene test per stair checks that stair and slab share no space and that the stair, lifted by the headroom, still does not touch the slab. Nothing existing changes: the cut is off unless switched on.
- 2026-12-28: a ramp gives `upper` too, by the same rule with its surface in place of the line of step edges: the opening starts where the ramp surface is exactly `headroom` below the underside of the floor above, measured straight up from the surface, and runs over the rest of the ramp (every flight, landing and turning landing that passes the test) to the top; the ramp has `headroom` and `floor_thickness` parameters like the stairs (library ramp 0.3.1). A kerb or wheel guard along the edge does not count as headroom.

## Open questions


- The value of the stairs rule set's headroom (it replaces the 2.0 m default when active) and the same for ramps.
- 0.3 m for the narrowest strip of slab left between parts: to verify.
- The lift shaft outline (a later proposal).
- Whether `upper` of a stair should include a margin to the guard posts: not here, the application's clearance does it.
