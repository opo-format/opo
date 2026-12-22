# Conformance suite

Inputs and expected results that every OPO implementation must reproduce. `opo-rs` runs this suite at the spec version it supports; a second implementation passing it is required for OPO 1.0 (decision 0018).

The expected results were created once from the prototype interpreter and evaluator (retired in migration phase 5), reviewed, and are now the reference. CI runs the opo-rs tests at the commit in `opo-rs-version` against this suite. They are not regenerated: if an implementation disagrees, the case is examined and either the implementation or the case is fixed by a pull request labelled `conformance` and `normative`.

## FEEL — `feel/cases.json`

Each case: `id`, `expr`, optional `context` (names available to the expression), `expected` (JSON value; `null` for FEEL null), optional `note`.

- Numbers compare with an absolute tolerance of 1e-9 (spec §4.4: IEEE doubles, `=` within 1e-9). Lists and contexts compare element by element.
- Integer-valued results may be written as `7.0` or `7`; they are equal.
- Curve helpers `bounds` and `offset` (proposal 0016): the cases `curve-bounds-*` and `curve-offset-*` use the numbers of `library#153` (round and arched openings, a frame 0.07 m wide). `offset` of a spline and `bounds` of an empty shape are `null`; a shape with nothing left is `[]`.

## Objects — `objects/*.json`

Each file names one fixture object (`object`, a folder relative to the file) and its cases. A case:

| Field | Meaning |
|---|---|
| `id` | case name |
| `values` | parameter values to set (on top of the object's defaults) |
| `inputs` | drawn inputs (slots) to set |
| `context` | host, level, view or rule-set context to set (e.g. `{"rules": {"accessibility": {…}}}`); defaults: host thickness 0.2 m, storey height 3.0 m, plan cut 1.2 m, no rule sets, each flip axis at its first value |
| `expected.derived` | every derived value, in order |
| `expected.checks` | every check: `true`, `false` or `null` |
| `expected.ifc_properties` | IFC properties written from formulas |
| `expected.quantities` | IFC base quantities written from formulas (`Qto_….Name`) |
| `expected.ports` | evaluated `nominal_size`, `position`, `direction` of each active port |
| `expected.error` | `true`: the inputs are refused and the run fails (the message is not compared) |
| `expected.steps` | FEEL expressions over the environment and the step results (`[{expr, expected}]`), for data steps such as a grid |
| `expected.geometry` | per representation (`model.medium`, `model.high`, and `void` for openings): for each item, the number of solids and their total volume (m³). An item may set `exact: true` to compare the volume of the exact solids, not of the mesh (proposal 0012); an item of curves may give `exact_curves: {line, arc}` (counts of lines and arcs of the exact boundary); an item of regions may give `areas`, the exact area of each region in order (proposal 0013); an item of exact solids may give `exact_faces: {planar, twisted}`, the number of faces of a loft body whose four corners are coplanar (within 1e-9 m, a cap or a face that collapses to a line or a point counts as planar) and of those that are twisted bilinear patches (proposal 0027) |
| `expected.error` | instead of the above: the input is refused, and the message contains this text (proposals 0012 and 0013) |

Tolerances:
- derived values, checks, properties, quantities, ports: absolute 1e-9 (relative 1e-9 for values above 1);
- solid counts: exact;
- volumes: relative `tolerance` given per item — 1e-6 for items built only from straight edges, 0.03 for items that contain circles, arcs, cylinders, revolutions or nested objects (their volume depends on tessellation).

Exact loft (proposal 0027) — `objects/loft-exact-twisted.json` (fixture `examples/loft/exact-twisted`: sections that share a vertical edge and fan out, one turn and one rise each; volume of each wedge is its plan triangle times the depth, whatever the rise, to 1e-9) and the case `exact` of `objects/loft-twisted-block.json`. Cases: one, two and three wedges; the rise does not change the volume; equal flat sections (two give an extrusion, three a loft body); and three refusals, each naming the step: a section that is not flat, sections with different numbers of points, and a `difference` with a loft body.

Empty cell in a grid (proposal 0028) — `objects/grid-empty-cell.json` (fixture `examples/grid/stick-wall` on a straight wall of 6 m, `module` 1.5 m, 3.3 m high: 4 columns, 2 rows, 22 segments): an empty cell, one on the border, a later edit on the same cell, a merged cell, an id that does not exist, an id gone after a merge, invalid edits, and the order of the list of cells. Steps read the cells and `unused_overrides`; `geometry` counts the frame members and panels placed over `cells_with_component(g)`.

Openings of any size and place in a grid (proposal 0029) — `objects/grid-holes.json` (fixture `examples/grid/stick-wall` on a straight wall of 6 m, `module` 1.5 m, 3.3 m high; the fixture's frames are placed over `runs(g)` and its panels over `pieces(g)`): no holes, a door off the grid, a door that starts below `base`, a hole that is a cell, a hole that splits a cell, a hole inside a cell (a void), two holes that overlap, a hole cut off at the end of the wall and two invalid holes, the same hole on a wall with another `module`, an edit on a cell that is wholly open, and a hole over a merged cell. Steps read `open_area`, `pieces`, `runs`, `holes`, `unused_holes` and `unused_overrides`; `geometry` counts the frame members and their volume (each run, trimmed at the ends the hole did not make); the number of panels is `count(pieces(g))`.

A grid inside one cell (proposal 0031) — `objects/grid-subgrid.json` (same fixture and wall as the empty cell): a 2 x 2 grid in one cell, an empty sub-cell, a sub-grid over a merged cell, invalid edits, and the later edit on a cell winning in either order. Steps read the cells, the inner segments (after the 22 of the main grid) and `unused_overrides`. `layout` with `sections` — `feel/cases.json`, `layout-sections-*`: rows of different heights, the `break` line, index numbering, sections that do not add up, a length of 0, and `sections` with `pattern` or `within`.

Holes on a polygon surface (proposal 0032) — `objects/grid-holes-face.json` (fixture `examples/grid/polygon-wall`, which now has the slot `holes`; no members): a face that is a rectangle gives the results of the baseline wall (a door, a hole that is a cell, a hole cut at the edge), a gable with a door, a hole cut by the sloping edge (two pieces, runs of the transom and of the edge member), invalid holes outside the polygon, and a leaning face where v is the slope distance. Steps read `open_area`, `pieces`, `runs`, `holes` and `unused_holes`.

Rotate about any axis (proposal 0020) — `objects/rotate-axis.json` (fixture `examples/transforms/rotate-axis`: a leaf 1 m wide, 0.1 m deep and `height` high, 2 m by default, turned as A, with B cut away from it; the parameters pick the case): the default unchanged, an axis of any length, a top-hung sash opened and cut, the other way, the opposite axis, an angle of 45°, two turns that add up, and three refusals (an axis with no direction, a 2D centre, a 2D region).

Roof planes over any boundary (proposal 0034) — `objects/roof-planes.json` (fixture `examples/roofs/roof-planes`, a box that stands for an object; the cases are step expressions over the roofs of given boundaries): the gable 10 × 6 m at 30° (ridge 10 m at 1.732 m, two slopes of 34.641 m², two gable walls), the hip (ridge 4 m, four hips of 4.5826 m, 69.282 m² in all), the hip on an L with arms 4 m wide (73.901 m², one valley of 3.0551 m), 30° on the long sides and 45° on the short sides, a T (two valleys, ridges that meet), a hip cut off flat at 1 m (a top of 16.574 m²), a clockwise boundary and the cases with no roof (`null` and its problem). The area of every roof is the plan area over cos θ.

A flat face as a part (proposal 0033) — `objects/face-flat.json` (fixture `examples/faces/flat-face`; the parameters `mode` and `with_solid` pick the case): a rectangle in `xz` (1.5 × 2.4 m: `kind` `face`, area 3.6 m², normal +y, no volume), with a circular hole (3.6 − π · 0.2²), an arch outline (1.5 + π · 0.5² / 2 from the true arc), an arch with a round hole, rectangles in `xy` and `yz`, a region of two parts (two faces), a face moved, turned and mirrored (the normal follows), a solid beside a face (the volume is the solid's), and five refusals that name the step (`extrude` of a face, a face as the body or as the cutter of a `difference`, a region with no area, a region in the `profile` plane). A geometry item with `kind: "face"` gives `faces` (count), `area` (sum of the exact areas, relative `tolerance`) and optionally the `normal` of the first face (1e-9).

Supports behind the panels (proposal 0030) — `objects/grid-supports.json` (fixture `examples/grid/stick-wall` with the slot `supports`, on a straight wall of 6 m, 3.3 m high, and a wall of two runs, 6 m and 3 m): uprights every 1.2 m or less, with the ends, behind and in front of the surface, shifted along (inside, past the end and below 0), the turn of the profile (90°, −90°, 360°), level members and their turn, two rules, two runs, invalid rules (`unused_supports`) and edits by id. Steps read `g.supports`, `g.unused_supports` and `g.unused_overrides`.

Supports cut at openings (proposals 0030 and 0029) — `objects/grid-supports-holes.json` (same fixture and wall; the fixture's own geometry is unchanged): a wall without holes (one run each), uprights under a door, cut through (no runs), split by a window, on the edge of a hole, level members across a door, behind the surface, a hole below `base`, a hole at the wall's start with `ends`, a second run of the baseline (upright and level), and an edit that removes a cut support. Steps read `runs` of each support and `support_runs(g)`.

Cases cover: the defaults, every predefined type, every option of every choice parameter, every boolean flipped, every variant in the object's layer files, every rule set (alone and with each variant), and hand-picked cases (L-shaped walls, a slab with a hole, a sloped beam with extensions, a stair under a rule set, an arched opening, a slab opening).

## Wall meetings — `joins/*.json`

Walls given to the engine's wall join, with optional overrides (proposal 0009), and the plan areas that come back. A file has `tolerance` and `cases`. A case: `id`, `walls` (each `path`, `thickness` centred on the path, `layers` front to back as `thickness` and `function`; all walls the same height), `overrides` (each `wall` as its position in `walls`, `end` `start` or `end`, `kind` `automatic`, `none`, `mitre` or `butt`) and `expected`: `area` (plan area of each wall's shape), `shared` (`[i, j, area]`: the area shape *i* and shape *j* share), `layer_area` (plan area of each layer of each wall, in the layer order), and `meetings` (`[wall, end, other, kind]`). A case with `same_as: "no overrides"` must give exactly the result of the same walls without overrides.

Layers that wrap (proposal 0010) — `joins/layer-wrap.json`: a 5 m wall with layers of 15, 200 and 15 mm and an empty 1 m opening in the middle; for each case the `wrap` value of the first and the last layer and the plan area of each layer (`expected`, 1e-9 m²) or their total (`sum`). Heads, sills and frames — `joins/layer-wrap-sections.json`: the same wall, 3 m high, with voids given along it (`x`) and up it (`z`) and an optional `frame` range across it; `view` `section` gives the area of each layer in a vertical section at x = 2.5 (returns under the head, over a sill, none for a void that reaches the base, stopping on a frame), `view` `plan` the plan area of each layer (returns stopping on a frame, two voids closer than a return); tolerance 1e-9 m².

The wall top line (proposal 0019) — `joins/top-line.json`: walls of the fixture `examples/walls/top-line-wall` (each with `values`, `path` and `top_line`) and openings of the `IfcOpeningElement` template placed in them (`wall`, `at` the distance of the centre along the path, `width`, `height`, `sill`). Expected: `volume` of each wall's exact solid (1e-9 m³) and `notes`, for each wall the pieces of text its notes must contain (an empty list: no notes). Cases: the rows of the proposal's table, the gable with an opening under the line, an opening cut off by the line, an L with a sloped wall, a bent path with a line that climbs through the bend (flat top and a note), a bent path with a line level over its bends (proposal 0024, parts 1: an L and a U; their volume is the thickness times the area under the line along the path), a T under a lower top. The quantities and checks of the fixture are in `objects/wall-top-line.json`.

Bottom lines and top faces (proposal 0024) — the same files: `joins/top-line.json` gives a wall's `bottom_line` as well, and sets the face by the values `top_face_on`, `top_face_height`, `top_face_slope_along` and `top_face_slope_across`. Cases: a ramp, a stepped footing, a gable on a ramp, a footing below the base, a bottom line above the top, one that runs backwards, an opening below the bottom line, and walls under a face across, along, with a flat top, with a top line, with an opening and with a slope that is too steep. On a bent path (proposal 0024, the second part): a bottom line level over the bend and one that climbs through it (flat bottom and a note), a top line and a bottom line together, and a face across, along, in both directions and under a flat top (the volume is the integral of the lower of the plane and the top over the plan shape). The quantities and checks are in `objects/wall-top-line.json`.

Rounded corners (proposal 0026) — `joins/rounded-corners.json`: walls of the class template `IfcWall` (three layers of 0.1 m, 3 m high) along a `path` of lines with a `corner_radius`; `openings` of the `IfcOpeningElement` template placed `from` the `start`, the `end` or a `vertex` of the path. Expected: the `length` of the path as rounded, the `volume` of the wall's solid (1e-6 m³, openings cut), `notes` (a radius that did not fit names its vertex), `layer_area` and, for each opening, its `distance` along the rounded path and `point` in plan. Cases: the issue's L with a radius of 1 m, a radius of 0 (the mitred corner), a radius that is too large, two corners on a short line, and doors and windows placed from the start, a vertex and the end with a radius of 0 and 1 m.

Cuts between elements (proposal 0011) — `joins/cuts.json`: elements made of rectangular layers between two heights, passed in the order given, optional `whole` pairs, and the volume of each layer after the cuts. A roof against a slab (`roof-against-slab`, in both orders): only finish against finish is cut, and the roof keeps it. Sloped parts — `joins/cuts-sloped.json`: the same form, and a layer may have `slope` `[gx, gy]` (its bottom and top are planes through the heights of `z` at the corner `x[0]`, `y[0]`; its sides are vertical): a sloped slab through a wall (both orders), a sloped roof on a flat slab, a sloped roof through a wall (both stay whole), two sloped slabs.

Drawings of cuts (proposal 0011, §4 "Joins merge by material") — `joins/cuts-drawings.json`: elements as in `cuts.json`, each layer with a `material`; after the cuts, a section (`x = c` or `y = c`) or a plan (`z = c`) cuts the layers, and regions of the same material merge. `expected.regions` gives, per material in name order, the area of each merged region, largest first; `expected.lines` the total length of cut lines drawn, each shared line once (relative 1e-6). Cases: a wall core and a slab, a beam under a slab, a column in a wall and two overlapping slabs, each with the same and with different materials. Finishes of different materials that stay whole and overlap are left out: the spec does not say how they are drawn.

## IFC property sets — `ifc/property-sets.json`

Proposal 0022: each name listed in `opo::ifc.property_sets` takes its value from the expression at `bsi::ifc::prop::<name>` in `opo::ifc.properties` first, then from the parameter of that name; a `null` value, or a name with neither source, is not written, and a set left empty is not written. A case: `id`, `object` (a fixture folder relative to the file), optional `values` and `note`, and `expected`:

- `property_sets`: for every set the object lists in `opo::ifc.property_sets`, the properties written in the IFC file, each with its `value`, its IFC `type` and `enumerated: true` for a value of an enumeration (`IfcPropertyEnumeratedValue`). The set must hold exactly these; a listed set the case leaves out must not be written. Other sets (the parameter set, `Pset_….<Property>` keys) are not compared.
- `check_warnings`: pieces of text that `opo check` must warn about for the object (`Set.Name` of a listed name with no source); an empty list: no such warning.

Types are those of the IFC 4.3 property set templates (proposal 0022 §3), so a writer runs these cases with the templates. The file's `host.thickness` is the thickness of the one-layer wall a door or window is written in (0.115 m, the example door's own default, so its values are those of `objects/door-single-swing.json`); other objects are written on their own. Values to 1e-9 (relative above 1). Cases: the example door at its defaults, with a block frame (no casing written), with a threshold and with the UK flush leaf of 35 mm; and the fixture `examples/property-sets/lookup-order`, whose names each have one source (a formula, a parameter, or none) and whose second set is empty until a value is given.

## Fixtures

The fixture objects live in `fixtures/`, at the paths their ids name (`opo-format.org/<path>` resolves to `fixtures/<path>`). They are frozen copies of the prototype door and class templates; the maintained objects are in the library repository.

| File | Object | Cases |
|---|---|---|
| `door-single-swing.json` | `fixtures/examples/door/single-swing-door` | sizes for four markets × ISO 21542 / ADA rule sets |
| `template-*.json` | `fixtures/library/templates/<IfcClass>` | the nine class templates |
| `grid-stick-wall.json` | `fixtures/examples/grid/stick-wall` (with `mullion` and `panel`) | proposal 0001: default, joins, module, overrides, sloped face |
| `curve-arc-stair.json` | `fixtures/examples/curves/arc-stair` | proposal 0015: treads from `sub_curve` and `band` along an arc walkline, a waist slab by `revolve` with `rise`, a helical handrail, a spiral tread; refusals (a tread beyond the walkline, a climb that overlaps itself). `curve-arc-beam.json` also checks the exact volume of sweeps along lines and arcs (`exact: true`) |
| `linear-cuts.json` | `fixtures/examples/linear/cut-beam` | proposal 0008: a beam with square, sheared (plane, vertical, horizontal) ends and a mitred bend; refusals (a cut normal 85 degrees from the path, a bend sharper than 150 degrees) |
| `linear-arc-cuts.json` | `fixtures/examples/linear/cut-arc-beam` | proposal 0025: a beam on a quarter circle with square, vertical and plane end cuts (the volume is unchanged for a plane through the radial line, to 1e-6), an arch on a level springing (`start_cut: horizontal`, 0.167548 m³), a vertical tangent; refusals (a normal 85 degrees from the tangent, a cut along the tangent, a vertical cut on a vertical tangent, a spline end) |
| `wall-top-line.json` | `fixtures/examples/walls/top-line-wall` | proposal 0019: side area, volume and highest point for a flat, gabled, stepped and sloped top; checks for a bent path, a line that stops short, points that run backwards |
| `solid-difference-sloped-slab.json` | `fixtures/examples/solids/sloped-slab` | proposal 0017: a sloped slab (loft) with a hole cut straight down, plumb, square and level low edges, a round hole; exact volumes |
| `grid-polygon-wall.json` | `fixtures/examples/grid/polygon-wall` | proposal 0014: a gable, a leaning surface, a convex face of five corners, cut ends at sloping edges, panel insets of any corner count, refused faces |
| `roof-planes.json` | `fixtures/examples/roofs/roof-planes` | proposal 0034: slopes, ridges, hips, valleys and gables of roofs over polygons; flat tops; refusals |
| `face-flat.json` | `fixtures/examples/faces/flat-face` | proposal 0033: flat faces with no volume: area, normal, holes, arcs, moves, refusals |
| `grid-holes-face.json` | `fixtures/examples/grid/polygon-wall` | proposal 0032: holes on a polygon surface, in the frame of the face |
| `ifc/property-sets.json` | `fixtures/examples/door/single-swing-door`, `fixtures/examples/property-sets/lookup-order` | proposal 0022: property set values from `opo::ifc.properties` first, then parameters; types from the IFC 4.3 templates; names with no source |

When objects move to the library repository (migration phase 4), the fixtures stay here as copies under `conformance/fixtures/`.
