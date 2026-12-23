---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/opo#68"
spec_version: "0.2"
---

# 0023. Drawing parts that overlap and stay whole

## Summary

Where two elements share space and both stay whole, their cut regions overlap in plans and sections. Spec §4 says what happens when the two layers have the same material (they merge, with no line). It says nothing when the materials differ. This proposal adds one drawing rule: the overlap is drawn as part of one layer only, chosen by a fixed order (core before finish, then the element listed first). The other layer is drawn without the overlap, and a cut line separates them. Only drawings change: the solids, the volumes and the table of proposal 0011 stay as they are.

## Motivation

Proposal 0011 decides, layer by layer, who keeps the space where a wall, a slab, a column or a roof meet. For many pairs the answer is "both stay whole": finish against finish between a wall and a slab, a roof and a wall, a column and a slab, a beam and a wall or slab, a curtain wall and anything, a stair and anything, and any pair the application marks as whole. Two walls joined with `none` (proposal 0009) may also overlap. 0011 says the solids then overlap and each element keeps its own quantities, and it lists as a drawback that this "looks odd in a section". It does not say what a plan or section draws.

Spec §4 has the merge rule: "where two parts touch or overlap […] their cut regions of the same material join without a line between them, others keep their boundary". "Others keep their boundary" leaves open what fills the overlap: both hatches on top of each other, one of them, or neither. Two applications can draw the same model in two ways, and the conformance suite cannot check it (opo PR #103 leaves these cases out for that reason).

Example, test 1 of proposal 0011: a wall of plaster 0.02, brick 0.2 (core) and plaster 0.02, centred on y = 0, from z = −0.26 to 3, crossed by a slab of screed 0.06 on concrete 0.2 (core), from y = −0.12 to 3, top at z = 0. After the cuts, each plaster layer and the screed still share a strip of 0.02 × 0.06 m. A section at x = 2 shows two small squares where plaster and screed overlap. Today the spec does not say whether they are drawn as plaster, as screed, or as both.

A second example: a wall of brick 0.2 (core only) up to z = 3.2 and a flat roof of concrete 0.2 from z = 3.0 to 3.2 over it. Roof and wall stay whole by 0011's table, also core against core, so the section has a 0.2 × 0.2 m square that is both brick and concrete.

## Design

### Drawing order

In a plan or section, every cut layer of every element gets a place in one **drawing order**:

1. A core layer comes before a finish layer. Core and finish are as in proposal 0011 (the `core` flag or the function `structure`; an element with neither, and every column, beam, curtain wall and stair, is all core).
2. Between two core layers, or two finish layers, the layer of the element listed first comes first. "Listed first" is the order in which the application passes the elements, as in 0011; it must be stable between runs.

Layers of one element never overlap, so they need no order between them.

### Drawn regions

For each cut layer, its **drawn region** is its cut region minus the cut regions of the layers of other materials that come before it in the drawing order. The overlap therefore belongs to the layer that comes first and shows its hatch. The boundary between the two is a `cut` line, as between any two layers of different materials (decision 0006). The other layer's boundary inside the overlap is not drawn.

Then the existing rule applies: drawn regions of the same material that touch or overlap merge into one region with no line between them.

Where three or more layers overlap, the one that comes first in the drawing order takes the region.

### Scope

- The rule applies to every overlap left after the cuts, whatever left it: 0011's table, a pair the application marks as whole, or walls joined with `none` (proposal 0009).
- It changes drawings only. Each layer's solid, volume and footprint (0011 "Result") stay as they are, so quantities still count the shared space in both elements, as 0011 says.
- It does not change 0011's table and does not cut any solid.

### Spec text

In `spec/04-anatomy.md`, after the sentence "Joins merge by material, not by hatch", add:

> Where parts of different materials overlap and both stay whole, the overlap is drawn as part of one of them only: a core layer before a finish layer, then the element listed first. The other is drawn without the overlap, and a `cut` line separates them (proposal 0023). Solids and quantities do not change.

## Options considered

The question is what a drawing shows where two whole parts of different materials overlap.

**A. A fixed drawing order (this proposal).** The overlap belongs to one layer, chosen by core before finish, then listed order.
- Every application draws the same thing, and the conformance suite can check it with areas, like PR #103.
- A drawing looks as a builder would draw it: no hatch on top of another.
- The user chooses the winner where it matters by the order of the elements, which applications already pass for 0011.
- The drawing hides that the model counts the space twice; only the quantities show it.

**B. Show the overlap as its own region.** Both outlines are drawn, and the overlap carries both hatches on top of each other.
- Honest about the model: it shows the clash.
- On a printed sheet it looks like an error, and offices would clean it by hand or ask for option A anyway.
- Still checkable by the suite.

**C. Leave it to the application.** The spec says only that both regions are drawn; each application's drawing style decides what fills the overlap.
- Least to specify.
- Curva, a Rhino plug-in and an IFC viewer would draw the same model differently, and no conformance case can check it. This goes against why decision 0026 put cuts in the engine.

**Recommendation: A.** It keeps the drawing rule as deterministic as the cuts are, needs no new input, and costs one subtraction per overlapping pair in 2D, which the engine already does for merging.

## How it relates to proposal 0011

- 0011 settles **who keeps the space** in 3D and the **same-material** merge in drawings. It does not settle the drawing of **different materials that both stay whole**; it only names it as a drawback. This proposal fills that gap and nothing else.
- It reuses 0011's definitions of core and finish and its "listed first" order, so the application passes nothing new.
- It does not reopen 0011's table. Making finishes cut each other (see below) would change quantities and is a change to 0011, not a drawing rule.
- If 0011 reaches stage 3 first, this proposal adds one sentence to its "Drawings" section; if this one is accepted while 0011 is still a candidate, the two can be folded together.

## Drawbacks

- The engine draws a region that is smaller than the layer's real cut. Someone measuring a drawing by hand gets less than the quantity schedule says for the layer that loses.
- The listed order decides a visible result. A user who never orders elements may see the screed win in one project and the plaster in another, if the application orders them differently.
- One more step after the cuts in every plan and section.

## Alternatives considered

- **Make finish against finish a cut in 0011's table.** Removes most overlaps, but changes volumes the maintainer settled with VisualARQ trials (comment on #68), and does nothing for roof against wall or column against slab, where cores overlap.
- **A drawing order by element kind** (for example column, then wall, then slab, then roof). Needs no listed order, but fixes a habit offices may not share, and leaves two elements of the same kind to the listed order anyway. Open question 1.
- **Draw the overlap with no hatch.** Shows the clash less loudly than option B, but a blank region inside a wall reads as a void.
- **Draw the later layer's boundary as `hidden` inside the overlap.** A hidden line inside a cut region is not a drawing convention offices use; decision 0006 reserves `hidden` for parts behind the cut.

## Conformance tests

New cases for `conformance/joins/cuts-drawings.json` (the file from PR #103), each with the area of every drawn region per material, within 1e-6 relative. The numbers below were worked out by hand from the sizes given; line lengths will be added when the cases are written and checked with opo-rs.

- **Test 1, wall listed first.** 0011's test 1, section at x = 2. Plaster: two regions of 0.0612 m² (z from −0.06 to 3). Brick: 0.652. Concrete: 0.004 and 0.58. Screed: one region of 0.1728 (the strip at y −0.12 to −0.10 is drawn as plaster, the one at 0.10 to 0.12 too).
- **Test 1, slab listed first.** The same scene, slab first. Plaster: two regions of 0.06 (z from 0 to 3). Brick, concrete unchanged. Screed: 0.0012 and 0.174. In both orders the drawn areas add up to 1.5312 m², the area of the union of the two sections.
- **Wall and roof, wall listed first.** Wall of brick 0.2 (core only), y from −0.1 to 0.1, z from 0 to 3.2; flat roof of concrete 0.2, y from −2 to 2, z from 3.0 to 3.2; section at x = 2. Brick: 0.64. Concrete: two regions of 0.38.
- **Wall and roof, roof listed first.** Concrete: 0.8. Brick: 0.6.
- **Same material.** The wall and roof case with a concrete wall: one region of 1.40 m² in either order (existing rule, as a check that the order does not change it).
- **Core before finish.** A column (all core) and a slab's screed overlapping in a section: the column takes the overlap in either order.

No value comes from a norm; all are geometry. Nothing is `to_verify`.

## Open questions

1. **Listed order or element kind for core against core?** *Recommendation:* listed order, because the application already controls it and a user can change it. A kind order can follow by proposal if offices ask.
2. **Should an application be allowed to show the clash anyway**, for example as a coloured overlay in a checking view? *Recommendation:* yes, as an annotation outside the drawing proper; the drawn regions stay as above.
3. **Elevations.** An elevation is seen, not cut, so this rule does not apply; whatever is nearer hides what is behind. *Recommendation:* no change.
