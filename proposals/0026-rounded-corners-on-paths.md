---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/opo#112"
spec_version: "0.2"
---

# 0026. Rounded corners on paths: a corner radius, and openings that keep their place

## Summary

Proposal 0013 lets a wall's `path` be a chain of lines and arcs. It does not say how a user gets a rounded corner from two straight walls, or what happens to a door when the radius changes. This proposal adds a **corner radius** to a path: at a bend between two lines the engine replaces the sharp corner by a tangent arc of that radius (a fillet), and a hosted object is placed by a distance measured from a stated **anchor** on the path, so it keeps its place when the radius changes. A radius of 0 gives today's mitred corner.

## Motivation

opo-format/opo#112 asks for two straight walls that meet at a corner joined by an arc, as Rhino's `Fillet` does. Proposal 0013 already covers a path of lines and arcs with one wall, one set of layers and one set of openings, and faces at a fixed distance from the path (0013 §1 and §2). What it does not cover:

1. **How the arc is made.** An application can compute the tangent arc itself and write the segments, but every application then repeats the same construction, and the radius is not a parameter that an object can show and change.
2. **Openings and the radius.** Changing the radius changes the path length, so a door placed by `t` (a fraction of the length, 0013 §3) moves. The issue asks that it keeps its place.
3. **Too large a radius.** A radius that does not fit between the two lines needs a defined result.

Other users of paths (slab edges, beams, railings, curtain walls, opo-format/opo#65) have the same need.

Test case from the issue: two walls 0.3 m thick and 3 m high, 5 m long each, at 90 degrees, with a corner of radius 1 m along the middle of the wall. The path is 4 + π/2 + 4 m long, so the volume is 0.3 × 3 × 9.5708 = 8.614 m³. The plan is one closed outline without a line across the wall where the arc begins.

## Design

All lengths are metres, angles degrees (decision 0005).

### 1. Corner radius on a polyline path

A `path` made of lines (a polyline) may carry a `corner_radius`: a number, or a list with one number for each inner vertex. A number applies to every inner vertex.

```yaml
path:
  type: path
  corner_radius: 1.0
  segments:
    - { line: { start: [0, 0], end: [5, 0] } }
    - { line: { start: [5, 0], end: [5, 5] } }
```

At a vertex with radius *r* > 0 between two lines at an interior angle θ, the engine cuts the corner by a tangent arc of radius *r*. The arc touches both lines. The tangent points are at distance *r* / tan(θ / 2) from the vertex along each line. The result is a path of lines and arcs as in 0013, with no kink. The user's drawn vertices are kept in the source; the engine derives the arcs. With *r* = 0 (the default) the corner is a corner, mitred as for any bend.

For the test case, θ = 90°, *r* = 1 m: tangent points are 1 m from the corner, the path is 4 + π/2 + 4 = 9.570796 m, and the volume 8.614 m³.

### 2. A radius that does not fit

The tangent length at a vertex must not be more than half of either line meeting there, so that neighbouring arcs do not overlap (two arcs on one line may share the line, each using up to half). If it is more, the engine uses the largest radius that fits and a check warns, naming the vertex. The result is always a valid path.

### 3. Faces and layers

As in 0013 §2: faces and layer lines are exact offsets of the path, and run on without a line across where a line becomes an arc. If an inner offset is as large as the arc's radius, 0013's tight-arc rule applies.

### 4. Hosted objects keep their place

A hosted object may be placed by `at`: a distance in metres along the path, from the **start** of the path, from the **end**, or from a named **vertex**, with `from: start | end | vertex`. The distance is measured along the path, and for the vertex anchor, from the point where the drawn lines meet (the vertex), not from the arc. A distance measured from the start is unchanged by the radius while the object lies on the first line before the arc. An object on the far side of the corner, placed from the end or the vertex, is also unchanged. An object placed by `t` keeps today's meaning (fraction of the whole length).

*Example:* a door 1.0 m wide whose middle is 2.0 m from the start of the first line stays at 2.0 m from the start whatever the radius. A window 1.5 m from the vertex on the second line stays 1.5 m from the vertex.

An object that falls in the arc is placed by the chord rule of 0013 §4.

### 5. Same path for other objects

The `corner_radius` field belongs to the `path` value (proposal 0012 and 0013), so a slab edge, beam, railing or curtain wall baseline that takes a `path` takes it too.

## Drawbacks

- A second way to write the same path (drawn arcs, or radius on a polyline).
- A hosted object placed from the vertex has two ways of being placed, which adds text to the host rules.
- Reduced radius at a large value surprises users; the check warns.

## Alternatives considered

- **Leave it to applications** (compute the arc, write segments). Rejected as the only answer: the radius cannot then be a parameter of an object in the library, and every application repeats the construction.
- **A separate `fillet` operation in recipes.** Possible, but a recipe cannot change the host's openings. A path field serves every consumer.
- **Per-vertex arcs drawn by the user with a chosen centre.** Already allowed by 0013; it is the output of this proposal.

## Conformance tests

New fixtures under `conformance/`, tolerance 1e-6:

- **Issue case:** L of two 5 m lines, *r* = 1 m, 0.3 m thick, 3 m high: path length 9.570796 m; volume 8.614 m³; plan is one closed outline with no line across the wall at the tangent points.
- ***r* = 0:** same L, mitred corner, same result as today.
- **Radius too large:** *r* = 10 m on the same L: the engine uses the largest fitting radius; the check warns.
- **Two corners on a short line:** two radii that together need more than the line: each reduced, no overlap.
- **Openings:** a door at 2.0 m from the start; change *r* from 0 to 1 m: the door's middle stays at 2.0 m from the start. A window 1.5 m from the vertex stays 1.5 m from the vertex.
- **Layers:** three layers of 0.1 m: layer areas follow the exact arcs (as in 0013).

## Implementation notes (stage 2)

First slice, built in `opo-rs` with `conformance/joins/rounded-corners.json`:

- `corner_radius` (a number or a list) on a `type: path` of lines, with the fillet, the reduced radius and the tangent length of §1 and §2. A reduced radius is reported as a note on the wall naming the vertex (the engine says so, as for the top line); a check in a class template may read the same fact later.
- Hosted objects get `from: start | end | vertex` with a vertex number (§4). `start` is the distance along the rounded path, as before. `t` is not part of this slice.
- A wall along a chain of lines and arcs takes openings by the chord rule of 0013 §4, where it is not joined to other walls: the layers are the exact layers less a strip for each opening.
- Closed paths: the rule is written and the fillet is built, but a closed path of walls other than a circle waits for 0013 (the band of a closed path). No conformance case yet.
- Layers wrap and joins with other walls on a path with arcs stay as in 0013.

## Open questions

1. **Per vertex or one value.** *Recommendation: both: a number for all, a list for each inner vertex.*
2. **Anchor names.** Is `from: start | end | vertex` enough, or should a hosted object name a segment? *Recommendation: start, end and vertex; segments can be named later.*
3. **Closed paths.** The first vertex of a closed path has two neighbours and gets a radius like any other. *Recommendation: yes.*
4. **Relation to 0013.** This proposal depends on 0013 (the path of lines and arcs). It should not be decided before it. *Recommendation: accept 0013 first.*
