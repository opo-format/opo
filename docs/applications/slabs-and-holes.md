# Slabs and their holes

How an application draws and reads the holes of a slab (or any area with `holes`; proposal 0050).

- **A hole lies inside the slab.** It must be at least 1 mm from the boundary: a hole that touches the edge is refused. Draw it as a notch in the boundary instead.
- **Holes may touch each other.** Two holes may meet in one corner point or share part of an edge. The slab is the area left, and its quantities are exact: the net area is the gross area less the areas of the holes.
- **Holes must not overlap.** Overlapping holes are refused, and so is a gap of less than 1 mm between two holes that do not touch. If your user draws overlapping holes, unite them before you give them to the engine.
- **Messages name the slot and the holes**, for example "slot holes: holes 1 and 2 overlap". Show them next to the drawing.

## A corner that two holes share

Where two holes meet in a single point, the material on either side meets only along a vertical line of no width. The solid is valid and has the right volume, but that one edge is shared by four faces. A strict geometry kernel (a program that insists on solids with two faces to every edge) may flag it, or repair it. If your user hits this, offer to move one hole away by at least 1 mm, or to join the two holes into one outline.
