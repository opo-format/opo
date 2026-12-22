# 4. Anatomy of an `.opo` file

## 4.1 Identity
Name, unique ID, object version, author, licence, OPO spec version, description, tags, preview image.

## 4.2 Parameters
Typed values: length, angle, number, integer, boolean, choice (enum), text, material slot, colour, and two structured types:
- `layers` — an ordered build-up, each entry `{material, thickness, function, core}` (walls, slabs, roofs, coverings). A wall or slab *type* is a set of layers.
- `property_set` — one IFC property set with its properties (name, IFC measure type, enumeration values). Values are data entered by the user or set by a `value` formula; they are written to IFC unchanged. Class templates generate one per applicable IFC property set; sets that apply to many classes are marked `optional`.
Each has: unit, default, limits (min/max/step or allowed list), UI label and group, visibility conditions.

**Units.** Values are always *stored* in IFCX's default units: lengths in **metres**, angles in degrees (IFCX alpha still lists radians vs degrees as undecided; OPO follows whatever IFCX settles on). Applications *display* and accept any unit (mm, m, ft-in…). Stored numbers are full double precision and never rounded on save (1/16" = 0.0015875 m must round-trip exactly). Limits and steps may be given per unit system (e.g. step 10 mm metric, ½" imperial), so sliders and snapping feel native in both.

## 4.3 Input slots
Drawn geometry the object is built from. Examples:
- Window/door: `outline` (closed flat profile in the object's plane), default = rectangle from width × height
- Stair: `walkline` (flat curve) with segments marked flight/landing and corners marked landing/winder
- Railing, fence: `path`
- Slab, roof: `boundary` + `holes`

Each slot declares: geometry type, plane, default, validity rules (closed, non-self-intersecting, min size, fits host).

**Slot types for drawn curves.** A drawn input that is a line, a loop or a path is a **curve value** (proposal 0012):

| Slot type | Value | Used for |
|---|---|---|
| `curve` | open curve in plan, or closed if the rule says so | walk lines, paths in plan |
| `curve3` | open curve in space (`[x, y, z]` points) | beam, member and railing paths |
| `curve_loop` | closed curve in plan | slab `boundary` |
| `curve_loop_list` | list of closed curves | slab `holes` |

A wall's `path` slot has the type `path` (proposal 0013): a curve of lines and arcs in plan that accepts every curve value above, and also the explicit form

```yaml
path:
  type: path
  closed: false
  segments:
    - { line: { start: [0, 0], end: [3, 0] } }
    - { arc:  { start: [3, 0], end: [7, 4], center: [3, 4], ccw: true } }
```

An `arc` is given by `start`, `end`, `center` and `ccw` (true: counter-clockwise). `start` and `end` must be the same distance from `center` to 1e-6 m. The arc is at most a full turn: an arc whose `start` equals its `end` is a full circle (a closed path of one arc). Each segment starts where the one before ends (to 1e-6 m), and a closed path ends where it starts. A point list stays a path of lines.

**Rounded corners** (proposal 0026). A `path` of straight lines may carry `corner_radius`: a number, which applies to every inner vertex, or a list with one number for each inner vertex (for a closed path, each vertex). The radius is in metres, 0 or more; the default is 0.

```yaml
path:
  type: path
  corner_radius: 1.0
  segments:
    - { line: { start: [0, 0], end: [5, 0] } }
    - { line: { start: [5, 0], end: [5, 5] } }
```

At a vertex with a radius *r* above 0 the engine cuts the corner by the arc of radius *r* that touches both lines (a fillet). The path the engine uses is then a path of lines and arcs as above, without a kink; the drawn vertices stay in the source. If the path turns by the angle φ at the vertex, the tangent points lie *r* · tan(φ / 2) from the vertex along each line (for *r* = 1 m at a right angle: 1 m). The tangent length at a vertex must not be more than half of either line that meets there, so that arcs do not overlap. If it is more, the engine uses the largest radius that fits, and says so, naming the vertex (a note on the wall). A vertex where the path runs straight on takes no arc; a vertex where it turns back on itself refuses a radius above 0. With a radius of 0 the corner is the mitred corner of any bend, the same result as the path without `corner_radius`. A `corner_radius` on a path that has arcs is refused. Faces and layers of the wall follow the arcs as in proposal 0013, with no line across the wall where an arc begins. Conformance: `joins/rounded-corners.json`.

**Where a hosted object is placed.** A hosted object is placed by `at`, a distance in metres along the path, from `from`: `start` (the default: the distance along the path as the engine uses it, proposal 0013), `end` (back from the end of the path), or `vertex` (a drawn vertex, the start of the path being vertex 0; `at` may be negative to place the object before the vertex). The distance from a vertex is measured on the drawn lines, from the point where they meet, not from the arc. An object on a straight part keeps its place in the world when the radius changes whenever the distance is measured from the end of the path or the vertex that lies on its side of the corner, or from the start while it lies before the first arc; the engine maps the distance on the drawn lines to the distance on the rounded path (a point between the two tangent points is mapped in proportion to the arc). An object that falls in an arc is placed by the chord rule of proposal 0013.

`polyline`, `polyline3`, `polygon` and `polygon_list` stay as aliases of `curve`, `curve3`, `curve_loop` and `curve_loop_list` that accept straight segments only: a value with an arc or a spline in a slot of an alias type is refused.

A **curve value** is a list of segments that join end to end. It is written as one of:

- a list of points, `[[0, 0], [6, 0], [6, 4]]`: straight lines between them (the shorthand every older object uses; a loop closes itself);
- a context `{start, segments, closed}`:

  ```yaml
  boundary:
    start: [0, 0]
    segments:
      - line: {to: [5, 0]}
      - arc:  {through: [5.707107, 0.292893], to: [6, 1]}   # a rounded corner
      - line: {to: [6, 4]}
      - line: {to: [0, 4]}
    closed: true
  ```

  | Segment | Fields | Meaning |
  |---|---|---|
  | `line` | `to` | straight line from the end of the previous segment |
  | `arc` | `through`, `to` | the circular arc from the previous end, through the given point, to `to`; less than a full turn |
  | `spline` | `controls`, [`weights`], [`degree`], `to` | a NURBS curve from the previous end, through the control polygon `start, controls…, to`; `degree` default 3; clamped uniform knots; `weights` has one entry per control (the two ends have weight 1), default 1 |

  `closed` defaults to what the slot says (true for a loop). A closed curve whose last segment does not end at `start` is closed by a straight line;
- a circle, `{circle: {centre: [x, y], radius: r}}`: a closed curve in plan, counter-clockwise from `[x + r, y]`.

An arc is given by a third point, not by a centre and angles, so that dragging a point never leaves it undefined; it works the same in 3D. Control points rather than fit points keep a spline exact, with no interpolation method to reproduce. All lengths are metres.

**Validity of curves** (checked on the true curves; an arc or spline is tested to 1e-5 m or better, and curves closer than 4e-5 m count as touching):
- an arc's `through` point must not lie on the line between its ends; a segment has length;
- a loop is closed, and no two of its segments touch except neighbours at their shared end (tangent touching included);
- a hole lies inside the boundary named by the slot's `inside` rule, and it is at least 1 mm from the boundary and from every other hole.

An application that refuses a value names the slot.
Applications edit slots in their own way (in Curva: double-click → sketch mode). The format only defines the slot.

**Driving vs driven:** an object may switch between parameters driving the input (rectangle mode) and the input driving read-only parameters (custom outline mode).

**Constraints:** sketch constraints (dimensions, parallel, tangent) are solved by the application. OPO stores only the resolved geometry and the slot's validity rules. Optional constraint hints may be added in a later version.

## 4.4 Rules
- **Derived values:** formulas from parameters and inputs (leaf width = width − 2 × frame; riser count = ceil(height ÷ max riser)).
- **Checks:** conditions with messages ("double leaf needs width ≥ 1200 mm").
- **Regional rule sets:** referenced, swappable sets of limits (stair riser/going, guard heights) per country or code. Rule sets and variants carry each market's standard sizes (a US door is 36"×80", not a converted 900×2100).
  - The object declares the rule sets it reads in `opo::rules.rulesets` (`id`, `default`, `note`, `fields`). Each regional rule set is its **own node** with `opo::ruleset` (`id`, `label`, `uri`, `source`, `note`, `values`), usually in a layer file (`layers/ruleset-iso-21542.ifcx`). The application picks at most one rule-set node per declared id; formulas read its values as `rules.<id>.<field>`, and `rules.<id>` is `null` when none is picked (decision 0020).

**Formula language: FEEL subset.** Formulas use FEEL (Friendly Enough Expression Language) from the OMG DMN standard: an open standard by a neutral body, readable by non-programmers, with several open implementations. OPO allows a listed subset only:
- numbers, strings, booleans, `null`, lists (`[x, y]` for points; FEEL indexes from 1, so `p[1]` is x, and `p[-1]` is the last item), contexts (`{width: 0.1, depth: 0.2}`) and context access (`host.thickness`); a path on a list maps over it (`layers.thickness` is the list of thicknesses)
- arithmetic, comparisons (`=`, `!=`, `<`, `<=`, `>`, `>=`), `and`/`or`/`not`, `if … then … else`
- `min`, `max`, `abs`, `round`, `ceiling`, `floor`, `sqrt`, `modulo`
- lists: `for x in list return expr`, ranges `1..n` (FEEL: a range runs downwards when the start is larger), `sum`, `count`, `sublist`, `append`, `concatenate`, `reverse`, `index_of`, `list_contains`, `flatten` (deep, as in FEEL)
- `null` propagates through arithmetic and comparisons; `and`/`or` use three-valued logic; `sum([])` is `null` (FEEL), so formulas append a 0 where a list may be empty
- numbers are IEEE 754 double precision (not FEEL's 34-digit decimals); `=` and `!=` treat numbers within 1e-9 of each other as equal, so formulas on lengths compare reliably; `<`, `<=`, `>` and `>=` use the same tolerance, so numbers that are equal are never also less or greater
- ranges (`1..n`) are only used as the source of a `for` loop, as in FEEL
- FEEL functions whose names contain spaces are spelled with underscores: `index_of`, `list_contains` (FEEL: `index of`, `list contains`)
- `round(n)` / `round(n, scale)` rounds half to even, like FEEL `decimal(n, scale)`; a value within 1e-9 of a half (after scaling) counts as a half, so `round(2.675, 2)` is 2.68 as with decimals, although the double 2.675 is slightly below it
- conformance cases: `conformance/feel/` in this repository (created with the prototype interpreter, since retired; opo-rs is the reference implementation)
- OPO additions: trigonometry in degrees (`sin`, `cos`, `tan`, `atan2`); unit helpers returning canonical values (`mm()`, `cm()`, `m()`, `inch()`, `ft()`, `deg()`); curve functions (below)

**Curve functions** (proposal 0012). They take a curve value (§4.3: a point list, a `{start, segments}` or a `{circle}` context) and work on the true curve:

| Function | Result |
|---|---|
| `area(loop)` | area inside a closed curve in plan, as a positive number (`null` for a curve that is not flat in plan). Holes are subtracted by the formula that uses it |
| `perimeter(loop)` | length of a closed curve (a curve given open is closed by a straight line to its start) |
| `length(curve)` | length along the curve |
| `point_at(curve, s)` | the point at length `s` from the start, as `[x, y]` or `[x, y, z]` like the curve; `s` is clamped to the ends |
| `divide(curve, n)` | `n + 1` points at equal length along the curve (`n` a whole number ≥ 1) |
| `sub_curve(curve, from, to)` | the part of `curve` between the lengths `from` and `to` from its start (`0 ≤ from < to ≤ length(curve)`), as a curve value of the same kind: lines stay lines, arcs stay arcs with the same centre and radius, the direction of travel is kept (proposal 0015). `null` for lengths out of range, or for a cut of a spline |
| `count_by_spacing(curve, max)` | the smallest number of equal bays no longer than `max` |
| `bounds(shape)` | the axis-aligned box around the true curves of `shape` (proposal 0016): a context `{min, max, size, centre}` of `[x, y]` points (`[x, y, z]` for 3D curves). `shape` is a curve value or a list of them; a shape with no curve gives `null` |
| `offset(shape, distance[, join])` | the outline moved `distance` metres square to itself (proposal 0016): a closed curve grows for a positive distance and shrinks for a negative one; an open curve moves to the left of its direction of travel for a positive one. `join` is `"mitre"` (default) or `"round"`. Gives a curve value, `[]` where nothing is left, a list for a list; `null` for a spline or a bad argument |

For an arc the area is that of the circular segment between chord and arc, r²(θ − sin θ)/2; the area of a spline is integrated to a relative 1e-9. A value that is not a valid curve gives `null`.

**`bounds` and `offset`** (proposal 0016). `bounds` finds the extremes on the curve itself: the end points of a line; the end points of an arc and the points at 0°, 90°, 180° and 270° that it passes through; for a spline the roots of the derivative of each coordinate, to 1e-9 m. The control polygon is not the box. For a list, the box of all of it. The box is in the coordinates of the slot or step, not turned to the outline. `offset` is exact: a line moves along its normal and stays a line; an arc moves to an arc about the same centre (radius *R* + *d* where the outline moves away from the centre, *R* − *d* towards it, as `band`), a circle likewise. Where two offset pieces meet at a corner they are cut to their intersection where they overlap (the inner side), and on the open side extended to their intersection (`"mitre"`) or joined by an arc of radius `|distance|` about the corner (`"round"`). A joint with the same tangent (a line running into an arc) stays smooth. An offset piece with no length or no radius left (an arc with *R* − *d* ≤ 0) vanishes; a shape with no area left gives an empty result (`[]`, and `area` of it is `null`), not an error. The offset of a spline is refused (`null`; in a recipe, an error naming the step): no exact geometry yet (decision 0029).

**An empty cell in a grid** (proposal 0028). An edit of the instance `overrides` of a grid (proposal 0001 §5), `{cell: "<id>", component: null}`, makes the cell **empty**: the recipe places no component in it. The cell keeps its place in the grid: `cells` still lists it, with the same id, outline, width, height, class and segments, and a field `empty`, `true` for it and `false` for every other cell. The segments round it are not changed, so an empty cell on the border of the surface is an opening in the frame, not a missing frame. `values` is not allowed with `component: null`, and only a cell can be empty: `{segment: "<id>", component: null}` is invalid. An invalid edit, and an edit on an id that does not exist, are returned in `unused_overrides` and change nothing. Edits apply in list order and a later edit on the same cell replaces an earlier one; a `remove` that merges cells is applied before the cell edits, which are read against the merged cells (an edit on the id of the cell that disappeared is unused). `for_each` over `g.cells` goes over empty cells too; the grid helper `cells_with_component(g)` is the cells of `g` that are not empty, in the same order (the same as `for c in g.cells` with `not(c.empty)`), and `instance` with a null component places nothing. An empty cell reports no panel values: derived values that count panels leave it out. Conformance: `objects/grid-empty-cell.json`.

**A grid inside one cell** (proposal 0031). An edit of the instance `overrides` of a grid, `{cell: "<id>", grid: {u, v, [classes]}}`, lays a grid of its own inside one cell and leaves the frame of the cell as it is. `u` and `v` are arguments of a `layout` (proposal 0001 §1); `u` runs over the width of the cell and `v` over its height, in metres from its lower left corner (so a `positions` layout is measured from that corner). The cell stays in `cells` with `subdivided: true` and `parts`, the ids of its sub-cells, and places no component of its own; every cell has `subdivided` (`false` if it has no sub-grid) and `parts` (`[]`), and `parent` (`null`). Sub-cells have the id `"{cell}/c{column}.{row}"`, the fields of any cell (`column` and `row` count in the sub-grid, `outline`, `width`, `height`, `area` and the rest in the surface as for any cell), `parent` set to the id of the cell, and may be given a component, a class or `component: null` by an edit with their full id. They are listed after all the main cells, in order of their parent cells and, within one, row by row from the bottom and left to right, so the position of every main cell is the same with and without a sub-grid. Only the inner lines of the sub-grid are new segments, with ids `"{cell}/h{j}.{column}"` and `"{cell}/v{i}.{row}"` (*i*, *j* count the lines of the sub-grid, 0 being the border of the cell); the lines of the cell are its own segments and are not made again. They are listed after all the main segments, the `h` ones first and then the `v` ones, each with `parent` set to the id of the cell (a main segment has no `parent` field), `line_cls` `"division"` and `cls` `"bar"` (or the `segment` entry of `classes`; `classes.cell` sets the class of the sub-cells). They can be edited by their full id like any segment (class, component, values). The trims of an inner segment are as in proposal 0001 §3, from the face widths of the members it meets: at the frame of the cell it stops short by half the width of the frame member it meets; at a crossing with another inner segment the member that is not continuous (`join`) stops short by half the width of the one that is, which runs through. `panel_outline` of a sub-cell is its outline inset by half the widths of the members round it, and `segments` lists the members round it. A sub-cell cannot have a grid of its own: a `grid` edit on a sub-cell, on an empty cell or on a surface that is not a rectangle of straight runs (a polygon surface) is invalid; so is an edit with both `grid` and `component`, or `grid` and `values`, a `grid` without `u` or `v`, and a `grid` whose layout is invalid. Edits apply in list order after the `remove` edits, so a sub-grid is laid over a merged cell; a later `grid` edit on the same cell replaces the earlier sub-grid, and a later edit with a `component` (or `component: null`) on that cell takes it away (the last edit wins); edits on parts of a sub-grid that is gone are returned in `unused_overrides`, as are an id that does not exist and any invalid edit, which change nothing. `for_each` over `g.cells` goes over subdivided cells too: a recipe that places one component in each cell iterates `cells_with_component(g)`, which leaves out cells that are empty (proposal 0028) and cells that are subdivided, and includes sub-cells. Conformance: `objects/grid-subgrid.json`.

**`layout` with sections** (proposal 0031). `layout(length, {sections: [{length, pattern, distribution, …}, …]})` has a list of parts of the length, each with its own `length` and the arguments of a layout (`pattern`, `distribution`, `origin`, `infill`, `end_with`). `sections` replaces `pattern` and `distribution`, and is not allowed with them or with `within`; a section may not have `within` or `sections`. The sections run in order from 0, each laid out on its own as if it were the whole length; the lines and bays are joined and numbered on as with `within`, and the line at the join of two sections has class `"break"`. The lengths must each be > 0 and add up to `length` within 1e-9, otherwise the layout is invalid (`null`, and a `grid` that uses it fails with a check). In `v` of a `grid` it gives rows of different heights. Where a surface leans, the section lengths are heights and are scaled to the face as the break points of `within` are. Conformance: `feel/cases.json` (`layout-sections-*`).

Formulas only ever see canonical units (metres, degrees), so the same object gives the same result everywhere. Examples:
```
leaf_width = width - 2 * frame_width
risers     = ceiling(height / max_riser)
leaves     = if width >= mm(1200) then 2 else 1
```
Names are `snake_case`. Every value in a recipe argument, derived value or check is a FEEL expression string; text literals are FEEL strings (`"left"`). The exact subset and its conformance tests are defined in the spec; implementations may use any FEEL engine or OPO's own evaluator.

## 4.5 Geometry recipe
A chain of operations from a small, strictly specified vocabulary (a node graph stored as data):

- **2D:** `line`, `arc`, `polyline`, `polygon`, `region`, `rectangle`, `circle`, `band` (region between two offsets of a path, mitred: wall layers, beams in plan), `difference`, `union`, `boundary_curves` (edges of a region), `text`, `offset`, `bounds` (below); planned: fillet
- **Curve queries:** length, point at, divide into N, perpendicular at; `bounds` and `offset` (below)
- **3D:** `extrude` (a region along its plane's normal), `sweep` (a profile drawn in its own u/v plane along a 3D path), `revolve`, `loft` (a solid through closed 3D sections), `box`, `cylinder`, `path3` (3D axis curve); `difference` of solids (exact, proposal 0017); `union` of solids is a collection (no CSG needed for drawing)
- **Patterning:** `for_each` (repeat a geometry expression over a list or range; each result keeps its item, so representations can use `each.material`), mirror
- **Transform:** `move`, `rotate`, `mirror`
- **Placement:** `instance(object_id, values, inputs)` places a nested OPO by id with values and drawn inputs; a packaged `.opo` embeds the nested objects it uses (§4.9)

**Operations and their arguments.** Argument names are fixed; optional arguments in brackets. Every argument is a FEEL expression (or a literal). Points are `[x, y]` in the step's plane or `[x, y, z]` in object space.

| Operation | Arguments | Result |
|---|---|---|
| `rectangle` | `min`, `max` | 2D region, axis-aligned |
| `polygon` | `points` | 2D region from a closed point list |
| `region` | `curve` | 2D region from a closed curve value (§4.3), or a list of regions from a list of them; the edges stay true lines, arcs and splines |
| `circle` | `center`, `radius`, [`segments`] | 2D region |
| `polyline` | `points` | 2D open curve; a curve value keeps its arcs and splines as exact curves |
| `line` | `start`, `end` | 2D curve |
| `arc` | `center`, `radius`, `start_angle`, `end_angle`, [`segments`] | 2D curve, angles in degrees, counter-clockwise |
| `band` | `path`, `left`, `right` | 2D region between two offsets of a path (positive = left of travel), mitred joins |
| `offset` | `shape`, `distance`, [`join`] | the outline of `shape` moved square to itself (FEEL `offset`, above). A curve value gives a curve value (an empty list where nothing is left); a region made from curves gives a region, its outer boundary moving outwards and its holes so that the region grows (a hole shrinks). A spline is refused |
| `bounds` | `shape` | `{min, max, size, centre}`, the box around the true outline of a curve value or of a region's outer boundary (FEEL `bounds`, above); an empty shape is refused |
| `difference` | `a`, `b` | 2D region `a` minus `b` (either may be a list); for solids, `a` with `b` cut away, exact (see below) |
| `union` | `items` | regions on one plane: exact union; anything else: a collection |
| `boundary_curves` | `region` | the boundary curves of a region |
| `text` | `at`, `value`, [`height`] | annotation text; height in printed metres (default 0.0025) |
| `extrude` | `profile`, `from`, `to` | solid: the region moved along its plane's normal from `from` to `to` |
| `sweep` | `profile`, `path`, [`roll`], [`start_cut`], [`end_cut`], [`start_cut_normal`], [`end_cut_normal`] | solid: a `profile`-plane region along a 3D path; `roll` in degrees about the path; the ends and the bends of a path of straight pieces are cut as described under *Cut ends and mitred bends* below, and the ends of a path of lines and arcs under *End cuts on arcs* |
| `loft` | `sections` | solid through two or more closed 3D point lists with the same number of points: point *i* of each section joins point *i* of the next by straight lines (two triangles per quad in the mesh), and the first and last sections are capped; a closing point equal to the first is ignored (proposal 0003). The exact solid is the loft body (proposal 0027, below) |
| `revolve` | `profile`, `center`, `axis`, `angle`, [`segments`], [`rise`] | solid: region revolved about an axis through `center`; with `rise` (metres, default 0) it also moves along `axis` by `rise` over the whole angle, in proportion to the turn (a screw motion) |
| `box` | `min`, `max` | solid, axis-aligned, 3D corners |
| `cylinder` | `start`, `end`, `radius`, [`segments`] | solid between two 3D points |
| `path3` | `points` | 3D curve (axes, paths) |
| `move` | `geometry`, `by` | translated copy (2D or 3D vector) |
| `rotate` | `geometry`, `center`, `angle` | rotated copy about `center` (2D) or the z axis through `center` (3D), degrees |
| `mirror` | `geometry`, `axis` | mirrored copy across the object's x or y axis (`"x"` or `"y"`) |
| `for_each` | `items`, `do`, [`as`, `index`] | `do` evaluated per item (`as` default `item`, `index` from 1); each result keeps its item as `each` |
| `instance` | `object`, [`values`, `inputs`, `representation`] | a nested object's geometry (default representation `model.medium`) |

**`difference` of solids** (proposal 0017). `a` and `b` are each a solid or a list of solids (a list is their union); a region and a solid in one call are an error. The result is the point set of `a` minus that of `b`, kept exact (IFC: `IfcBooleanResult` with `DIFFERENCE`), never as a mesh. If `b` does not touch `a` the result is `a`. If nothing is left the result is empty (no solid), and an object that cares says so in a check. A list for `a` gives a list: each solid is cut in turn, so the layers of a slab stay separate. Its volume is that of `a` less that of the part of `b` inside `a`. For straight-edged solids this is exact whatever the cutter does. A cutter with curved edges that passes right through a solid made of one extrusion takes out its cross-section square to its direction times the thickness of the solid square to its faces over the cosine between the two: a hole of plan area *A* cut straight down through a slab of thickness *t* sloped at *α* takes out *A* · *t* / cos *α*. An implementation that cannot give the exact result of a pair of solids refuses it and names the step (decision 0029). Conformance: `objects/solid-difference-sloped-slab.json`.

**`band` along arcs** (proposal 0013, first slice). An arc offsets to an arc about the same centre: to the left of a counter-clockwise arc of radius *R* the offset *d* has radius *R* − *d* (to its right, *R* + *d*; clockwise arcs the other way round). So the faces and layer lines of a wall along arcs, and its plan, are bounded by true lines and arcs. Where two pieces of the path meet at an angle (a kink: a line and an arc, or two arcs), the offsets of the two are cut where they cross, as for the bends of a polyline: a mitre on the outer side, and on the inner side the overlap is taken off. A corner whose faces do not meet (the path turns back on itself) is refused. A closed path of one arc is an annulus (a disc when the inner radius is not above zero). Where an offset reaches or passes the centre of an arc (*R* − *d* ≤ 0) it has no radius left: the region closes on the centre, a pie wedge, and a layer that lies wholly inside that zone has no area. Quantities of a curved wall follow the exact solid (the plan area of the band, times the height), not the path length times the thickness; `length(path)` is the length along the arcs.

**Curve values in operations** (proposal 0012). `polyline`, `path3`, `band` and the `path` of `sweep` accept a curve value; `polygon` accepts a closed one, as `region` does. Where an operation has only a mesh form, arcs and splines are tessellated finer than any tolerance of this suite. `boundary_curves` returns the true segments of a region: the plan of a rounded rectangle is its lines and arcs, not a chain of short lines. An exact solid from `extrude` of a region with arcs keeps them (IFC: `IfcArbitraryClosedProfileDef` over an `IfcCompositeCurve`).

**Cut ends and mitred bends** (proposal 0008). `start_cut` and `end_cut` are `"square"` (default), `"vertical"`, `"horizontal"` or `"plane"`. `start_cut_normal` and `end_cut_normal` are `[x, y, z]` in the object's coordinates, used only with `"plane"`; the normal points out of the member. The cut plane passes through the first or last point of the path (so after any extension the object has applied); the member keeps the points on the inner side. `square`: the plane is square to the path. `vertical`: the plane contains the up direction and the horizontal direction square to the path (a plumb end); a vertical path is refused. `horizontal`: the plane is horizontal (a path with no rise is refused). `plane`: the plane has the given normal; a normal that makes more than 80 degrees with the outward direction of the path at that end is refused, as is a zero normal. A cut that leaves no length on a piece is refused, naming the step. In a path of straight pieces, each bend between two pieces cuts both by the plane through the bend point whose normal is the bisector of the two directions, so the pieces meet face to face with no overlap and no gap; a bend sharper than 150 degrees between the two directions is refused. The path itself, and so its length, does not change; the volume of a cut member is that of the pieces after the cuts. A piece cut by a plane has no exact solid yet: an implementation may give its mesh only. Two members that meet in a mitre are given, by the application, the plane through their shared end point whose normal is the bisector of their directions: there is no `mitre` value. Conformance: `objects/linear-cuts.json`.

**End cuts on arcs** (proposal 0025). Where the end piece of a path of lines and arcs is an arc, the direction of the path at that end is the tangent of the arc, and `square`, `vertical`, `horizontal` and `plane` are read as above with that tangent (a vertical tangent refuses `vertical`; the 80-degree limit applies to the tangent). `square` on an arc is the radial plane through the arc's axis: no cut is needed. The cut plane passes through the end of the path, after any extension (`start_extension` and `end_extension` continue along the arc, not along the tangent). The solid is the revolution of 0015 continued along the arc past the end as far as the plane needs, less the half-space beyond the plane: an exact solid difference (proposal 0017). The path, and so its length, does not change. A plane through the radial line at the end point changes the volume of a profile that is symmetric about that line by zero; any other plane changes it by an amount the exact solid gives. When the end piece is a line, the rules above apply as written. A path that ends in a spline with a cut other than `square` is refused, naming the step ("no exact geometry yet"). The extension along the arc must not pass a full turn, and a cut plane that meets the member again further along is refused. An implementation that cannot give the exact solid of a cut refuses it and names the step (decision 0029). Conformance: `objects/linear-arc-cuts.json`.

**Frame of a sweep along a curve.** The profile's `u` (to the left of the direction of travel) and `v` axes are carried along the path by parallel transport. At the start `v` is world up (+z) projected square to the path; if the path starts vertical, `v` is +y projected square to it. `roll` is added to that. For a path in a horizontal plane `v` stays up. Where two segments of a path meet and their tangents differ, the pieces are cut by the plane that bisects the tangent directions; a joint with the same tangent (a line running into an arc) needs no cut. The volume of a swept solid is the profile's area times the length of the path through the profile's centroid.

**Exact sweeps and revolves** (proposal 0015). `sweep` and `revolve` give exact solids (decision 0029) where the path is made of lines and arcs. A line piece of the path is the profile extruded along it. An arc piece is the profile revolved about the axis through the arc's centre, square to the arc's plane, by the arc's angle (parallel transport along a circle is a rotation about that axis). A joint between two pieces with the same tangent needs no cut; at a joint with different tangents the pieces are cut by the bisecting plane. A path with a spline piece has no exact solid yet: the engine refuses it, naming the step, where an exact result is asked for (decision 0029).

**Exact loft** (proposal 0027). `loft(sections)` means what proposal 0003 says; its exact form is a **loft body**. It is given by two or more closed loops of 3D points with the same number *m* ≥ 3 of points (a closing point equal to the first is dropped). Its side faces are one for each pair of neighbouring sections and each pair of points (*i*, *i* + 1): the ruled surface through the segment *i* → *i* + 1 of one section and the same segment of the next, the bilinear patch with those four corners. It is a plane when the four corners are coplanar; otherwise it is twisted, and an application may hold it as a NURBS surface of degree 1 × 1 with all weights 1. The caps are the first and last sections, which must be flat (every point within 1e-9 m of their plane); a loft whose first or last section is not flat is refused, naming the step. The sections of a loft body are taken to run counter-clockwise seen along the loft; they are all reversed if they do not. Its volume is exact, by the divergence theorem over its faces (a bilinear patch has a closed form): with corners *p*₀₀, *p*₁₀ (along the section), *p*₀₁ (to the next section) and *p*₁₁, *a* = *p*₁₀ − *p*₀₀, *b* = *p*₀₁ − *p*₀₀ and *c* = *p*₁₁ − *p*₁₀ − *p*₀₁ + *p*₀₀, the patch contributes *p*₀₀ · (*a* × *b*) + ½ *p*₀₀ · (*a* × *c*) + ½ *p*₀₀ · (*c* × *b*) − ¼ (*a* × *b*) · *c* to three times the volume; a cap contributes its outward area vector dotted with any of its points. A loft between two flat sections whose matching points lie on parallel lines stays an extrusion (an exact solid already, proposal 0012) and has the same volume. A loft body may be used in a union or a collection, but not as the body or the cutter of a `difference`: such a difference is refused, naming the step (decision 0029). The mesh of proposal 0003 is for preview pictures only. IFC: a loft body is an `IfcAdvancedBrep` whose twisted faces are `IfcBSplineSurfaceWithKnots` of degree 1 × 1 and whose planar faces are `IfcPlane`; an exporter that cannot write advanced breps refuses it, naming the step, and never writes a mesh. Conformance: `objects/loft-exact-twisted.json`.

`revolve` turns the profile about the axis through `center` by `angle`, and with `rise` moves it along `axis` by `rise` over the whole angle, in proportion to the turn (a positive `rise` in the direction of `axis`). With `rise` 0 the solid is a revolution. `segments` stays a display hint (decision 0022). The profile must not touch itself as it climbs: for a full turn or more, `rise` per turn must be larger than the height of the profile along the axis; a solid that overlaps itself is refused, naming the step. For a profile that lies in a plane through the axis, on one side of it, the area is *A*, the distance of its centroid from the axis *r*c, and the volume is *A* · *r*c · *angle* (radians), with or without `rise`: the motion along the axis lies in the plane of the profile and sweeps no volume. A sweep along an arc is such a revolution, so its volume is the profile's area times the length of the path through the profile's centroid, as above. `sub_curve` (§4.4) cuts a stretch out of a curve, so one tread of a curved stair is one stretch of its walkline: `extrude(band(sub_curve(walkline, from, to), 0.5, -0.5), z0, z1)`.


`segments` is a hint for tessellation; implementations may use more. Conformance checks volumes of curved solids with a tolerance (see `conformance/README.md`).

Planes: `xy`, `xz`, `yz`, and `profile` (the local plane of a swept profile: u across, to the left of the direction of travel; v up). Reference evaluator: `opo-recipe` in opo-rs.

Keep this list short: every operation is a cost for other implementers.

Each recipe step is `{ "id", "op", "plane"?, "when"?, "args" }`. Arguments are FEEL expressions over parameters, derived values, host inputs and the ids of earlier steps. Operations may also be called inline inside an argument (`extrude(profile, from, to)`, `circle(center, radius)`), so small helper shapes need no step of their own. `when` is a FEEL condition: a step whose condition is false produces nothing, and unions skip it (e.g. a threshold, or a key rose that is switched off). Planes: `xy` (plan, normal +z), `xz` (object face, normal +y), `yz`. Object axes: x along the host (wall), y through the host (positive = swing/front side), z up.

## 4.6 Representations
Each representation is tagged with:
- **View context:** model (3D), plan, reflected plan, elevation, section
- **Detail level / scale range:** e.g. low (≤1:200), medium (1:100–1:50), high (≥1:20)
- **Source:** authored 2D (symbols, drawing conventions) or derived from 3D (cut / projected)

Typical door:
| | Low | Medium | High |
|---|---|---|---|
| 3D | Box with opening | Frame + leaf | Frame, leaf layers, hardware, seals |
| Plan | Line + arc (authored) | Frame + leaf + arc (authored) | Cut from 3D |
| Elevation | Outline | Outline + frame | Projected from 3D |

Aligns with IFC geometric representation sub-contexts (target view + target scale).

**Materials, hatches and styles travel with the object.** An imported wall, slab or any other object keeps its look: OPO embeds the full definitions, not just names that the receiving file may not have.
- `opo::hatches` — hatch pattern definitions, embedded in the file:
  - `kind`: `solid` | `lines` | `none`.
  - `lines`: a list of **line families**, each with `angle`, `origin` [x, y], `offset` [along, across] and optional `dashes` (positive = dash, negative = gap, 0 = dot, repeating from the line's origin; omitted = continuous). This is the model used by IFC (`IfcFillAreaStyleHatching`) and by common CAD pattern files, so patterns convert both ways without loss. Brick coursing, insulation zigzag (as short dashed families), concrete, timber grain and earth patterns are all expressible.
  - `scale_mode`: `model` (sizes are real lengths, e.g. 65 mm brick courses that stay true at every scale) or `paper` (sizes in mm on the printed sheet, for symbolic patterns that keep the same density at every scale).
  - optional `colour`, `background` (fill colour behind the lines), `line_weight` (otherwise from the line class).
- `opo::materials` — material definitions: `name`, `category` (concrete, masonry, steel, timber, insulation, glass, finish, membrane, earth, other), IFC material name, render `colour`, `cut` (hatch used where the material is cut in plan and section), `surface` (optional pattern on surfaces seen in elevation or plan, e.g. tile or cladding joints) and data (density, thermal conductivity) for quantities.
- Every layer of a layered element (walls, slabs, roofs, coverings) and every material slot points to a material. Plans and sections draw each cut layer with its material's cut hatch; layer boundaries are `cut` lines, the outer boundary a heavier `cut` line (weights from the drawing style).
- **Joins merge by material, not by hatch:** where two parts touch or overlap (walls, slabs, columns, roofs, beams…), their cut regions of the same material join without a line between them, others keep their boundary (proposal 0011).
- **Precedence** when drawing: (1) the project's drawing style, if it overrides a material or category; (2) the hatch embedded in the object's material; (3) the application's default for the category. The project chooses per import whether to keep the object's hatches (default) or map them onto the office standard by material category. Either way the embedded definitions stay in the object, so nothing is lost when it is passed on.
- **Shared styles:** a wall or slab type (layer build-up + materials + hatches) is a variant of the wall or slab class template. Types are shared as a `.opo` with several variants (one file per office wall library) or as a layer file, like VisualARQ style libraries or Revit types, but readable by any OPO application. A package may also hold only materials and hatches (`opo::object.kind` = `styles`) to share an office's material and hatch standard.
- **IFC export:** materials as `IfcMaterial` with `IfcMaterialLayerSet`; cut hatches as `IfcFillAreaStyle` with `IfcFillAreaStyleHatching` per line family (or a solid `IfcColourRgb`), and render colour as `IfcSurfaceStyle`, attached through `IfcMaterialDefinitionRepresentation`. IFCX alpha only stores a material name (`bsi::ifc::material` with a code), so in IFCX the definitions live in `opo::materials` / `opo::hatches` until IFCX gains presentation styles.

**Line and hatch semantics.** 2D representations carry meaning, not pen styles: every line is classed as *cut*, *projected*, *hidden*, *overhead* or *annotation*, and every hatch names the material it cuts. The application's drawing style maps classes to line weights, line types and hatch patterns, so drawings stay consistent with the office standard across a project.

**Levels of detail by part category** (proposal 0005, decision 0027). Every representation item with a `part` also names its `category`: `structure`, `insulation`, `finish`, `membrane`, `frame`, `leaf`, `sash`, `glass`, `panel`, `trim`, `sill`, `lintel`, `hardware`, `tread`, `railing` or `other`. A shared level-of-detail table says, for plans and for sections and elevations, at low, medium and high detail, whether each category is drawn from the 3D (`show`), left out (`hide`) or replaced by the object's overlay items of that category (`symbol`). The default table is in proposal 0005; a project may change any cell for all objects; an object may set `derive.lod_exceptions` with a note, and a project override wins over it. `derive.exclude_parts` is deprecated. The table applies to drawings only: a 3D view shows the high-detail model by default, and applications that offer a level-of-detail switch for 3D may show the lower models.

## 4.7 Host behaviour
- Hosted objects (door, window, opening) declare the void they cut in their host (wall, slab, roof).
- **Host agreement** (proposal 0004). A wall provides, at the insertion point: `thickness`; `face_front` and `face_back` (offsets of the finished faces from the location line, along +y and −y, both positive); `exterior` (`front`, `back` or `none`); `layers` (front to back, each with `thickness`, `material`, `function`); `core_front` and `core_back` (offsets of the structural core's faces); `base` and `height`. A hosted object reads them as `host.<name>`; an application placing it in a host that provides less leaves the rest at the object's defaults.
- `seat` says which plane of the host the object's y = 0 lines up with: `axis` (default), `face_front`, `face_back`, `core_front`, `core_back` or `core_centre`, plus an optional `offset`.
- A hosted object gives back its `void`, and optionally `head` and `sill` lines. The host applies the void to its own geometry and drawings; the hosted object draws only itself. A wall is one solid; its layers are hatched where it is cut, and openings cut it square (decision 0028). `reveal` rules are reserved for a later version.
- **Rounded corners** (proposal 0026). A wall's path of lines may carry a `corner_radius` (§4.3); a hosted object may be placed from the start, the end or a drawn vertex of the path, and keeps its place when the radius changes (§4.3). Openings are supported in a wall whose path is a chain of lines and arcs where the wall is not joined to other walls. Closed paths with a radius wait for closed paths of walls (proposal 0013).
- **Walls along arcs** (proposal 0013, first slice). A wall's `path` may be lines and arcs (above). Its faces and layers follow the path at a fixed distance as true arcs (`band`), and its length, area and volume are those of the exact shape. Joins, openings and elevations of curved walls are not specified yet: an application that joins walls or places a hosted object in a wall along an arc is told it is not supported, and a wall of lines given as a curve value is joined as the polyline it is.
- **Wall top line** (proposal 0019, first slice). A wall may have an optional slot `top_line` (type `polyline`, plane `xz`, empty by default): points `[distance, height]`, the distance along the path from its start and the height from the wall's base. Distances do not decrease; two points at one distance make a step; between points the line is straight; the first point is at 0 and the last at the length of the path (a check says if not); beyond them the line continues level. On a bent path (a chain of straight segments, proposal 0024) the distance is measured along the path through its bends, from the start; the last point is at the length of the whole path. A point of the wall takes the height of the line at the distance of its nearest point on the path, clamped to its own segment. The line must be level over the zone of every bend, the distances from *d* − *e* to *d* + *e*, where *d* is the distance of the bend, *e* = *f* · tan(*θ* / 2), *f* the distance from the path to the farthest face of the wall and *θ* the angle the path turns at the bend; if it is not level there, a check says so, the wall keeps its flat `top` and the engine says so. Over a level zone the mitre or butt at the bend is as high as the line there, so the wall's one solid is the joined plan shape of each leg under the line of that leg. A wall along an arc keeps its flat `top` (proposal 0013). Without a top line the top is the flat `top`. The wall's one solid (decision 0028) is its plan shape, after the joins, under the line, over `bottom`; all layers end at the line. A wall's `side_area` (the area of one face under the line), `wall_volume` and `max_height` (the highest point, the IFC `Height`) are those of this shape. An opening is cut from the shape as before; where its head is above the line at any point of its width, it is cut off at the line there, and the engine says so (the void stays as drawn). A plan cut at a height shows the wall only where its line is above that height, and a section across the wall is as high as the line where it is cut. Walls join only where both are higher than the height being joined: a wall that meets another where the other's line is lower is joined with it only up to that height, and is not cut above it (a T under a lower top: the meeting wall runs on to the other's axis above the other's top). The height of a wall at a joint is its line at the point where the other wall's path meets it (the lower side at a step); where two walls overlap without meeting, they are cut from each other only over the part of the overlap where both are higher than the height being joined.

- **Wall bottom line and top face** (proposal 0024). A wall may have an optional slot `bottom_line` (type `polyline`, plane `xz`, empty by default), exactly like `top_line` for the underside: points `[distance, height]` from the wall's base, heights may be negative, two points at one distance make a step. On a bent path the same rules as for the top line hold: the distance is measured along the path through its bends, and the line must be level over the zone of every bend; if it is not, a check says so (`bottom_line_level_at_bends`), the wall keeps its flat bottom and the engine says so. A wall along an arc keeps its flat bottom. Without it the underside is flat at the base. All layers start at the bottom line as they end at the top line. The bottom line must not lie above the top at any distance: a check says so, and the wall keeps its flat bottom. An opening that starts below the bottom line is cut off there, and the engine says so. `max_height` (the IFC `Height`) is the largest vertical distance between the top and the bottom, so a wall on a ramp reports its tallest section. A plan cut at a height shows the wall only where its bottom line is lower than that height. A wall may also have a **top face**, a plane that cuts its top, given by the derived value `top_face` (a context `{height, slope_along, slope_across}`, or null; the class template has the parameters `top_face_on`, `top_face_height`, `top_face_slope_along` and `top_face_slope_across`). `height` is the height of the plane above the base on the path at distance 0, `slope_along` and `slope_across` are degrees, positive rising with the distance and towards the left of the path. The plane is *height* + *s* · tan(*slope_along*) + *n* · tan(*slope_across*) at distance *s* along the path and *n* across it (positive to the left). Both slopes must be less than 80° in size. The top is the lower of the face and the flat `top` or the top line at each point; every layer ends at the face. A wall with a straight path under a face has a side area for each face, taken separately (`face_left_area`, `face_right_area`; `side_area` is the area on the path), its `max_height` is its highest point, and `wall_volume` is given where the flat top does not cut the face. An opening that reaches past the face is cut off there, and the engine says so. A plan cut shows the wall only where the face is above the cut height, and a section is cut by the face where it is cut, sloped across the wall. **A face on a bent path** is one plane in plan, set in the frame of the first leg of the path: `height` is its height at the start of the path, `slope_along` rises along the first leg and `slope_across` towards its left; the other legs lie on the same plane, so the slopes seen across and along a later leg are those of the plane in that leg's direction. The top is the lower of the plane and the flat `top` or the top line at each point. The template does not give `face_left_area`, `face_right_area`, `side_area`, `wall_volume` or `max_height` for a bent wall under a face (they are null); the volume of the wall's solid is the integral of that top over its plan shape. A wall along an arc keeps its flat bottom and top, and the engine says so.
- **Wall joins** (decision 0026, proposals 0006 and 0007). The application gives the engine the walls of a storey; walls join only where they share height. Each wall has three zones: front finish, core (its `structure` layers) and back finish. A path end within 1 mm of another wall's path joins it. At that wall's end (L), zone meets zone from the outside of the corner in: outer faces meet, cores meet, inner faces meet, each on the line through the crossings of its two boundaries. Away from its ends (T), the meeting wall's core runs on to the other's core and interrupts its finish; its finishes stop at the other's face. Where two paths cross, the wall placed first keeps its core whole, the other's core runs to it, and their finishes meet in each corner. Other overlaps let the wall placed first run through. A wall's shape is the union of its joined layers, extruded to make its solid. Layers of the same material merge across joined walls in drawings.
- **Choosing how walls meet** (proposal 0009). Besides the walls, the application may give the engine a list of overrides. An override names one wall end (the wall's position in the list and `start` or `end` of its path) and a kind: `automatic` (the default, the behaviour above), `none`, `mitre` or `butt`. `none`: the walls are not joined there; each keeps the shape it would have alone, ends square on its path end, and the two may overlap; the engine still reports that they meet. `mitre`: at an L, as `automatic`; at a T or a crossing, the same as `automatic`. `butt`: at an L, the wall placed first runs through and the other stops against it, zone by zone: with the zones numbered from the outside of the corner, the through wall's zone *i* runs on to the outer face of the other wall's zone *i*, and the other wall's zone *i* starts at the face of the through wall's zone *i* nearest to it, so core meets core; a zone a wall does not have is empty, so a layer without a match ends at the first boundary it meets; at a T or a crossing, the same as `automatic`. At a T the override is given on the meeting wall's end; a crossing has no end and is always `automatic`. An override on an end that meets nothing is ignored. If both ends at one L have an override and the kinds differ, the override of the wall placed first counts. The order of the walls in the list decides which wall runs through, also where three or more walls meet (they are joined in pairs, in list order). Applications that want a mitre between walls of the same type and a butt between walls of different types resolve `automatic` themselves and pass the result.
- **Layers that wrap** (proposal 0010). Each entry of a wall's `layers` may have `wrap`: `none` (default), `openings`, `ends` or `both`. A layer that wraps has a *return* beside each opening cut through the wall (and at each free end of the wall's path, an end that meets no other wall; a joint of any kind, also `none`, means no return): a strip as wide as the layer is thick, measured along the wall, running from the layer's own face across every layer inside it to the far face. The layers inside lose the strip and the wrapping layer gains it; the size of the opening and the length of the wall do not change, and layers outside the wrapping layer are not affected. Where the layers on both faces wrap, their returns meet at the middle of the space between them. With a hosted object that has a part of category `frame` in the opening, the return goes on to the frame and stops on the frame's face nearest to the wrapping layer; an object with no such part is treated as an empty opening. Only the plan areas of the layers change: the wall's solid, shape and elevations do not. Returns at the head and sill in sections are given in proposal 0010; an engine may implement the plan returns first.
- **Cuts between elements** (proposal 0011). Where elements share space, one keeps it and the other loses it, layer by layer. Each element has a kind from its IFC class (`wall`, `slab`, `column`, `roof`, `beam`, `curtain_wall`, `stair`; any other class never cuts or is cut). A layer is core when it is marked `core` or has the function `structure`; an element with no such layer, and every column, beam, curtain wall and stair, is all core. Wall and slab: core against core, the wall keeps the space; the slab's core against the wall's finishes, the slab; the wall's core against the slab's finishes, the wall; finish against finish, both stay whole. Slab and slab: core before finish; the same class, the slab listed first. Column and wall: the column, against every layer. Roof and slab: finish against finish, the roof; everything else stays whole. Every other pair, also roof and wall, and stair and anything, stays whole; wall and wall follow the wall joins. Each layer loses the union of the original shapes of every layer that beats it, so the result does not depend on the order in which pairs are handled; a layer that loses all its volume stays with volume zero. "Listed first" is the order in which the application passes the elements, and it must be stable. The application may name pairs that stay whole. Overlap means shared volume; cuts act over the height the parts share.
- Level-attached objects (stair) declare bottom/top attachment and the slab opening they cut.
- Insertion point and snapping points.
- **Flips** (decision 0030). `flip` names a hosted object's flip axes and their values (a door's hinge side `x`: left, right; its swing side `y`: front, back). The object is drawn with each axis at its first value. For another value of `x` the engine mirrors it across the plane x = 0; for another value of `y` it evaluates the object in its host seen from the back (faces, cores, exterior side and layers swapped) and mirrors it across the host's location line. Everything it returns is mirrored: 3D, void, plan symbols. Formulas may still read `flip.<axis>` for data, but must not mirror geometry for it. The application gives the flips with the object's values.

## 4.8 Handles
Viewport handles mapped to parameters or input points (drag width, swing arc, sill height).

## 4.9 Nested OPOs
An OPO may place other OPOs (stair → railing → balusters; kitchen run → cabinets). Parameters can be passed down.

## 4.9a Ports (distribution elements)
`opo::ports` lists the connection points of distribution elements: `name`, `system_type` (IFC `IfcDistributionSystemEnum`), `flow_direction` (SOURCE / SINK / SOURCEANDSINK), `port_type` (PIPE / DUCT / CABLE…), and FEEL expressions for `nominal_size`, `position`, `direction` and an optional `when`. They export as `IfcDistributionPort` nested in the element. OPO does not route or size systems.

## 4.10 Data
- IFC class and predefined type (e.g. IfcDoor / DOOR)
- Property sets (standard IFC psets + custom)
- Classifications (bSDD URIs, ETIM, Uniclass…)
- Material slots mapped to parts

## 4.11 Variants
Named parameter sets, optionally with saved input geometry. Basis for "types" in schedules.

## 4.12 Product binding (optional)
Manufacturer, product code, link, the sizes actually sold (constrains parameters), product data, and optionally the manufacturer's detailed geometry (e.g. from their IFC file) wrapped inside the generic object's representations.

## 4.13 Baked fallback
Ready-built geometry and plan symbols for the default variant, so viewers and tools that don't run the recipe can still show and export the object.

## 4.14 References (required for library objects)
OPO objects are not invented from scratch. Every object in an OPO library states, in `opo::object.references`:
1. **Parametric basis**: an established, openly licensed parametric object it is modelled on (e.g. dormakaba's CC0 *bim-all-doors* for doors), and what was taken from it. Only licences compatible with the target library (CC0, CC-BY) may be used; proprietary manufacturer objects can inform dimensions but not be copied.
2. **IFC parameters**: the IFC classes, property sets and properties its parameters map to, using IFC names wherever IFC has them.
3. **Norms for standard sizes**: the national or industry standards its size catalogues come from, for both metric and imperial markets (e.g. EN/ISO norms in Europe, BS 4787, US industry sizes; national norms of EU countries are not used).
4. **Rule sources**: the regulations behind its rule sets (e.g. ISO 21542, ADA).

Values that are typical practice rather than taken from a norm (e.g. hinge positions) are marked as such in a `note`.

**Provenance.** A node may carry `opo::provenance`: a map from the path of one of its values (`parameters.handle_height.default`, `values.nominal_width`, `ruleset.values.min_clear_width`) to `{source, status, note}`. `status` is `norm`, `maker`, `typical`, `illustrative` or `to_verify`; `norm` and `maker` need a `source`, the others a `note`. Applications may show the status next to a value; library objects marked stable have no `to_verify` value (decision 0017, proposal 0002).

**Size catalogues.** Standard sizes ship as layer files, one per norm or market. Each catalogue has one *system* node (inheriting the type) carrying that market's construction values (frame type, lining, gaps, leaf thickness, handle height…), and one variant node per standard size inheriting the system node. All markets use the same object; only the values differ. `opo::values` merges key by key along `inherits`: a variant's own values win over its system node's, a `null` value removes an inherited one, and of several inherited nodes the later one in `inherits` wins (decision 0020).

## 4.15 Script step (optional, rare)
For generators too complex for the recipe (e.g. balanced winder stairs):
- Compiled to **WebAssembly**, run sandboxed (no files, network or system access, time and memory limits).
- **Inputs:** parameters + input slots. **Output:** an ordinary OPO recipe and representations — never raw drawing commands.
- Tools without a WASM runtime use the baked fallback.

## 4.16 Class templates (every IFC class)
Every concrete IFC element class (150 in IFC 4.3) has an OPO **class template**, so any IFC element can be created parametrically and shared as a file, like a Revit family. This includes elements that other tools treat as non-shareable system types (walls, slabs, roofs, stairs, pipes, ducts).
- A class template is built on one of eight **archetypes**: point, linear, area, wall, hosted, flight, fitting, assembly. The archetype fixes inputs, base geometry, host behaviour and representations.
- The template adds the IFC class, every predefined type as a choice, the applicable IFC property sets as data parameters (they follow the chosen predefined type), base quantities as derived values, ports for distribution elements, and per-class defaults.
- Templates are **generated** from the pinned IFC schema, the IFC property and quantity set templates, the archetype definitions and one hand-written per-class table. They are regenerated when IFC changes.
- **Library objects** refine a template with real construction logic and drawing conventions, keeping the same class, types, property sets and ports. Authors (firms, manufacturers) start from a template or a library object.
- Details: `spec/objects/archetypes.md`; class list: the coverage table generated in the library repository (`opo coverage`).
- Built: all 150 IFC 4.3 element classes. Their sources are in the library repository (`templates/`); `opo generate` builds them. Frozen copies of the first nine are conformance fixtures (`conformance/fixtures/library/templates/`).
