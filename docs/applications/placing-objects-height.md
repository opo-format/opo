# The height of an object you place

How an application sets how high a placed object stands, and why a placement's `height` is not the mounting height of a socket or a sign.

## Two heights, one rule

- **A placement's `height`** lifts the whole object: its own zero, the origin of its recipe, is set that many metres above the bottom of the wall (or above the floor, for an object that stands on it). It is added to whatever the object does inside. It means the same for every object.
- **An object's own mounting height** is a value of the object (`mount_height` on the socket, the switch and the exit sign; `rim_height` on the bath; and so on). It is where the object puts itself, measured from its own zero. It is the normal way to set a height.

A socket with its default 0.3 m `mount_height` placed with a `height` of 1.2 m ends up 1.5 m above the floor. A socket placed with a `height` of 0 and a `mount_height` of 1.2 m ends up at 1.2 m.

## What to do

- For a fitting on a wall, leave the placement's `height` at 0 and set the object's own mounting value. The user sees one number, the one the object names.
- Use a placement's `height` to lift an object that has no mounting value of its own, or to raise a whole group (a kitchen run on a plinth, a bath on a podium).
- Do not add the two to one user-facing "height" field without saying so: that is how a socket ends up 30 cm too high.

The engine gives no warning when both are used, because lifting an object that has its own mounting height is sometimes what is meant.
