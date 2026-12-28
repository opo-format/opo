# Glazed partitions with the stick curtain wall

A floor-to-ceiling glazed office partition is the library's `curtain-wall-stick` with a few values changed. There is no separate partition object: the same object also gives a shopfront or a facade, and its options cover what an office needs. The sizes below are illustrative design values, not a maker's or a norm's (decision 0017): check them for the system you use.

The run is placed on a baseline (`surface.baseline`, with `base` and `top`). All lengths are metres.

## The values

| For | Set |
|---|---|
| Floor to ceiling | `storey_height` = the clear height, `lower_spandrel` 0, `upper_spandrel` 0, `spandrel_height` 0 |
| One row of glass | `has_transoms` false |
| Slim track at the head and the sill (and a slim jamb at each end) | `has_edge_frame` true, `edge_width` 0.04, `edge_depth` 0.05 |
| Single glazing | `glass_thickness` 0.012 (use 0.010 to 0.015 as the system needs) |
| Panel width | `module` (for example 1.2) |

Glass joints:

- **With posts.** `has_mullions` true, `mullion_width` 0.03, `mullion_depth` 0.05.
- **Without posts.** `has_mullions` false and `joint_vertical` `butt_joint` (a hairline joint between the sheets).

## A door in the run

Cut the opening with `holes`: a door of 0.9 × 2.1 m at 1.95 m from the start is

```json
"holes": [{"id": "door", "outline": [[1.95, 0], [2.85, 0], [2.85, 2.1], [1.95, 2.1]]}]
```

The panels it crosses are cut to its edge and the members that cross it stop there (proposal 0029). The hole stays where it is when the module changes. Today the door itself is placed by the application at the same spot, and nothing checks that the two match; a draft proposal (0059) would make the curtain wall a host so that the door gives the hole.

An application that hosts a door or window in a curtain wall itself must pass the host's `kind` (`curtain_wall`) with the other host values (`thickness`, `face_front`, ...). Doors and windows read it to leave out the casing, which a curtain wall does not have; a host that gives no `kind` is a wall as before.

## Corners and ends

A baseline with a turn gives a corner post at the turn (`corner_out_width`, `corner_in_width`) and the run continues. The jamb of the edge frame is the connection to a wall at each end; the head track meets a suspended ceiling or a slab at `top`.

## What to check

- Plan, elevation and section at each level of detail show the head and sill tracks, the posts or joints and the glass.
- Nothing shares space: the glass sits in the frame (`glass_pocket`).
- A fire-rated partition needs the system's own data: `fire_rating` is not a property of the glass here.
