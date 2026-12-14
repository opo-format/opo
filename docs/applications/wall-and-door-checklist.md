# Wall and door: acceptance checklist

Approved by the maintainer on 26 November 2026, in the strategy review (decisions 0021 to 0025). Wall and door are done when an architect can do all of this in Curva without help. Later decisions narrow some lines; they are noted in brackets.

1. Draw a wall from a wall type (layers, materials, thickness) along a line, straight and with an L corner.
2. The wall's plan shows its layers: solid fill at low detail, hatched layers at medium, every hatched layer plus opening details at high. The wall boundary at all levels.
3. Pick the single swing door from the library and place it in the wall: it snaps along the wall and the opening is cut through every layer. (Doors are placed in 2D and 3D, 6 December 2026.)
4. The door frame takes its depth from the wall without typing it.
5. Move the door along the wall: the opening follows. Drag it out of the wall: the application either stops it or leaves a free door, never a hole without a door.
6. Change the wall type or thickness: the door frame and the opening update.
7. Change the door's size, or pick a catalogue size: the opening updates.
8. Flip the door (hinge side, swing side) in one action each: plan and elevation follow.
9. Plans of wall and door together read as proper drawings at all three levels of detail: wall cut with the gap, frame touching the wall, leaf and swing.
10. Elevation from outside (decision 0024) and a section through the door look right.
11. The door shows its IFC class and property sets, and appears in a door list (schedule).
12. Save, close and reopen the file: everything is as it was.
13. Export IFC: another program (for example Rhino with VisualARQ) shows the wall with its layers, the opening, and the door filling it.
14. A 50 m wall with 100 doors stays smooth to edit.
15. Rule checks show in plain words (for example a clear width below the chosen standard's minimum).

Narrowed later: walls are one solid with layers drawn by hatching, and openings cut square (decision 0028); applications get exact geometry only (decision 0029); levels and curved walls are left out of the first slice (6 December 2026).
