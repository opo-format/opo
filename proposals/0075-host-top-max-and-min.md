---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "follow-up of 0064"
spec_version: "0.2"
---

# 0075. The highest and the lowest surface under an object (`host.top_max`, `host.top_min`)

Follow-up of proposal 0064. Additive: nothing that exists changes. Approved by the coordinator under the owner's delegation, 28 Dec 2026. Number 0075 was free on opo main on that day.

## Summary
A host that gives `host.top` (a slab, a covering, a roof, proposals 0048 and 0064) also gives two more values to an object placed in it: **`host.top_max`** and **`host.top_min`**, the highest and the lowest height of the host's top surface under the object's **footprint** in plan. An object that stands on a surface that is not level (a rooflight kerb on a flat roof that falls) can then stand on its highest point instead of on the reference level.

## Motivation
`host.top` is one height: for a flat roof it is the finished top at the low places (the drains, the gutter line), the reference of the fall. A rooflight 20 m from the drain stands on a surface that is `fall` × 20 m higher, so a kerb of 0.15 m measured from `host.top` stands 0.4 m lower above the real surface, or none at all. The library object `rooflight-flat-roof` says so in a note and cannot do better.

## Design
**1. The footprint.** The footprint of an object is the outline in plan of its `void` (`opo::host.void`), in the world, at the place and turn of the object: the union of the shadows of the solids of the void. For the rooflight it is the outer outline of the kerb (the void is the outside of the kerb from its foot to its top, and the inside, which is within it). An object with no `void` has no area: its footprint is its origin.

**2. The values.** Over the footprint, `host.top_max` is the highest and `host.top_min` the lowest height of the host's top surface, in the host's own z, as for `host.top`.
- *The surface* is the top of the host's **first layer** (the uppermost) as exact solids, which is the finished top. It is made of flat faces, so both values are exact: the height is linear on each face, and each face is cut by the footprint. A **ridge or a valley that crosses the footprint** is the edge between two faces, so the cut pieces end on it and the highest or lowest point there counts; the values are not those of the corners of the footprint alone.
- *Over an edge or an opening.* Only the part of the footprint that is over the surface counts. Where the object hangs over the edge of the host, or over a hole cut through it (an opening, a drain neck), what is not over the surface is left out. If **no part** of the footprint is over the surface, both values are `host.top`.
- *Without falls.* On a host whose top is level (a slab, a roof with fall 0) both values are equal to `host.top`.
- The order is `top_min` ≤ `top_max`, and both lie between the lowest and the highest height of the whole surface.

**3. Reading them.** An object reads them with `from:` as it reads `top` (0048): `top_max: {type: length, from: "top_max", default: null}`. An object that is not placed in a host reads `null` (its `default`), as for every host value. A host that is not placed over a surface of flat faces (a layer top with a curve) refuses an object that reads them, with a message that names the cause.

**4. The footprint may not depend on them.** The values are measured under the footprint, so the footprint cannot be made of them. If the outline of the void changes when `top_max` or `top_min` change, the application gives an **error** (the object is refused, with a message naming the two values). The heights of the void, of the parts and of everything else may depend on them freely: only its shape in plan may not.

**5. Who reads what.** Only the rooflight's kerb uses `top_max`. The roof drain reads `host.top` as before and does not change; neither does any object that does not read the two new values. Existing files and results are unchanged.

**6. Scope.** Hosts that give `top` for an object standing in a slab, covering or flat roof (0048, 0064). The objects placed in a face of a pitched roof (0061) get their own frame and are not covered here: they read `null`. A later proposal may add them.

## Drawbacks
- The object is evaluated several times (twice to check the footprint, once for the values).
- A host without layer solids has no surface to measure: both values are then `host.top`.

## Alternatives considered
- **A formula** `host.top_at(x, y)` that the object calls: more general, but the object would have to know its own footprint and the roof's faces in its formulas. The two values cover the cases the library has.
- **The reference point** (`top_at`, 0061): one point; a ridge under the kerb is not seen.
- **Measuring the corners of the footprint**: wrong when a ridge or a valley crosses it.

## Conformance tests
`conformance/hosted/top-range.json`, with a flat roof 10 × 10 m that falls 0.02 from a ridge along y = 0 to a gutter line on each long edge (host.top = 0.3 m, the surface 0.3 + 0.02 (5 − |y|) m) and a kerb 1.2 × 0.9 m (kerb top = `top_max` + 0.15). Values by hand: a kerb across the ridge (0.4 and 0.387, kerb top 0.55), wholly on one face, turned by 90°, over the edge of the roof, over a hole that takes the ridge out of the footprint, on a roof without fall (0.3 and 0.3), with no roof (null) and an outline that depends on the values (refused).

## Open questions
- Objects in a pitched roof face (0061) and in a curved surface.
- Whether the object should see where the two heights are (the points), not only the values.
