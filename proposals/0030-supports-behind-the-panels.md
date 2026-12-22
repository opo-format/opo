---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/library#249"
spec_version: "0.2"
---

# 0030. Supports behind the panels

## Summary

Adds an optional `supports` argument to the grid of proposal 0001: a list of rules for upright or level members that sit behind the surface and do not follow the grid lines. Each rule gives a direction, a layout (a number of bays or a distance), an offset along the surface, an offset across it (behind the panels) and a turn of the profile. The grid returns the members in a new list `supports`. This is point 3 of library#249.

## Motivation

A curtain wall often has a second layer behind the glazing: steel uprights or horizontal rails that carry the panels or the wind load, at their own spacing, set back from the surface and turned so that the deep side of the profile faces the right way. 0001 places members only on the lines of the grid (`segments`), at the surface. A designer who wants a support every 1.2 m behind a 1.5 m module has no input for it (library#249 point 3).

Example used below: a straight wall of 6 m, height 3.3 m (`base` 0, `top` 3.3), baseline from (0, 0) to (6, 0) in plan. The front (the normal) is the right of the baseline direction, so it points to −y; behind the panels is +y. u runs along the baseline, v up.

## Design

All lengths are metres, angles degrees (decision 0005).

### 1. The argument

`grid(surface, u, v, …, supports)`, where `supports` is a list of rules:

| Field | Meaning |
|---|---|
| `direction` | `"upright"` (a member along v, placed at positions in u) or `"level"` (a member along u, placed at positions in v). |
| `layout` | The arguments of a `layout` (0001 §1): `pattern`, `distribution`, … Applied along u for `upright` and up v for `level`. |
| `ends` | `true` or `false` (default `false`). Whether a member is placed on the two end lines (`border`) of the layout. Lines of class `division` and `break` are always used. |
| `offset_along` | Metres, default 0. The positions of the layout are moved by this amount in the direction of the layout (+u or +v). A member that falls outside the run (below 0 or above its length) is not made. |
| `offset_across` | Metres, default 0. The distance of the member's path behind the surface plane, towards −normal. Negative puts it in front. |
| `turn` | Degrees, default 0. The turn of the profile about the member's own axis. |
| `cls` | Class name, default `"support"`. |

A rule is invalid if `direction` is neither value, if the layout is invalid, or if `turn` is not a number. An invalid rule is returned in `unused_supports` and places nothing.

### 2. Where the members are

- **Runs.** As in 0001 §2, each straight run of the baseline is laid out on its own: for `upright`, the layout restarts on every run, with the run's length as `length`; baseline vertices are not used as supports (the corner lines are in `segments`). For `level` the layout runs up v over the height of the surface, and one member is made in each run.
- **Path.** An `upright` member in a run at distance *p* from the start of the run (after `offset_along`) goes from `base` to `top` at that point. A `level` member at height *h* goes from the start to the end of the run. Both are then moved by `offset_across` towards −normal. A surface with `lean` (0014) moves them along the leaning plane; this proposal does not otherwise depend on 0014.
- **Turn.** The profile has a depth axis, at `turn` 0 along the normal, pointing to the front. A positive `turn` rotates it about the member's direction (from start to end), by the right-hand rule. The member reports `depth_axis`, the resulting unit vector.

### 3. Result

`g.supports` is a list of `{id, rule, direction, index, run, at, path, normal, offset_across, turn, depth_axis, length, cls, component, values}`:

- `id` is `"s{rule}.{index}"`: the rule's position in the list (from 0) and the member's number in it (from 0, in order of position; across runs the numbers run on).
- `at` is the position in u or v after `offset_along`, from the start of its run (for `level`, a height).
- `path` is the 3D line from start to end; `length` its length.
- `component` and `values` are null unless an override gives them (see §4).

The members are placed with `for_each` and `instance` over `g.supports`, as for segments. The component is a class map entry for the member's `cls`; it uses the `frame` interface of 0001 §3 (`path`, `normal`, `trim_start`, `trim_end`), with the new inputs `turn` and `depth_axis`. `trim_start` and `trim_end` are 0: a support is not joined to the frame members, and runs to the ends of its run. Cutting supports where the surface has an opening is decided in §5.

### 4. Edits

The instance `overrides` of 0001 §5 may address a support by its id: `{support: "s0.2", component: …, values: …}` changes its object or values, and `{support: "s0.2", component: null}` removes it (the `null` of 0028, here for a support). The edit `remove` is not used for supports.

### 5. Openings (decided 2026-12-22)

Supports stop at openings, like frame members (open question 2, answered by the maintainer). Each support gets `runs` as a segment does in 0029 §2: the parts not covered by a hole, each `{start, end, path, length, from, to, trim_start, trim_end}`, trims 0. `from` and `to` are heights for an `upright` member and distances along the baseline for a `level` one. The support is read against the holes on its line in the surface, whatever its `offset_across`; the edge of a hole is not open. A support the opening does not touch has one run; one wholly open has none and stays in `supports`. The helper `support_runs(g)` lists every run of every support, with `part` its position. Grids without holes or without supports are unchanged. Conformance cases 11 to 13 below.

## Drawbacks

- A support is not a node of the grid: the cells do not know it. A panel does not see it. Reports that count members by class need to add `supports`.
- Supports behind the panels are a second set of members, not tied to the frame. Brackets and fixings between them are not made.
- The ids of supports follow positions, so a changed layout renumbers them, as the grid ids do (0028 Drawbacks).

## Alternatives considered

- **Put the supports into `segments` with a class.** They are not on grid lines; they would need nodes and cells of their own. A separate list is simpler.
- **Make supports ordinary `for_each` with `layout`.** Possible today in a recipe, but each object would repeat the runs, the offsets and the turn, and two objects would round differently (0001 §1 gives the same argument for `layout`).
- **An input with a place in metres, one member at a time.** Easy, but a designer wants a rule (every 1.2 m), not a list.

## Conformance tests

All values come from the geometry of the example above. No norm value is used. Points are (x, y, z) in metres.

1. **Uprights every 1.2 m or less.** One rule: `{direction: "upright", layout: {pattern: [{size: 1.2}], distribution: "max_spacing"}}`. The fewest equal bays ≤ 1.2 over 6 m are 5 bays of 1.2 m: lines at 0, 1.2, 2.4, 3.6, 4.8, 6. `ends` false: 4 members `s0.0` to `s0.3` at at = 1.2, 2.4, 3.6, 4.8, each from (at, 0, 0) to (at, 0, 3.3), length 3.3. `turn` 0, `depth_axis` (0, −1, 0). `unused_supports` empty.
2. **With the ends.** Case 1 with `ends: true`: 6 members `s0.0` to `s0.5` at 0, 1.2, 2.4, 3.6, 4.8, 6.
3. **Behind the surface.** Case 1 with `offset_across: 0.12`: `s0.0` goes from (1.2, 0.12, 0) to (1.2, 0.12, 3.3), the other three likewise at y = 0.12. A negative `offset_across: −0.05` gives y = −0.05 (in front).
4. **Shifted along.** Case 1 with `offset_along: 0.1`: positions 1.3, 2.5, 3.7, 4.9: 4 members. With `offset_along: 1.3`: 2.5, 3.7, 4.9 and 6.1; 6.1 is above 6 and is not made, so 3 members `s0.0` to `s0.2` at 2.5, 3.7, 4.9. With `offset_along: -1.3`: -0.1, 1.1, 2.3, 3.5; -0.1 is below 0 and is not made, so 3 members at 1.1, 2.3, 3.5.
5. **Turn.** Case 1 with `turn: 90`: `depth_axis` of an upright (direction (0, 0, 1)): the normal (0, −1, 0) turned 90° counter-clockwise about +z (right-hand rule) is (1, 0, 0). `turn: −90` gives (−1, 0, 0). `turn: 360` gives (0, −1, 0) again (within 1e-9).
6. **Level members.** `{direction: "level", layout: {pattern: [{size: 3}], distribution: "count"}}`: 3 bays of 1.1 m over 3.3 m: lines at 1.1 and 2.2 (ends not used): 2 members `s0.0`, `s0.1` from (0, 0, 1.1) to (6, 0, 1.1) and from (0, 0, 2.2) to (6, 0, 2.2), each of length 6. With `turn: 90`, `depth_axis`: the normal (0, −1, 0) turned about +x (the member's direction): (0, 0, −1).
7. **Two rules.** Cases 1 and 6 in one list: 6 members: `s0.0`–`s0.3` and `s1.0`–`s1.1`; `rule` 0 and 1.
8. **Two runs.** A baseline (0, 0) → (6, 0) → (6, 3), height 3.3, and case 1's rule. Run 1 (6 m) gives 4 members. Run 2 (3 m): the fewest equal bays ≤ 1.2 are 3 bays of 1.0: lines at 1 and 2: 2 members, from (6, 1, 0) to (6, 1, 3.3) and from (6, 2, 0) to (6, 2, 3.3). Numbers run on: `s0.4` and `s0.5`; `run` is 0 for the first four and 1 for the other two. Total 6 members; `at` of the last is 2.0 (from the start of run 2).
9. **Invalid rules.** `{direction: "diagonal", …}` and a rule whose `layout` has `distribution: "best_division"` with no flexible entry are in `unused_supports`, and place nothing.
10. **Edits.** Case 1 with `overrides: [{support: "s0.1", component: null}, {support: "s0.9", component: null}]`: `s0.1` is removed (3 members placed), and the edit for `s0.9` is in `unused_overrides`.

11. **Cut at a door.** Case 1 with a hole `[2, 0] [3, 0] [3, 2.1] [2, 2.1]`: `s0.1` (at 2.4) has one run from height 2.1 to 3.3, path (2.4, 0, 2.1) to (2.4, 0, 3.3), length 1.2; the others have one run of 3.3. A hole `[2.4, 0] [3, 0] [3, 2.1] [2.4, 2.1]` leaves `s0.1` whole (it lies on the edge).
12. **Wholly open and split.** A hole from height −0.5 to 3.8 over u 2 to 3: `s0.1` has no runs and stays in `supports`. A hole `[2.2, 1] [2.6, 1] [2.6, 2] [2.2, 2]`: `s0.1` has two runs, 0 to 1.0 and 2.0 to 3.3.
13. **Level and second run.** A level rule (case 6) with the door of case 11: `s0.0` (at 1.1) has two runs, from u 0 to 2 and 3 to 6; `s0.1` (at 2.2) is whole. Two runs of the baseline (case 8) with a hole at u 6.5 to 7.5, height 0 to 2: `s0.4` has one run from height 2.0 to 3.3.

## Implementation notes (stage 2)

- Open question 2 is **not decided**: in this build supports run to the ends of their run and are not cut or dropped at an opening. It is open for the maintainer.
- `{support: id, component: null}` removes the member from `g.supports`; the ids of the others do not change (unlike an empty cell, which stays in `cells`).
- The new slot type `supports` (a list of rules) lets an object take its rules as an input; the grid argument `supports` is any expression that gives the list.
- `level` members are numbered run by run (all heights of run 0, then run 1).
- A `turn`, `offset_along` or `offset_across` that is not a number, or `ends` that is not true or false, or `cls` that is not text, makes the rule invalid.
- Surfaces given as a `face` use the bounding rectangle of the face for the extent of the supports.

## Open questions

1. Should the profile come from the component only (`frame` interface, as here), or should a rule also name a profile directly?
2. ~~Should supports be cut or dropped at an opening of 0029 as the members of the grid are?~~ Resolved: cut (§5).
3. Should a rule be allowed to say `from` and `to` (a part of the wall) or `within` (storeys), so that supports run storey by storey with a break at each slab?
4. Is `ends` needed, or are `positions` and an offset enough?
