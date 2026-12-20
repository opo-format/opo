---
stage: 1          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "#66"
spec_version: "0.2"
---

# 0010. Wall layers wrap round openings and wall ends

## Summary

A layer of a wall can say that it wraps: at openings, at free ends, at both, or not at all (the default). A layer that wraps turns round the side of an opening, or round the free end of the wall, and covers the ends of the layers inside it. Only the plan and section areas of the layers change. The wall stays one solid (decision 0028), the hole stays the same size and the wall stays the same length. With a door or window in the hole, the layer goes on to the frame and stops there.

## Motivation

Today every layer is cut square (decision 0028). In real walls a plaster or render finish turns into the reveal of a window and round the end of a freestanding wall, and drawings show it. Proposal 0004 designed this for openings as `reveal` rules on the hosted object; decision 0028 put it off until walls and doors work. They work now (opo-format/opo#66, from Curva Lite).

The wall's own layers are the better place for the rule, because an empty opening and a wall end have no door to ask. A door can still overrule it later (open question 4).

A worked case, from the issue: a wall of 5 m with the default layers (15, 200 and 15 mm) and an empty opening of 1 m in its middle that the plan cuts through. Only the front finish wraps. Areas in plan:

| | Front finish | Core | Back finish | All |
|---|---|---|---|---|
| No wrapping, as today | 0.06 m² | 0.8 m² | 0.06 m² | 0.92 m² |
| At the opening | 0.06645 m² | 0.794 m² | 0.05955 m² | 0.92 m² |
| At the opening and both ends | 0.0729 m² | 0.788 m² | 0.0591 m² | 0.92 m² |

These follow from one rule (below): at each side of the opening, a strip 15 mm wide and 215 mm deep (core and back finish) is taken from the inner layers and given to the front finish. That is 2 × 0.015 × 0.215 = 0.00645 m² gained by the front finish, 2 × 0.015 × 0.2 = 0.006 m² lost by the core and 2 × 0.015 × 0.015 = 0.00045 m² lost by the back finish. The ends do the same, so the third row gains and loses the same amounts again. The whole stays 0.92 m².

## Design

### The `wrap` value of a layer

Each entry of a wall's `layers` gets an optional `wrap`:

- `none` (default): the layer is cut square, as today.
- `openings`: the layer wraps at the sides of openings.
- `ends`: the layer wraps at free ends of the wall.
- `both`: both.

The entry in `opo::parameters` (type `layers`, `schema/0.1/parameters.json`) gains `wrap` with these four values. A wall without it behaves exactly as today.

### The return

A layer that wraps has a *return* at each place it wraps: a strip beside the cut, as wide as the layer is thick (measured along the wall, square to the cut), running from the layer's own face across every layer inside it, to the far face of the wall. The layers inside it lose the strip. The wrapping layer gains it, as part of its own band.

- The size of the opening and the length of the wall do not change. The return lies inside the wall's own area.
- Layers outside the wrapping layer (nearer the face) are not affected. In the usual case the wrapping layer is the front or back finish, so nothing lies outside it.
- Where the far face's layer also wraps, see open question 2.

### At the sides of an opening

An opening is a void the wall cuts square (decision 0028). Each side of the void, in plan, gets the return of each layer that wraps at openings.

- In a section through the opening, the head gets the return too: the strip lies under the head, as thick as the layer. At the sill the same, if the void has a sill, which is when it does not reach the base of the wall. A door that reaches the floor has no sill return.
- With a door or window in the hole, the return does not run through the whole depth of the wall. It goes on to the frame and stops there: it ends on the face of the frame that is nearest to the wrapping layer. Layers behind the frame are cut square as today. The engine reads the depth of the frame from the hosted object's parts of category `frame` (decision 0027, proposal 0005); an object with no such part is treated as an empty opening. This follows `return` in proposal 0004.

### At the end of a wall

A free end is the end of a wall's path that does not meet another wall (the 1 mm test of proposal 0006). The return at a free end is the same strip, along the end. Where the wall joins another wall, the joint decides (proposals 0006, 0007 and 0009) and nothing wraps; this is also true for a joint of kind `none`.

### What does not change

- The wall's 3D solid, its elevations and its plan shape. Only the division of the plan shape into layer bands changes, in plans and sections where the wall is cut. At low detail the wall is still one solid fill.
- Layers of the same material still merge across joined walls in drawings (spec 4.6).
- A wall's shape is still the union of its layers, and no two layers share area.

### Order of work in the engine

1. Join the walls (proposals 0006, 0007, 0009).
2. Cut the voids from the shape and from every layer band, as today.
3. For each side of each void and each free end, build the return of each wrapping layer, clip it to the wall's shape and subtract it from the inner layers.

## Drawbacks

- The layer bands no longer all end square. The renderings that draw bands by "layer start and thickness" from the wall's values must use the engine's bands, not recompute them.
- A hatch drawn in a band that turns a corner needs a hatch direction that follows the band; hatching a bent band in one direction is acceptable and is what drawings show today.
- 3D shows nothing of it, so a section and a 3D view can seem to disagree. This is the cost of decision 0028 and is accepted there.

## Alternatives considered

- **Do it in the door, as proposal 0004's `reveal`.** An empty opening and a wall end have no door, and each door would need wall logic. Kept as a later override only.
- **Model the layers in 3D.** Decision 0028 keeps a wall one solid. Not reopened here.
- **Wrap by layer function** (all `finish` layers wrap). Simple, but a plaster layer and a cladding layer both have the function `finish` and often want different things.
- **One `wrap` for the whole wall.** Too coarse: in the common case only the inside finish turns into the reveal.

## Conformance tests

A new fixture family, wall of 5 m with the default layers (15, 200 and 15 mm) and an empty opening of 1 m in the middle that the plan cuts through, front finish wrapping unless stated:

1. `wrap: none`: the first row of the table above, to 1e-9 m².
2. `openings`: the second row.
3. `both`: the third row (the wall's two ends are free).
4. `ends` only: the front finish gains 0.00645 m² and the core and back finish lose 0.006 and 0.00045 m² compared with row 1, and the opening is cut square.
5. In every case: the layers share no area, the union of the layers is the wall's shape, and the shape's area is 0.92 m².
6. A wall whose end meets another wall: no return at that end, with a joint of each kind (`mitre`, `butt`, `none`).
7. A section through the opening of a window with a sill: the front finish has returns under the head and over the sill. A door to the floor: no sill return.
8. A door with a frame part of category `frame` between y = −0.05 and y = 0.05 in the host: the front finish return stops on the frame's front face; the layers behind the frame are cut square.
9. Two openings closer than the width of the return: the overlapping returns are taken once and nothing is counted twice.
10. Both the front and the back finish wrap: see the answer to question 2.

## Open questions

1. **Where is `wrap` stored?** Recommendation: on each layer in the wall type, as above. A wall type is already the place for the build-up and its materials.
2. **Both faces wrap.** When the front and the back finish both wrap, each return runs through the core. Recommendation: they meet at the middle of the core's thickness, so neither takes the other's band, and the core keeps the middle. (A single wrapping layer, as in the test, still runs to the far face.)
3. **A wrapping layer that is not at a face.** For example an insulation layer inside a finish. Recommendation: allowed, with the same rule (strip across the layers inside it); the layers outside it are not changed.
4. **May a door or window overrule the wall?** Proposal 0004 had the object say what the layers do. Recommendation: not in this proposal; the first version has only the wall's `wrap` and the frame depth. A hosted object could later give `wrap: none` for itself.
5. **Frame depth from parts of category `frame`.** Recommendation: use them, because no new attribute is needed and decision 0027 already requires the category. If a hosted object has no frame part, treat it as an empty opening.
6. **Sections of walls with openings that do not reach the wall's far face (niches).** Recommendation: a niche's void is cut square like any void and its sides wrap in the same way; the issue only asks for through openings, so the first fixtures can be limited to those.
7. **Priority.** The issue says openings matter more than ends. If the work must be split, ship `openings` first and `ends` after; the table above is built so that either can be tested on its own.
