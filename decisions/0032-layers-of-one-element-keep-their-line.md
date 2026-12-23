---
status: accepted
date: 2026-12-22
deciders: maintainer
---

# 0032. Two layers of one element keep the line between them

## Context

Proposal 0011 joins the cut regions of touching parts of the same material, so no line is drawn where a wall meets a wall or a slab. The engine joined by material only, so two layers of one element that share a material (double plasterboard, two layers of insulation) also lost the line between them in plans and sections. The maintainer's rule is that the hatch follows the layers as they are set up (decisions 0028 and 0031).

## Options considered

- Keep joining by material only: simple, but the drawing no longer shows the layers as set up.
- Join by layer: the pieces of one layer of one element (a roof's slopes and corners) are one area, the same layer or material of different elements joins as before, and two layers of one element never join.

## Decision

In plans and sections, cut regions join by material across elements (proposal 0011) but **never two layers of one element**. The pieces of one layer of one element are one area with no line between them. The line between two layers of one element stays even when their material is the same.

## Consequences

- `spec/04-anatomy.md` (the line on joins) says it.
- The engine gives each layer solid its layer (`CutPart::layer`) and `merge_by_layer`, which joins pieces of the same material where they share an edge, never two layers of one element (so a finish that runs round a crossing's inside corner is one area whatever its layer number); `merge_by_material` stays for applications that do not need it.
- Quantities, solids and cuts do not change; only the lines drawn between layers of one material.
