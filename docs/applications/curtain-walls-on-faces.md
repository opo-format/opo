# Curtain walls on a face (gables, sloping tops, leaning fronts)

How an application draws the surface of a stick curtain wall that is not a straight run: a gable under a pitched roof, a sloping top, a leaning front. The surface is a **face** (proposal 0014): a flat polygon in space, as `surface: {face: [[x, y, z], ...]}`, corners in order.

## The edges of the face are the middle lines of the boundary members

This is the one thing to get right. The grid puts a member **on** each edge of the face: the edge is the centre line of the frame at the border, not its outside. The members then reach half their width beyond the edge (and the glass starts half a member inside it).

So **draw the face set in by half a member** from whatever it must clear: the floor, the walls beside it and the roof. With 0.05 m boundary members, 0.025 m from a floor or a wall. Under a sloping roof the clearance is measured square to the slope, so on the vertical face it is `half / cos(angle)` lower than the roof's underside (a 30° roof: 0.0289 m for half a member of 0.025 m). Draw the face on the roof line itself and the boundary members poke through the roof.

## What happens at a sloping edge

- A member that runs into a sloping edge (a mullion under a gable) stops at the inside face of the boundary member and is cut in the plane of that face (proposal 0014 section 3); the library's `curtain-wall-mullion` applies the cut, so the end is flush.
- At a **ridge**, where two sloping edges meet, the boundary members are mitred. The member that ends there is cut square and stops far enough back that both of its corners clear both boundary members (proposal 0014 section 3, ridge); the top of the member is flat, not pointed.
- A member is never longer than the face between its two nodes, so nothing sticks out past the face except the boundary members themselves.

## How it was checked

`opo audit --scenes` builds a gable curtain wall under the pitched roof of the library (30°, 0.3 m overhang) and checks that no part shares space with the roof, the eaves walls beside it, the slab below it or another part, and that the top comes within 3 cm of the roof's underside.
