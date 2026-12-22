---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/library#249"
spec_version: "0.2"
---

# 0028. An empty cell in a grid

## Summary

Adds one edit to the instance `overrides` of proposal 0001: `{cell: "<id>", component: null}`. It means "nothing in this cell". The cell stays in the grid, its frame members stay, and no panel or other component is placed in it. This is the first of the four points of library#249; the other three (holes of any size, supports behind the panels, a grid inside one cell) are left to later proposals.

## Motivation

In 0001 §5 every cell gets a component: the one its class names, or the one an override gives it. There is no way to say "no component here". A designer who wants a gap, a door made by another object, or an opening of whole cells has to put some panel in the cell and hide it. Library#249 asks for this for `curtain-wall-stick`, and the maintainer review of that issue named it as the smallest useful first step.

Example used below: a straight wall of 6 m with `module` 1.5 m, `storey_height` 3.3 m and `spandrel_height` 0.9 m, one storey. The grid has 4 columns (0 to 3) and 2 rows: row 0 is the spandrel zone (0 to 0.9 m) and row 1 is the vision zone (0.9 to 3.3 m). The lines are at u = 0, 1.5, 3, 4.5, 6 m and v = 0, 0.9, 3.3 m.

## Design

All lengths are metres (decision 0005).

### 1. The edit

In 0001 §5, the edit `{cell: "<id>", component: <object id>, values: {…}}` accepts `component: null`. The edit then means:

- the cell is **empty**: the recipe places no component for it;
- the cell keeps its place in the grid. `cells` still lists it with the same id, `outline`, `width`, `height`, `cls` and segments, and a new field `empty` is `true` (it is `false` for every other cell);
- segments around the cell are not changed. Its members stay, also on the border of the surface, so an empty cell on the edge is an opening in the frame, not a missing frame;
- `values` is not allowed with `component: null` (nothing to give values to). The edit is invalid.

Only a `cell` can be empty. `{segment: "<id>", component: null}` is invalid in this proposal (see open question 1).

### 2. How recipes use it

`for_each` over `g.cells` must skip empty cells. The spec gives the FEEL expression `not(c.empty)` for this, and the grid helper `cells_with_component(g)` (the cells that are not empty) as a shorthand. A recipe that does not skip them is not wrong for the engine: the engine does not place anything for an empty cell on its own, and `instance` with a null component places nothing.

### 3. Order and merged cells

- Edits apply in list order, as in 0001. A later edit on the same cell replaces an earlier one, so `component: null` followed by `component: "door"` gives a door, and the reverse gives an empty cell.
- A `remove` that merges cells (0001 §5) is applied before cell edits. The merged cell has the id of the lower-left of the two cells. A cell edit is read against the merged cells: an edit on the merged id applies; an edit on the id of the cell that disappeared is unused and returned in `unused_overrides`.
- An edit on an id that does not exist is kept and returned in `unused_overrides`, as in 0001.

### 4. Reports

An empty cell reports no panel values. Derived values that count panels, such as the glazed area, leave it out. The area of the cell itself is not a panel area.

## Drawbacks

- A cell id follows the line numbers of the layout. If the module changes, the empty cell may move to a different place, as library#249 says. This proposal keeps ids as they are (0001 already accepts this) and leaves a place in metres to a later proposal (open question 2).
- A recipe written before this proposal that does not skip empty cells still works, but a reader may expect a panel. The flag `empty` makes the reason visible.

## Alternatives considered

- **A `hole` or `skip` class on the cell.** The class changes which component is chosen, but the user would need a class map with an entry for "nothing". An explicit `null` says it directly.
- **Removing the cell from `cells`.** Then other cells keep their ids but a later edit cannot give the cell a door again, and counts of rows and columns break. Keeping the cell and marking it is safer.
- **Doing all four points of library#249 in one proposal.** Holes of any shape and a grid inside a cell change how cells are cut; empty cells do not. One concern per proposal.

## Conformance tests

All values come from the grid geometry of the example above. No norm value is used.

1. **One empty cell.** The example with `overrides: [{cell: "c1.1", component: null}]`. Expected: `cells` has 8 entries; `c1.1` has `empty: true`, `outline` with corners at (1.5, 0.9), (3, 0.9), (3, 3.3), (1.5, 3.3), `width` 1.5, `height` 2.4 and area 3.6; the other 7 cells have `empty: false`. `segments` has 22 entries (10 vertical: 5 lines × 2 rows; 12 horizontal: 3 lines × 4 columns), all still present. A recipe that places one panel per non-empty cell places 7 panels and 22 frame members. `unused_overrides` is empty.
2. **An empty cell on the border.** `[{cell: "c0.1", component: null}]`. Expected: 7 panels; the 22 segments, including the border segments on u = 0 and v = 3.3 around `c0.1`, are all placed.
3. **An empty cell and a door.** `[{cell: "c2.0", component: null}, {cell: "c2.0", component: "door"}]`: the second edit wins, 8 components are placed and `c2.0.empty` is `false`. With the two edits in the other order, `c2.0` is empty and 7 components are placed.
4. **A merged cell.** `[{remove: "h1.1"}, {cell: "c1.0", component: null}]`. The transom `h1.1` is at v = 0.9 m in column 1. Removing it merges `c1.0` (0 to 0.9) and `c1.1` (0.9 to 3.3) into `c1.0` with height 3.3 and width 1.5. Expected: 7 cells, `c1.0` empty, 6 panels, 21 segments.
5. **An id that does not exist.** `[{cell: "c9.9", component: null}]`: all 8 cells have `empty: false`, 8 panels are placed, and `unused_overrides` has the one edit.
6. **A stale id after a merge.** `[{remove: "h1.1"}, {cell: "c1.1", component: null}]`: `c1.1` no longer exists after the merge. Expected: `c1.0` is not empty, and the edit is in `unused_overrides`.
7. **Invalid edits.** `{cell: "c1.1", component: null, values: {…}}` and `{segment: "v1.0", component: null}` are in `unused_overrides` and change nothing.
8. **Order independence of the list of cells.** The list `cells` is the same, in the same order, with and without an empty cell.

## Implementation notes (stage 2)

- The helper `cells_with_component(g)` is built in (open question 3): the FEEL subset has no list filter, so `not(c.empty)` alone cannot be used in `items`. The fixture `examples/grid/stick-wall` now places its panels over `cells_with_component(g)`.
- `instance` with a null component places nothing.
- Open questions 1 and 2 stay open; a segment cannot be empty and there is no edit by place.
- In the conformance cases the "door" of case 3 is the fixture's panel object (`opo-format.org/examples/grid/panel`): any object id works, the case counts components.

## Open questions

1. Should a segment also be allowed to be empty (a missing member without merging the two cells)? 0001 §5 already has `remove` for the case where the cells should merge. It may be better to leave this out.
2. Should an edit be addressable by a place in metres (for example `{at: {u: 2.1, v: 1.0}, component: null}`, meaning the cell that contains this point) so that it stays in place when the module changes? It would help library#249 point 2 but needs a rule for a point on a grid line.
3. Is `cells_with_component(g)` needed, or is `not(c.empty)` enough?
