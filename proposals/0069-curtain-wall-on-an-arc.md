---
stage: 1          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/library#793"
spec_version: "0.2"
---

# 0069. A curtain wall on an arc

## Summary

The baseline of a curtain wall may run along arcs as well as straight lines. The grid is laid out along the developed length of the curve, as it already is along a polyline. A setting, `arc_panels`, says how the glass follows the curve: `flat` (the default and the common case: every bay between two posts is a flat pane, the posts stand on the arc and are turned to it) or `curved` (every bay is one curved sheet of glass, the transoms are arcs). Nothing changes for a curtain wall whose baseline is a polyline.

## Motivation

A curved shopfront, a rotunda or a bay window is a glazed run on an arc. Today the baseline of a curtain wall is a polyline: an architect draws the arc as many short straight runs, the pattern restarts on every run, each vertex gets a corner post, and the bays come out uneven. The spec already says a baseline "is a polyline or arc" (proposal 0001), but only the polyline is built. Curva Lite asked for it (library#793).

Example used below: a quarter circle of radius 6 m (arc length 9.425 m), `module` 1.2 m, `storey_height` 3.0 m, one row of cells.

## Design

All lengths are metres, angles degrees (decision 0005).

### 1. The baseline

`surface.baseline` accepts a curve value (proposal 0012): lines and arcs, open. A polyline of points is still a curve value. Each straight run and each arc is a **run** of the baseline. An arc must have a sweep of at most 180° (a larger arc is given as two arcs; a closed baseline is not part of this proposal). A baseline that crosses itself, or an arc whose radius is smaller than the largest member depth, is refused with a message.

Where two runs meet at a point with the same tangent (a line running into an arc, or two arcs, which need not share a centre: an S-curve has centres on opposite sides), the point is **smooth**: it gets no corner line and no corner post. Where the tangents differ by more than 0.1° it is a **corner**, as today.

### 2. The grid on an arc run

The layout of `u` runs along the **developed length** of the run (the arc length), as the holes of proposal 0029 are already measured. The pattern restarts on every run (proposal 0001), as it does between two straight runs. This holds at a smooth junction too: a post stands exactly there and the bay next to it may come out shorter or longer than the module. A later option, `pattern_through_smooth`, may let the pattern run through smooth junctions. A bay therefore is `module` long along the arc; its chord is a little shorter. **Side of measurement:** `module`, `chord` and `sagitta` are measured on the baseline, which is the glass plane (the outside face of the pane in `flat` mode, the glass sheet in `curved`), and the glazed `area` is that of the glass on the baseline. The members' own depth lies on both sides of it and is not part of the module. Every cell reports `chord` (the straight distance between its two posts) and `sagitta` (the height of the arc over the chord), both 0 on a straight run; a build warning names a cell whose sagitta is more than 5 % of its chord (too coarse a bay for the radius).

Segments (grid lines between two nodes) are as before, with two additions on an arc run:
- an **upright** segment (mullion) has `normal` along the radius at its position, so a member profile turned to the segment's `normal` stands radially. This field exists today; on a straight run it is the same for the whole run, on an arc it differs per segment.
- a **level** segment (transom, edge member) has `path` a line when `arc_panels` is `flat` (one segment per bay, chord to chord) and an arc when it is `curved` (one segment for the whole run, the whole arc). Its `normal` and `length` follow (the chord for flat, the arc length for curved).

`cells` on an arc run are, for `flat`, planar quadrilaterals (`outline` 3D, `normal` along the radius at the middle of the chord, `curved: false`); for `curved` they have `curved: true`, `centre`, `radius`, `start_angle`, `sweep` and `outline` the four 3D corners (the chord quadrilateral, for areas of the frame). `area` of a curved cell is the exact area of the cylinder sheet (arc length times height).

**Posts.** With `flat` panes the post at a smooth line-to-arc junction stands at the bisector of the line and the first chord. The first chord leaves the line at half the angle of one bay (θ/2), so the post turns by a quarter of the bay's angle (θ/4) from the line. A post between two chords of an arc turns by half the angle between the chords, so it stands radially. With `curved` glass there is no kink: every post stands square to the tangent at its place, at a smooth junction too. A post at a corner is turned to the bisector as before.

**Where flat panes meet a turned post.** Two flat panes meet at an angle θ (the angle of a bay: bay length over radius, in radians; 1.2 m on 6 m is 0.2 rad, 11.5°). Each pane's side edge is cut at θ/2 so the two panes meet along the post's axis with no overlap and no gap; the transom ends are cut the same way and run to the post axis (the transoms of two neighbouring bays are two members meeting at the post, not one bent member). A post with a flat face and a pressure plate (a straight cap) works while the glass seats on its face within the gasket's tolerance: from about θ = 15° per bay the two panes no longer sit flat on one post face. The grid reports `bay_angle` for every arc run, and the stick warns where it is above `max_bay_angle` (default 15°, an input) and says to use a smaller module, a larger radius or `curved` glass. The object may also supply a post profile that fits (a round or hexagonal post).

### 3. What an object does with it

In a `flat` wall the library object places a flat pane in every cell (as today) and a transom between each pair of posts. The object is not unchanged: the side edges of the panes and the ends of the transoms are cut to half the bay angle (§2), and the posts take the turn from their segment's `normal`; the cut is read from the new fields `bay_angle` and `normal`, so every object that places members over the grid gets it from the same fields. In a `curved` wall a cell with `curved: true` is given a curved glass object (a new `glass-panel-curved`, a band of the glass thickness along the arc, extruded over the height) and the transoms are swept along their arc (`sweep` along a curve value, proposal 0012). Hosted by the same rule as today: the object that goes in a cell reads the cell's fields.

### 4. Plan, section, IFC, quantities

- **Plan.** The posts are drawn turned to the arc; in `flat` the panes are straight lines between posts; in `curved` the glass is a true arc.
- **Section** through a bay shows the same as a straight wall; a section along the arc cuts the transoms.
- **IFC.** Flat panes and posts are `IfcExtrudedAreaSolid`s as today, each placed at its own angle. Curved glass is an extrusion of an arc band (an `IfcIndexedPolyCurve` with an arc, as walls on arcs already are); a curved transom is its profile swept round the vertical axis of the arc, written as an `IfcRevolvedAreaSolid` (exact in IFC4 and IFC 4X3, no approximation); curved glass is written the same way (a revolved rectangle). No B-rep fallback is needed.
- **Quantities.** Glazed area, member lengths and volumes are exact (arc length, Pappus for the swept profile); the report names `arc_length` and the number of bays.

### 5. Holes and hosted doors

First version: `holes` (proposal 0029) and hosted doors and windows (proposal 0059) are refused on an arc run, naming the run, as 0059 §2 already does for curved runs. They stay allowed on the straight runs of the same baseline. Second stage: in `flat` mode a hole or a door wholly inside one bay (one pane) is allowed; its outline is drawn in the developed `u`, measured from the start of that bay, and the pane is cut to it as today. A hole that crosses a post stays refused.

### 6. Corners between an arc and a straight run

Smooth junctions (tangent) are described above. A junction that is not tangent is a corner: the corner line and corner post as for two straight runs, the post turned to the bisector of the tangent directions, the border members mitred as today.

## Drawbacks

- The `flat` pane gives a polygon in plan and a `curved` one needs a curved-glass object: two paths to test. The default (`flat`) is the one made in practice, so `curved` can follow later.
- The developed module is not the chord: drawings that dimension the posts by chord need `chord` from the cell.

## Alternatives considered

- **Draw the arc as short straight runs yourself.** What the architect can do today. Bays come uneven, a corner post stands at each vertex, and the radius is lost in IFC.
- **Only curved glass.** Rarely wanted for a stick wall; costly glass. Kept as a setting, not the default.
- **Module measured on the chord.** The bays on an arc would not add up to the arc and the last bay would be uneven; arc length matches the developed length used by holes.

## Conformance tests

New `grid` cases (conformance/feel and objects): the quarter arc above, 8 bays of 1.1781 m with `module` 1.2 and distribution to fit (or 7 plus remainder, as the layout rules say), `chord` and `sagitta` per bay checked against 2R sin(θ/2) and R(1 − cos(θ/2)); smooth line-to-arc junction (no corner line, post turned by a quarter of the bay angle, and square to the tangent in `curved` mode; two arcs of opposite centres meeting smoothly), a bay angle of 11.5° (6 m, 1.2 m) with no warning and one of 20° with a warning; a corner between an arc and a line at 90° (corner line, mitre); an arc over 180° refused; `curved` mode (one transom arc, `curved: true`, area = arc length × height); holes on an arc run refused. Library: `curtain-wall-stick` with an arc baseline builds, audits (no shared space between pane and post), volume of glass and members within 1e-6 of the hand calculation, IFC read by IfcOpenShell (OpenCascade) at the same volumes.

## Open questions

1. Should the first version include `curved` at all, or only `flat`? Recommendation: the grid and `flat` first (what is built in practice), `curved` second.
2. Closed baselines (a full circle, a stadium): left to a later proposal; for now two half arcs.
3. A leaning arc surface (a cone): refused here; a later proposal.
