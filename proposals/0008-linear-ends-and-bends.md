---
stage: 1          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/opo#55"
spec_version: "0.2"
---

# 0008. Linear members: cut ends and mitred bends

## Summary

A linear member (beam, column, member, rail) can have each end cut square, vertical, horizontal or by a plane. A `sweep` along a path with bends mitres the pieces at each bend, so they meet without overlap or gap. With these, an application can make two beams meet cleanly by giving each the plane of their joint.

## Motivation

Curva Lite found that the `linear` archetype lists `end_cut` (square, mitre or angle) in `spec/objects/archetypes.md`, but the `IfcBeam` and `IfcMember` fixtures have only `start_extension` and `end_extension`. A `sweep` makes one square prism for each segment of the path, so the pieces of a bent path overlap or leave a gap at the bend (opo-format/opo#55).

## Design

### End cuts

The `linear` archetype gets, for each end, a choice and a direction:

- `start_cut` and `end_cut`: `square` (default), `vertical`, `horizontal` or `plane`.
- `start_cut_normal` and `end_cut_normal`: a vector `[x, y, z]` in the member's own coordinates, used only when the cut is `plane`. It points out of the member.

The cut plane passes through the end of the path, after `start_extension` or `end_extension` is applied. The member keeps the points on the inner side of the plane.

- `square`: the plane is square to the path.
- `vertical`: the plane contains the up direction and the horizontal direction square to the path, so the end is plumb (a rafter at a wall).
- `horizontal`: the plane is horizontal (a post on a level).
- `plane`: the plane has the given normal. A normal that makes more than 80 degrees with the path's direction at that end (pointing outward) is refused, because the cut would run nearly along the member.

An application that wants two members to meet in a mitre gives each the plane through their shared end point whose normal is the bisector of their directions. The format needs no separate `mitre` value.

### Mitred bends in a sweep

For a path of straight segments, each bend between two segments cuts both pieces by the plane through the bend point that bisects the angle between them. The pieces then meet face to face. Arcs and curves are not changed. A bend sharper than 150 degrees between the directions is refused.

### Result

The exact solid of a member is its extruded pieces, each cut by its end planes, joined as a union. An end cut changes only the solid and the quantities, not the member's path.

## Drawbacks

- A cut plane makes the solid a boolean result, not a plain extrusion, for applications that read exact geometry.
- A mitre at a bend changes the volume of a bent member slightly compared with the overlapping pieces. This is the intent.

## Alternatives considered

- **A `mitre` value that finds the neighbour.** The format has no neighbours: two members do not know each other. An application that does knows the plane.
- **Angles instead of normals.** Easier to read, but a plane in 3D needs two angles and a convention. A normal is unambiguous.

## Conformance tests

With a rectangle profile 0.2 m by 0.2 m, centred on the path:

- Path (0,0,0)–(4,0,0), `end_cut: plane` with normal (1,0,1): volume 0.16 m³, the top face ends at x = 3.9 and the bottom face at x = 4.1.
- Path (0,0,0)–(2,0,0)–(2,2,0): the two pieces share one face at the bend, no overlap, volume 0.16 m³.
- Path (0,0,0)–(3.4641,0,2), rising at 30 degrees: `end_cut: vertical` ends the member on the plane x = 3.4641 (normal (1,0,0)), and `end_cut: horizontal` on the plane z = 2 (normal (0,0,1)).
- `end_cut: plane` with a normal 85 degrees from the path is refused.

## Open questions

- Should `end_cut` also be allowed on arcs and curves? Left out here.
