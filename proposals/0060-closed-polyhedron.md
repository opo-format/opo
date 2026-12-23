---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/opo-rs#369"
spec_version: "0.2"
---

# 0060. Flat-faced solids handed over as one closed solid, on request

**Decided by the coordinator under the maintainer's standing delegation, approved 2026-12-23** (Lourenço: "your decision count as mine the owner"), not by the maintainer himself. This text replaces the first version of 0060, a recipe step `polyhedron(faces)`, which opo#213 took out of the standard. Stage 2: the spec text (§4.5, §7), the conformance cases and the engine follow it.

## What Curva Lite asked for (opo-rs#369)
"A closed convex or convex-decomposed solid cut by flat planes, such as a sloped slab cut by a roof, cannot be described exactly unless it is a difference, and a Rhino boolean on it fails." It requested a body that carries faces. The problem behind it is that the difference fails in Rhino. This design fixes the problem, not only the carrying.

## How it works today
A slab cut by a roof arrives as a `difference` body: a minuend and a cutter. The application must do the boolean itself. The engine already cuts flat-faced solids exactly inside (`convex.rs`: convex pieces, clipping by planes, volumes from the faces).

## What changes
1. **An evaluation option** `flat_solids: "as_given" | "closed"`. Default `as_given`: nothing changes for any existing application or file.
2. With `closed`, the engine looks at each `difference` or `union` body. If **every face of every operand is flat** (extrusions of straight-edged loops, boxes, and such bodies moved, rotated, mirrored) the engine works out the result itself and returns **one polyhedron body**: a closed solid of flat faces, exact.
3. If any face is curved, or the engine cannot do the cut exactly (for example a loft whose faces are not flat), the body **stays a difference** and the evaluation says so, naming the body and the reason (an entry in `Evaluation.warnings`). Nothing is approximated and nothing is meshed (decision 0029).
4. **No `polyhedron(faces)` recipe step.** An author cannot type faces into an object. The polyhedron body exists only as the engine's output. (If someone has a real case for typing faces, it is a separate proposal.)

## The polyhedron body
`Body::Polyhedron` (`#[non_exhaustive]`, so a `match` with a catch-all still compiles). A list of faces. Each face has one **outer loop**, counter-clockwise seen from outside, and zero or more **inner loops** (holes), clockwise seen from outside, all in the face's plane and inside the outer loop. Metres.

**Holes (fixes the contradiction in the first text).** A face with an opening, such as a slab's top with a stair hole, is one face with an inner loop. There is no bridge edge. Closure is counted over all loops of all faces: each directed edge a→b must have its reverse b→a in exactly one other loop. Two loops of the *same* face may not share an edge.

The result is valid by construction; the checks (flat within 1e-9 m, closed, outward, volume above 1e-12 m³) are made on the output and a failure is an engine error, not a silent repair.

**Volume:** divergence theorem, one third of the sum over faces of p·A (outer loop area vector minus the inner loops'). **IFC:** an `IfcFacetedBrepWithVoids` is not needed; a face with holes is written as `IfcFaceBound` loops on one `IfcFace` (outer bound plus inner bounds), inside an `IfcFacetedBrep`. Same orientation as the faces.

## Existing files
None change: the default is `as_given`. A file evaluated with `closed` gets the same volumes as before (tested), only a different body kind.

## Conformance (hand-computed)
`conformance/objects/flat-solids.json`, fixture `examples/solids/flat-solids`. Every case also runs with the option off.
With `flat_solids: closed`:
1. Box 2×2×1 minus a box 1×1×1 at one corner: closed polyhedron, 3 m³ (L-shaped faces).
2. Slab 4×4×0.2 m cut by a plane through a roof sloping 30 degrees: volume by hand from the wedge, exact to 1e-9.
3. Slab with a 1×1 stair hole through it: top and bottom faces each have one inner loop; 3.0 m³ for a 4×4×0.2 slab (3.2 − 0.2).
4. A union of two boxes sharing a face: one polyhedron, no face where they join, volume sum.
5. A difference with a cylinder cutter: stays a difference, warning names the body.
6. Same objects with `as_given`: unchanged bodies.

## Questions settled
1. A union or difference of **curved** operands never becomes a polyhedron.
2. The option is named `flat_solids`.

## Open question
Curva Lite should confirm that this solves its Rhino case (one question to its maintainers).

## Four cases, settled (2026-12-23, approved by the coordinator)

1. **Coplanar pieces are merged.** The engine cuts by convex pieces. In the result, faces in one plane that touch (share an edge of positive length) become one face (with inner loops where needed), and points in the middle of a straight edge are removed: only real corners stay as vertices. So a flat top is one face, and no edge ends halfway along another edge. Closure is checked on the merged result. Case: slab cut by a roof plane leaves a top of one face, not several.
2. **The cut splits the solid in two (or more).** The application gets one closed polyhedron per connected piece, as separate parts of the same item, with the same material and category, in a fixed order (by the lowest corner: x, then y, then z). Connected means sharing a face area of positive size. Case: a beam-shaped slab with a full-width slot: two polyhedra, volumes by hand, sum equals the volume of the difference.
3. **Nothing is left.** The body stays the difference, as today: its exact volume is 0 and nothing is returned as a polyhedron. No warning (it is not a failure). Case: a box minus a larger box: volume 0, body kind difference.
4. **Pieces that touch only along an edge or at a corner** (library#302). Such pieces are separate polyhedra (case 2's rule: connected needs a shared face area). Each is closed on its own, so no edge is shared by four faces inside one solid and nothing is refused. Case: a slab with two holes touching at one corner (library#302): the slab is one polyhedron whose two inner loops touch at a point; this is allowed (an inner loop may touch another inner loop or the outer loop at a single point); and two boxes that meet along one edge, united: two polyhedra, sum of volumes.

Volume check: with the option on, every volume equals the volume without it (to 1e-9 relative). This is tested on every library object and its options.

## Notes from writing the spec text (stage 2)
Three points the text above leaves open were settled in the spec; each follows from the cases.
1. **A union is a `union` step.** In a recipe, `union` of solids is a collection of separate solids, not a body. With `closed`, the solids of one `union` step are taken together as one union body (the space two share counts once). A collection made another way, such as `for_each`, stays a list of separate parts. A union body inside another body (from the list of added solids, proposal 0047) is taken as it is.
2. **Closure along an edge where the solid touches itself.** Two holes of a slab that touch at a corner (case "corner-touch holes") share one vertical edge between four side faces. The rule "each directed edge a→b has its reverse b→a in exactly one other loop" cannot hold there, so closure is counted by number: for every pair of points, as many loops run a→b as b→a. Along an ordinary edge that is one each, as before; two loops of one face still may not share an edge.
3. **Nothing left** is "as today": a recipe `difference` with nothing left already gives no solid. The case says: no solid, exact volume 0, nothing as a polyhedron, no warning.
