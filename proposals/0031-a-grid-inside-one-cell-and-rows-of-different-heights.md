---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/library#249"
spec_version: "0.2"
---

# 0031. A grid inside one cell, and rows of different heights

## Summary

Two additions to the grid of proposal 0001, both about a grid that is not the same everywhere. (1) An edit `{cell: "<id>", grid: {u, v, …}}` in `overrides` lays a grid of its own inside one cell: glazing bars in one panel, with the frame of the cell unchanged. (2) `layout` gets a `sections` argument: a list of parts of the length, each with its own pattern, so one wall can have rows of different heights. This is point 4 of library#249.

## Motivation

`overrides` (0001 §5) changes the panel of a cell, not its frame: a cell cannot be divided into smaller cells. A designer who wants a window-like division inside one cell, or a bar across a tall panel, makes a second object. And `layout` repeats one pattern in every interval of `within`, so a wall whose first storey has a spandrel of 0.9 m and a vision zone of 2.4 m, and whose upper part has other rows, needs one object for each row (library#249: Curva Lite does this today).

The smallest row height of `curtain-wall-stick` today is its `storey_height` minimum of 2.4 m. That is a limit set in the object (library), not in the spec: `layout` already accepts any sizes. This proposal only gives the grid a way to use different patterns in one wall.

Example used below: a straight wall of 6 m, `module` 1.5 m, `storey_height` 3.3 m, `spandrel_height` 0.9 m, one storey, as in 0028: lines at u = 0, 1.5, 3, 4.5, 6 and v = 0, 0.9, 3.3; 8 cells and 22 segments.

## Design

All lengths are metres (decision 0005).

### 1. A grid inside one cell

The edit `{cell: "<id>", grid: {u, v, [classes]}}` is added to the edits of 0001 §5. `u` and `v` are the arguments of a `layout` (0001 §1). `u` runs over the width of the cell, `v` over its height, in the frame of the cell, with the origin at its lower left corner. A `positions` layout is therefore in metres from the lower left corner of the cell.

- The sub-grid has the lines of the cell as its border: those are the segments of the main grid, and are not made again.
- **Cells.** The cell stays in `cells` with `subdivided: true` and `parts`, the ids of its sub-cells. It places no component of its own. Sub-cells have the id `"{cell}/c{column}.{row}"`, the same fields as any cell (0001 §2) and `parent` set to the id of the cell. A sub-cell may be given a component, a class or `component: null` (0028) by an edit with its full id.
- **Segments.** Only the inner lines of the sub-grid are new segments: ids `"{cell}/h{j}.{column}"` and `"{cell}/v{i}.{row}"` as in 0001 §2, `parent` set to the id of the cell, `line_cls` `"division"`, `cls` `"bar"` unless `classes` says otherwise. They join with `u_continuous` as the grid does, and are trimmed to the frame members of the cell by their `trim_start` and `trim_end`, from the face widths of the members they meet (0001 §3).
- `panel_outline` of a sub-cell is its outline inset by half the face widths of the members around it, as in 0001 §3.
- A sub-cell cannot be subdivided again in this proposal (open question 2). A `grid` edit on a sub-cell, on an empty cell (0028) or on a cell that is `subdivided` already is invalid.
- A cell edit with both `grid` and `component` is invalid.
- Edits are read in list order; the `remove` edits of 0001 §5 are applied first, so a sub-grid is laid over a merged cell. A later `grid` edit on the same cell replaces an earlier one. An edit `{cell: id, component: …}` after a `grid` edit on the same cell removes the sub-grid (the last edit wins), as in 0028 §3.
- An id that does not exist, and invalid edits, are kept and returned in `unused_overrides`.

`for_each` over `g.cells` must skip a cell that is `subdivided`: the expression is `not(c.empty) and not(c.subdivided)`. The grid helper `cells_with_component(g)` of 0028 (if accepted) also leaves out subdivided cells.

### 2. `layout` with sections

```
layout(length, …, sections: [{length, pattern, distribution, …}, …])
```

`sections` replaces `pattern` and `distribution` (they must not be given with it). Each section is a list entry with its own `length` and the arguments of a layout (`pattern`, `distribution`, `origin`, `infill`, `end_with`). The sections run in order from 0, and each is laid out on its own as if it were the whole length; the lines and bays are joined, and their indices run on, as with `within` (0001 §1). The line at the join of two sections has class `"break"`.

- The lengths of the sections must add up to `length` within 1e-9, and each must be > 0. Otherwise the layout is invalid and a check fails.
- `within` is not allowed together with `sections` (open question 3).
- `grid` takes `sections` in `u` or in `v` like any layout argument. In `v` it gives rows of different heights: a spandrel of one height in one part of the wall and another in another part.

## Drawbacks

- A cell that is `subdivided` is in two places in the results: itself and its parts. Recipes must skip it, as they skip empty cells.
- A sub-grid cannot have a frame of its own other than through its `bar` class.
- `sections` repeats what `positions` can do with explicit lines. It is more readable, and keeps the class of each bay.

## Alternatives considered

- **Nested grid with its own surface** (`grid` inside a component). Heavier: needs a surface input and its own ids for every nested object, and would leave out the edits by id. The edit keeps the grid in one place.
- **Row heights as an object parameter only.** The object would have to build the `positions` itself; two objects would do it differently. `sections` is one rule in the spec.
- **Remove the minimum storey height of the object.** This is a library change, not a spec change; it is not a reason to keep rows from changing height in one wall. Noted on library#249.

## Conformance tests

All values come from the geometry of the example above. No norm value is used.

1. **Two by two in one cell.** `overrides: [{cell: "c1.1", grid: {u: {pattern: [{size: 2}], distribution: "count"}, v: {pattern: [1.5], distribution: "positions"}}}]`. `c1.1` is u 1.5 to 3 and v 0.9 to 3.3: width 1.5, height 2.4. `u`: 2 bays of 0.75. `v`: one line at 1.5 m from the bottom of the cell. Expected:
   - `cells` has 8 + 4 = 12 entries. `c1.1` has `subdivided: true`, `parts: ["c1.1/c0.0", "c1.1/c1.0", "c1.1/c0.1", "c1.1/c1.1"]`. The sub-cells have `parent: "c1.1"`: `c1.1/c0.0` and `c1.1/c1.0` have width 0.75, height 1.5 (row 0, v 0.9 to 2.4); `c1.1/c0.1` and `c1.1/c1.1` have width 0.75, height 0.9 (row 1, v 2.4 to 3.3). Areas 1.125 and 0.675; sum 2 x 1.125 + 2 x 0.675 = 3.6, the area of `c1.1`.
   - `segments` has 22 + 4 = 26 entries. The four new ones: `c1.1/v1.0` (u = 2.25, v 0.9 to 2.4, length 1.5), `c1.1/v1.1` (u = 2.25, v 2.4 to 3.3, length 0.9), `c1.1/h1.0` (v = 2.4, u 1.5 to 2.25, length 0.75), `c1.1/h1.1` (v = 2.4, u 2.25 to 3, length 0.75). Their `cls` is `"bar"`. The 22 main segments are unchanged.
   - A recipe that places one panel per cell that is neither empty nor subdivided places 7 + 4 = 11 panels. Frame members: 26.
   - `unused_overrides` is empty.
2. **One sub-cell empty.** Case 1 and `{cell: "c1.1/c0.1", component: null}`. Expected: 11 − 1 = 10 panels; `c1.1/c0.1.empty` is `true`; the 26 segments are all still placed.
3. **A sub-grid over a merged cell.** `[{remove: "h1.1"}, {cell: "c1.0", grid: {u: {pattern: [{size: 3}], distribution: "count"}, v: {pattern: [{size: 1}], distribution: "count"}}}]`. Removing the transom `h1.1` (v = 0.9, column 1) merges `c1.0` and `c1.1` into `c1.0`: width 1.5, height 3.3 (the merged cell has the id of the lower-left one). The sub-grid has 3 columns of 0.5 and 1 row (v is one bay), so 3 sub-cells `c1.0/c0.0`, `c1.0/c1.0`, `c1.0/c2.0`, each 0.5 x 3.3, area 1.65. Inner segments: 2 vertical lines (u = 2.0 and 2.5), each one piece of 3.3 m: `c1.0/v1.0`, `c1.0/v2.0`. Cells listed: 7 + 3 = 10. Segments: 21 + 2 = 23. Panels placed: 6 + 3 = 9.
4. **Invalid sub-grids.** `{cell: "c1.1", grid: {…}, component: "door"}`; a `grid` edit on `c1.1/c0.0` when `c1.1` is already subdivided; a `grid` edit on `c9.9`. All are in `unused_overrides`; the 8 cells and 22 segments do not change.
5. **A later component edit wins.** `[{cell: "c1.1", grid: {…}}, {cell: "c1.1", component: "door"}]`: no sub-grid; `c1.1` has `subdivided: false` and a door; 8 components. In the other order: the sub-grid, and 11 components.
6. **Rows of different heights.** A surface of height 5.7 m (`base` 0, `top` 5.7) and `v: {sections: [{length: 3.3, pattern: [{size: 0.9, cls: "spandrel"}, {size: 2.4, cls: "vision"}], distribution: "fixed"}, {length: 2.4, pattern: [{size: 0.9, cls: "spandrel"}, {size: 1.5, cls: "vision"}], distribution: "fixed"}]}`. 3.3 + 2.4 = 5.7. Expected lines at v = 0, 0.9, 3.3, 4.2, 5.7: classes `border`, `division`, `break`, `division`, `border`. Four rows: 0.9 (spandrel), 2.4 (vision), 0.9 (spandrel), 1.5 (vision); indices 0 to 3. With `u` as in the example (4 columns): 16 cells, 40 segments (20 horizontal, 5 lines x 4 columns; 20 vertical, 5 lines x 4 rows).
7. **Sections that do not add up.** Lengths 3.3 and 2.0 over 5.7: invalid, a check fails. A section of length 0 or negative: invalid. `sections` together with `pattern` or `within`: invalid.
8. **One section equals no sections.** `sections: [{length: 3.3, pattern: [{size: 0.9, cls: "spandrel"}, {size: 2.4, cls: "vision"}], distribution: "fixed"}]` over 3.3 m gives the same lines and bays as the same `pattern` and `distribution` without `sections`: lines 0, 0.9, 3.3.

## Implementation notes (stage 2)

- Order in the results: sub-cells and inner segments come after all the main cells and segments, so existing ids and positions do not move. The conformance cases read them by position.
- A cell has `subdivided`, `parts` and `parent` always; a segment has `parent` only if it is an inner segment of a sub-grid.
- `classes` in a `grid` edit is a context of two class names, `segment` and `cell` (the proposal said "unless `classes` says otherwise" without a form). The FEEL class rules of 0001 §2 are not used in an edit.
- A `grid` edit on a cell that already has a sub-grid replaces it (the proposal says both "replaces" and "invalid"; the invalid case is a sub-cell). A `values` edit with `grid` is invalid, like `values` with `component: null`.
- A `grid` edit on a polygon surface (proposal 0014) is invalid in this stage.
- `line_cls` of an inner segment is always `"division"`.
- Open questions 1 to 4 stay open.
- Conformance: case 6 to 8 are `layout` cases in `feel/cases.json`; the cell cases are in `objects/grid-subgrid.json`. Case 6 on a whole wall (16 cells, 40 segments) is tested in opo-rs, since the fixture has a fixed `v`.

## Open questions

1. The default class `"bar"` for sub-grid segments: is it better to use `"mullion"` and `"transom"` so existing class maps work, or does a bar nearly always need its own profile?
2. Should a sub-cell be allowed to have its own sub-grid (nesting)? The ids already allow it (`c1.1/c0.1/c0.0`).
3. Should `sections` and `within` work together (sections inside storeys)?
4. This proposal has two parts that could be separate. A grid inside a cell changes the cell list; sections change `layout` only. Split into two proposals if the maintainer prefers.
