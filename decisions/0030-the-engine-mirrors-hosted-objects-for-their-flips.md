---
status: proposed
date: 2026-12-14
deciders: maintainer
---

# 0030. The engine mirrors hosted objects for their flips

## Context

A door declares flip axes (`opo::host.flip`): `x` for the hinge side (left, right) and `y` for the swing side (front, back). The spec names flip axes (§4.7) but not who mirrors the geometry. Curva found that flipping a door changed only its IFC operation type; the 3D, the opening and the plan stayed the same (opo-format/opo#48), so Curva mirrors doors itself.

Mirroring across the swing side is not a plain reflection when the wall is not symmetric: a door seated on the wall's front face must seat on its back face when it swings the other way.

## Options considered

- Each object reads `flip.x` and `flip.y` in its own recipe and draws every case. Every object author repeats the same work, and an object that forgets does nothing.
- Each application mirrors. Every application repeats it, and they can disagree, which is what OPO exists to prevent.
- The engine mirrors, from the object's flip declaration. One rule, written once, the same in every application. Chosen.

## Decision

- An object is drawn with each flip axis at its first declared value.
- For another value of `x`, the engine mirrors the object across its plane x = 0 (through the insertion point).
- For another value of `y`, the engine evaluates the object in its host seen from the back (front and back faces, cores, exterior side and layer order swapped) and mirrors it across the host's location line. It then seats on the back exactly as it would on the front.
- Everything the engine returns for the object is mirrored: 3D, opening, plan symbols and plan cut. Formulas still read `flip.x` and `flip.y`, for data such as the IFC operation type.
- The application gives the flips with the object's values (`flip`), one evaluation per combination.

## Consequences

- Spec §4.7 states the rule.
- opo-rs mirrors in the engine and in `opo scene` (opo-format/opo-rs, "mirror hosted objects for their flips").
- Objects must not mirror themselves for their flips, or they would be mirrored twice. The library's door does not.
- Curva can drop its own mirroring once it pins the new engine.
