---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "#69"
spec_version: "0.2"
---

# 0009. Choose how walls meet: not joined, mitre or butt

## Summary

At each place where walls meet, the application can choose one of four kinds: `automatic` (what the engine does today), `none`, `mitre` or `butt`. The choice belongs to a wall end, so one wall can have a mitre at one end and a butt at the other. For a butt, the wall that comes first in the list runs through, and the other wall's layers stop on the matching layers of the first, core to core. The application decides which wall runs through and passes the walls in that order.

## Motivation

`spec/objects/archetypes.md` lists `join` as automatic, butt or mitre for walls, but nothing in the format or the engine lets anyone choose. The engine's `join` takes only the walls, and an L corner is always split on the lines through the crossings of the zones (proposal 0007). `docs/applications/creating-walls.md` calls switching joins off "a later addition". Decision 0026 already gives butt or mitre, and which wall runs through, to the join rules of the wall type.

Curva Lite found the need (opo-format/opo#69). VisualARQ 3.2 gives a mitre between walls of the same type and a butt between walls of different types, and lets the user switch joins off. Curva Lite will work out "automatic" itself in the same way and pass the result; what it cannot do is ask the engine for a butt, or for no join.

A worked case (both walls 0.3 m thick, centred, one structure layer): wall A from (0, 0) to (5, 0), wall B from (0, 0) to (0, 4).

| Kind | Plan area of A | Plan area of B | Shared |
|---|---|---|---|
| Mitre | 1.5 m² | 1.2 m² | 0 |
| Butt, A runs through | 1.545 m² | 1.155 m² | 0 |
| Butt, B runs through | 1.455 m² | 1.245 m² | 0 |
| None | 1.5 m² | 1.2 m² | 0.0225 m² |

(The areas follow from the geometry: A reaches x = −0.15 when it runs through, and B then starts at y = 0.15; with no join both walls end square on their path ends and overlap in a 0.15 m square.)

## Design

### The four kinds

- `automatic`: the engine's behaviour under proposals 0006 and 0007. It is the default and what a wall end has when nothing is said.
- `none`: the walls are not joined at this meeting. Each keeps the shape it would have alone, ends square on its path end, and the two may overlap. The engine still reports that they meet, so the application can show it.
- `mitre`: at an L, the zones meet on the lines of proposal 0007 (outer faces, cores, inner faces). This is what `automatic` does at an L today. At a T or a crossing, `mitre` is the same as `automatic`.
- `butt`: one wall runs through; the other stops against it, layer group by layer group.

`none` and `butt` give a different result from `automatic`. `mitre` and `automatic` differ only in that the application states its wish; an engine may later give `automatic` a smarter meaning, a mitre stays a mitre.

### Where the choice is stated

The input of `join` is the list of walls of a storey, as today, plus an optional list of overrides. An override names one wall end (the wall's position in the list and `start` or `end` of its path) and a kind. It governs the meeting at that end. At a T it is given on the meeting wall's end; the through wall has no end to give it on. At a crossing there is no end, so a crossing is `automatic` or, with an override on an end of either wall that lies at the crossing, as that says. An end that is not meeting anything ignores its override.

If two ends at one L both have an override and the kinds differ, the override of the wall placed first counts.

The wall class template, the wall type and the file do not change in this proposal. The application keeps the choice with its own wall data and passes it in. Whether the choice should also be saved in the wall's values is open question 3.

### Which wall runs through

The order of the walls in the list decides: the wall placed first runs through. This is the rule of proposal 0006 for crossings, so there is one rule for all meetings. The spec says so in one sentence and nothing more. The application works out the order. For applications that want VisualARQ 3.2's behaviour, the spec notes (not as a rule) that it gives the run to a wall with a core layer over one without, then to the thicker wall by total thickness, then to the one drawn first.

Where three or more walls meet at one point, the engine joins them in pairs in list order, as in proposal 0007. The order of the list is the only priority.

### Butt, layer group by layer group

A butt joins zones as in proposal 0007: front finish, core and back finish. Call the through wall A and the meeting wall B. Number each wall's zones from the outside of the corner, which is the side of the wall away from the other wall: zone 0 is the outer finish, zone 1 the core, zone 2 the inner finish.

- A's zone *i* runs on to the outer face of B's zone *i*. That is, A's outer finish runs to B's outer face, A's core to the outer face of B's core, and A's inner finish to the inner face of B's core.
- B's zone *i* starts at the face of A's zone *i* that is nearest to B. That is, B's outer finish starts at the inner face of A's outer finish, B's core at the inner face of A's core, B's inner finish at A's inner face.
- A zone that a wall does not have is empty (zero width) and the two lines coincide. A layer without a match in the other wall therefore ends at the first boundary it meets.
- Walls in line (end to end and straight): they meet square across, as under proposal 0007.
- A butt at a T is the T of proposal 0007; the kind changes nothing there. A butt at a crossing is the crossing of proposal 0007.

With three zones of 0.1 m, A from (0, 0) to (5, 0) running through and B from (0, 0) to (0, 4), this gives the staircase of the second test below: no two layers share space, and each layer of B ends on the near face of the same layer of A.

### Result

As for proposal 0007: each layer's area after the joins, and each wall's plan shape as the union of its layers. For `none` the two shapes may overlap; each wall's 3D solid is still its own shape extruded, and a drawing merges layers of the same material where they overlap (spec 4.6).

## Drawbacks

- The override is a new input to the engine, so applications must pass it and keep it.
- Three zones are coarser than "layer by layer". A wall with several finish layers treats them as one zone, as in proposal 0007.
- `none` lets walls overlap, so quantities from the 3D solids count the overlap twice. The application chose this.

## Alternatives considered

- **Store the choice on the wall (`start_join`, `end_join` values).** It would travel with the file, but `IfcWall` has no such parameter, and a corner involves two walls, so two values could disagree. Kept as open question 3.
- **Choose per wall, not per end.** Too coarse: a wall in a rectangle often wants a mitre at one end and a butt at the other.
- **The engine picks which wall runs through.** It would need to know about core layers and thickness rules that differ between applications. The list order is simple and already used.
- **Choose per wall type pair (`opo::host.joins`).** Decision 0026 puts the rules in the wall type, and this stays possible later as a default. The issue needs a choice for each corner, which a type pair cannot give.
- **True layer-by-layer butt.** More exact for build-ups with many layers, but the layers of two wall types rarely match; same reasoning as proposal 0007.

## Conformance tests

New fixtures, all with walls A from (0, 0) to (5, 0) and B from (0, 0) to (0, 4), same height, centred paths.

1. Both 0.3 m, one structure layer. Plan areas of A, B and their shared area for `mitre`, `butt` with A first, `butt` with B first, and `none`: the table above. Areas to 1e-9 m².
2. Both with three layers of 0.1 m (finish, structure, finish), butt, A first. Plan areas of A: outer finish 0.515, core 0.505, inner finish 0.495 (together 1.515); of B: 0.405, 0.395, 0.385 (together 1.185). Each wall's shape is the union of its layers and no two layers share area.
3. The same as 2 with the list order swapped: the mirror result.
4. A 0.3 m wall A and a 0.1 m wall B with a three-zone build-up, butt: the zones of the thinner wall meet the zones of the thicker; no gap, no overlap.
5. A layer without a match (A with no insulation zone, B with one): B's zone ends at the first boundary it meets.
6. Overrides on the two ends of one wall: a mitre at one end and a butt at the other give the two different results in one run.
7. Different kinds at the two ends of one L: the first wall's override wins.
8. `none` at a T and at a crossing: the shapes are unchanged by the join and the meeting is still reported.
9. An override on an end that meets nothing is ignored and changes nothing.
10. `mitre` and `butt` at a T and at a crossing give the same result as `automatic`.

## Open questions

1. **Zones or layers for a butt?** Recommendation: zones, as in 0007. The tests above have three layers, so they pass either way; a full layer-by-layer rule can come in a later proposal if a real build-up needs it.
2. **Order of the list as the only rule?** Recommendation: yes. Curva Lite passes the order. The spec mentions VisualARQ 3.2's order as a note for applications that want it, not as a rule.
3. **Should the choice also be saved in the wall's values?** Recommendation: not now. Keep it an engine input, see how applications use it, and add `start_join` and `end_join` values to the wall class template later if files must carry it. That is a library change plus a schema change, so it needs its own proposal.
4. **A joint at the same corner where two overrides disagree.** Recommendation: the wall placed first counts (above). The alternative, `none` always wins, is easier to explain; the maintainer may prefer it.
5. **Does `automatic` stay what it is?** Recommendation: yes, and the application resolves it to `mitre` or `butt` itself when it wants VisualARQ 3.2's behaviour. This keeps the engine free of rules about wall types.
