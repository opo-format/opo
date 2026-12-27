# Upgrading the engine: from the first pins to opo-rs 0.6.3

Non-normative guidance for applications that use `opo-engine` (Curva, a Rhino plug-in). It says what stops compiling, what quietly behaves differently, and what has become possible since an application pinned an early `opo-rs` commit. It was written from Curva's pin of 21 December 2026 (a commit after 0.1.0, before 0.2.0), checked against `opo-rs` 0.3.0 and 0.4.0 (published; the changelog in `opo-rs` lists every breaking change, including ones in `opo-ifc` that this guide does not repeat).

**Known fault in 0.4.0: go to 0.5.0.** In 0.4.0 `Body::exact_volume` counts the shared space twice when a body that is already a difference is cut again by a cutter that overlaps the first cutters (opo-rs#305). The volume comes out too small; geometry is not affected. 0.5.0 fixes it. Where one of the overlapping cutters is curved, `exact_volume` now returns an error instead of a number: handle that answer (for example, measure the body in pieces). 0.5.0 also adds a field `warnings` to `opo_recipe::Evaluation`: end a struct literal with `warnings: Vec::new()`. Curva and Curva Lite should pin 0.5.0 directly and not stop at 0.4.0.

**Take 0.6.3 (or later), not 0.6.0.** If you write IFC, 0.6.3 matters: in 0.6.2 and earlier a wall under a pitched roof could be written with a needless vertex in its outline, and other programs (IfcOpenShell's OpenCascade kernel, and so possibly Rhino or Revit) read it as a wall 6 m high instead of its true height. The file was valid and the engine's volumes were right; the picture elsewhere was wrong. 0.6.3 (opo-rs#477) writes the outline cleanly. Write your IFC files again after upgrading.

**About 0.6.2 and 0.6.0.** 0.6.1 and 0.6.2 are patch releases of 0.6.0: change the version number, nothing else. 0.6.0 has a fault: arched and round door and window casings on curved walls are not fitted to the wall (fixed in 0.6.1). 0.6.1 also counts the space shared by the members of a `union` once, so volumes and weights of objects whose union members overlap come out smaller than before (door 0.5 %, window 2.8 %, cable-carrier fitting 20 %). 0.6.2 adds the evaluation option `flat_solids` (below).

**Upgrade once, to 0.6.x (0.6.2 or later), and skip 0.3.0, 0.4.0 and 0.5.0.** 0.6.0 is the version that closes the remaining public types and long argument lists (`#[non_exhaustive]` with `new` and `with_*` builders; `SceneInput` for the scene builders; `HostedInput` and `SvgOptions` for the drawing functions), so that later additions no longer break a build. Going from 0.5.0 to 0.6.0 needs only the changes in the table "From 0.5.0 to 0.6.0" below; the changelog in `opo-rs` has a **Do:** line for each.

**Earlier text, still true:** **Upgrade once, to 0.5.0, and skip 0.3.0 and 0.4.0.** 0.4.0 is the version that makes the types applications read `#[non_exhaustive]`, so that adding a field or a variant later no longer breaks an application's build. Moving to 0.3.0 first means two breaking upgrades instead of one.

Nothing here changes the standard. The behaviour is defined by the spec and the conformance suite; the engine's API is not part of the standard and can change between 0.x versions.

## How to choose a version

- Prefer a published version (`opo-engine = "0.3"`) to a git commit. Every crate is on crates.io from 0.1.0 (opo-rs issue 71).
- Keep the library's `opo-version` and the engine in step: a library built with a newer `opo` can use features an older engine does not know. Rebuild the objects you ship with the same `opo` version you link.
- A newer engine reads objects built for an older one. The other way round is not promised.

## What stops compiling

These are the only breaking changes between 0.1.0 and 0.4.0 in the parts Curva uses. Everything else in `opo-engine`'s public API was added, not changed.

From 0.4.0 these types are `#[non_exhaustive]`: `Placement`, `Scene`, `SceneWall`, `WallSection`, `SceneObject`, `SceneElement`, `CutPart`, `DrawingItem`, `Parameter`, `SlotInfo`, `Frame`, `Anchor` and `Body`. You cannot write one of them out in full or match it without `..`, and a `match` on `Body` or `Anchor` needs a catch-all arm. Adding a field or a variant is then no longer a breaking change.

**The catch-all arm must report, not skip.** If your `match` on `Body` meets a variant it does not know, tell the user which part could not be built (an error or a message), the way the IFC writer in `opo-rs` does. A silent `_ => {}` makes the part vanish from the model without a word.

| Change | What breaks | What to do |
|---|---|---|
| `Placement` has new fields: `from` (where `at` is measured from: the start, the end or a drawn vertex, proposal 0026) and `width` (the chord of an opening in a wall along an arc, proposal 0013) | A `Placement { … }` written out in full no longer compiles | Build it with `Placement::new(object, wall, at)` and chain `.with_height()`, `.with_offset()`, `.with_from()` and `.with_width()` for what you use. A placement you already hold can still have its fields set |
| `Scene` has a new field `elements` (slabs, columns and the like, cut against the walls, proposal 0011) | A `Scene { … }` written out in full, or matched without `..` | Match with `..`; do not build a `Scene` yourself (from 0.4.0 you cannot) |
| `SceneWall` has new fields `cut`, `section` and `notes` | The same, for `SceneWall { … }` | Match with `..` |
| `Body` has three new variants: `Revolution`, `Loft` and `Face` | A `match` on `Body` that lists only `Extrusion`, `Union` and `Difference` no longer compiles | Add an arm for each (see the next section), and a catch-all that reports |

Decision 0029 still holds: the engine hands over exact geometry only. What changed is that more of it now has an exact form.

## The new `Body` variants

Since 0.2.0 the engine gives exact solids for sweeps along lines and arcs, revolves with a rise, lofts through two or more sections, and flat faces. A library object that uses them returns them in its model. An application that skips an unknown variant loses those parts silently, so do not use a catch-all that returns nothing.

| Variant | What it is | How an application builds it |
|---|---|---|
| `Revolution` | A profile turned about an axis, with an optional rise | The kernel's revolve; for a rise, a helical sweep or the kernel's nearest exact form |
| `Loft` | A solid through two or more sections | The kernel's loft; `loft_faces` lists the caps and patches if you build it face by face |
| `Polyhedron` | Deprecated (0.6.0, by mistake; not in the standard): a closed solid of flat faces typed in by an author. Use `flat_solids` instead. A closed solid of flat faces (proposal 0060), each a counter-clockwise loop seen from outside | The kernel's solid from faces (sew the faces into a shell). It is not cut by a `difference` yet |
| `FlatSolid` | A closed solid of flat faces handed over by the engine on request (proposal 0060, 0.6.2): each face has an outer loop counter-clockwise from outside and inner loops for holes | The kernel's solid from faces. Switch it on with `Context::new().with_flat_solids(FlatSolids::Closed)`; the default `as_given` changes nothing. A cut of flat-faced solids then arrives as one closed solid per piece instead of a `difference`, which is what a kernel whose boolean fails on thin or touching solids needs. A curved face keeps the `difference` and a warning |
| `Face` | A flat face, not a solid, kept as one part (proposal 0033) | A planar face. It has an area and a normal (`face_area`, `face_normal`), and no volume |

`Body::is_face()`, `Body::face_area()` and `Body::face_normal()` tell a face from a solid, and `Part::kind()` names what a model part is. An application whose kernel cannot build a variant should say so for that part, not drop it.

## What behaves differently

- **Layer solids are left out of the model** (decision 0031, 0.4.0). A representation item with `role: layer_solid` is no longer in `Evaluated::model`, so not in the 3D shape either; read it with `Evaluated::layer_parts` if you want it. Wall layers stay a hatch (decision 0028).
- **Layers wrap round openings and free wall ends** (proposal 0010). `SceneWall.layers` still holds the finished plan areas, but a finish layer may now turn into the reveal of an opening instead of stopping square. A drawn section across a wall comes from `SceneWall::section(at)`.
- **Cuts between elements** (proposal 0011). `build_scene_with_elements` takes slabs, columns and the like and decides, layer by layer, who keeps shared space. The parts that remain are in `SceneWall.cut` and `Scene.elements`. `build_scene` alone does not cut them.
- **Walls under a roof or a slab** (proposals 0019, 0024). A wall can take a top line, a bottom line or a top face. Where the engine cannot use one, it says so in `SceneWall.notes`. Show these notes to the user.
- **Wall joins can be overridden per wall end** (proposal 0009): `build_scene_with_joins` takes a `JoinOverride` for each end: none, mitre or butt. This replaces any workaround that lengthens or shortens a wall in the application to get a square end.
- **Walls along arcs** (proposal 0013), first slice: they join with other walls and take openings on their chord. Free curves are not done.
- **Roof planes** (`roof_planes`, proposal 0034) and **rounded corners on paths** (proposal 0026) are new in the formula language; objects that use them need this engine or a later one.

## What an application no longer needs to work around

Each point below was asked for by an application. The issue is closed on GitHub; read it for the release that has it.

| Asked for | Where |
|---|---|
| The storey height and the plan cut height given to `evaluate` | opo-rs 66 |
| Plan symbols that match OPO's plan, and the parts to leave out of the cut | opo-rs 65 |
| Finished layer areas, not "band minus opening" trees | opo-rs 68 |
| Placement with a height and an offset across the wall | opo-rs 77 |
| Loading an object type from memory, not only from a folder | opo-rs 72: `Library::load_bytes(name, bytes)`, already in the early pins. An application that ships built-in objects needs no temporary folder |
| Plan areas that carry their own material key (a door's open leaf hatched with the leaf's material) | Already in the early pins: `DrawingItem.material` on each plan item, so no need to guess it from the leaf |
| Hinge and swing flips that mirror the geometry | opo 48 and decision 0030 |
| Joins that choose mitre, butt or none | opo 69, proposal 0009 |
| Cut ends and mitred bends of beams and other swept members | opo 55, proposal 0008 |
| Sloped slabs, balanced winders, spiral stairs, railing place and spread, space (room) template | library 145, 146, 156, 141 |

Still open and tracked: curved walls on free curves (opo 70), curved slabs, beams, railings and curtain walls (opo 65), curtain walls that lean (opo 67), the full table of who cuts whom (opo 68), and an IFC writer for slabs, columns, stairs and several storeys (opo-rs 118).

## From 0.5.0 to 0.6.0

The Rust API changes (below), and so do some results, because 0.6.0 also holds the engine fixes made since 0.5.0. They are listed in the next section. A type marked `#[non_exhaustive]` can still be read field by field, and a value you hold can still have its fields changed, but you can no longer write it out as a struct literal or match it without `..`. Build it with `Type::new(..)` and the `with_*` methods.

| Before (0.5.0) | After (0.6.0) |
|---|---|
| `Info { name, ..Info::default() }` | `Info::new().with_name(name)` (see the `Info` builders in the changelog) |
| `build_scene_with_elements(walls, objects, others, lod, joins, whole)` and `build_scene_with_areas(..)` | `build_scene_with(&SceneInput::new(lod).with_walls(walls).with_objects(objects).with_others(others).with_joins(joins).with_whole(whole))` |
| `build_scene(walls, objects, lod)` | unchanged |
| `hosted_view_svg_side(..)`, `elevation_svg_side(..)` | `hosted_view_svg(..)` and `elevation_svg(..)` with `SvgOptions::new(scale).with_side(..)` |
| `Input { values, inputs, context }`, `Evaluation { .., warnings }`, `Part { .. }`, `JoinOverride { wall, end, kind }` as literals | `Input::new().with_values(..).with_inputs(..).with_context(..)`, `Part::new(..)`, `JoinOverride::new(wall, end, kind)`; `Evaluation` is read-only |

### What you will see differently (results, not the API)

These are in 0.6.0 and were not in 0.5.0. A file that does not use the feature is unaffected.

- Walls: the corner between a curved and a straight wall ends where the two faces cross (opo-rs#334). A wall that comes back to its start joins at its closing corner (#329). A wall near an arc wall without touching it is no longer refused (#330). A round wall joined by side walls is arcs and lines again, not thousands of short lines, in the drawing and in IFC (#367). Openings in curved walls are cut along the chord in plan (#346).
- Doors and windows on curved walls: casings and sill boards follow the faces of the wall (#372, #385, #387).
- Volumes: a round hole over another cut loses only what is left (#361), and a cutter that is itself a difference takes out only what it holds (#388). Volumes of such parts change to the right number.
- Drawings: the cut face hides the edges behind it (#351); edges on the outline of a cut are not covered by it, so posts and balusters show in plans (#358); one outline where same-material parts touch in a section, and no layer lines on a jamb (#370); smooth round parts such as rails and balusters are drawn by their outline (#380).
- Sections: `opo section` draws free objects, curved, hollow and joined parts, and says what it leaves out (#393, #396, #401).
- IFC: round walls are written as arcs (#367); IfcSpace objects keep all their attributes (#409); void and part names for ceiling objects (#354, #359, #400).
- Added solids in a wall are cut with their host (proposal 0058, #379).
- Speed: a big building exports in about a second and the pavilion in 4 seconds (it took about 7 minutes with an early 0.6 build); a floor of 700 walls draws in about half the time.

## Former names of a setting (proposal 0074, not yet in a release)

A library object may list `aliases` (former names of a setting), `option_aliases` (former options of a choice) and, on the object, `retired_names`. An engine that does not know these fields **refuses** the object: loading stops with `unknown field `aliases``, `opo build` stops with an error, and a built object file fails the same way. It does not ignore the field and carry on. So an application must move to the engine that reads them **before** the library uses one, and the library's `opo-version` pin moves first. Library maintainers add no alias before the applications named in the release notes have upgraded.

What to do in the application:

1. Move the engine pin. Nothing needs to change if you do not use the new calls: an object without these fields behaves exactly as before.
2. Keep passing saved values as they are, by the names in the file. The engine reads a value stored under a former name as the value of the current setting, in an instance, a variant, a nesting object, the `values` of a grid override and `opo render --values`.
3. Read `Evaluated::renamed()` (or call `Object::read_values(values)` without evaluating). It lists `{alias, name}` and `{option_alias, option, name}` for what was translated. Rewrite the saved values with the current names at the next save, **only** when the saved file also refers to an object version that declares those names. If the file refers to an older version, leave the old names. Keep reading old names for as long as you open old files.
4. Show the warnings. `alias_ignored` means two values were given for one setting (the old and the current name) and the current name won; a warning that says a name is retired means the value was dropped because the setting changed its meaning.

## Curva: the exact lines to change

Curva (`crates/curva-architecture`, pinned to opo-rs `8ce8f24`, and the stand-alone `experiments/opo-wall-door`) uses only two things that break on a move to 0.6.0. Curva Lite has no engine code yet. Read from the public repositories on 23 December 2026.

**1. `Placement` struct literals.** Six fields were written out; all with height 0, offset 0 and width none, which are the defaults. Replace every one with the constructor.

| Where | Before | After |
|---|---|---|
| `walls.rs:403` and test helper `walls.rs:961` | `Placement { object, wall: p.wall, at: p.insertion, height: 0.0, offset: 0.0, width: None }` | `Placement::new(object, p.wall, p.insertion)` |
| `corner_heights.rs:221` | `Placement { object: d.object, wall: k, at: .., height: 0.0, offset: 0.0, width: None }` | `Placement::new(d.object, k, ..)` |
| experiment `main.rs:141` and `:254` | `Placement { object: &d, wall: 0, at: 2.0 }` | `Placement::new(&d, 0, 2.0)` |

**2. Exhaustive `match` on `Body`.** `Body` has more variants than the pinned version (`Loft`, `Face`, and later ones such as `Polyhedron`) and is `#[non_exhaustive]`, so every match needs arms for what your kernel can build and a last arm that reports the rest (an error or a message). Do not drop an unknown variant silently: the part would vanish from the model. Places: `convert.rs:68` (`body_with`), `doors.rs:120` (`body_points`), `doors.rs:140` (`uncut_points`), `doors.rs:511` (`in_frame`: move the points of `Loft` and `Face` with the frame, do not return them unmoved) and the experiment's `convert.rs:53`.

`build_scene(walls, placements, lod)` is unchanged and needs no edit. The `Scene`, `SceneObject`, `SceneWall`, `DrawingItem` and `Part` fields Curva reads stay valid.

## A safe order to move

1. Move the pin on a branch. Fix the compile errors in the first table.
2. Add an arm for every `Body` variant, with an honest message for what your kernel cannot build.
3. Rebuild the library objects you ship with the same `opo` version, and run your own checks on them. Volumes and plan hatches of the wall and door should not change; anything that does is worth a look.
4. Turn on the new calls one at a time: joins per end, then cuts between elements, then the section.
5. Report what broke as an issue in `opo-rs`, saying which version you moved from.
