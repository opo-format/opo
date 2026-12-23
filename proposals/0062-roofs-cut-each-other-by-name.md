---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: ""
spec_version: "0.2"
---

# 0062. Roofs cut each other by name

**Decided by the coordinator under the maintainer's standing delegation on 2026-12-23**, within the points the coordinator set: roofs are named by place (as hosts are), a name wins over pasted numbers with a warning, an element with no top surface is refused with a message and the roof is still drawn uncut. This is not the maintainer's own approval.

## Summary

A scene can say which elements cut a roof (`cut_by`, places in the list of elements). The implementation reads the cutters' top surface itself and gives it to the roof's slot `cut_by`, so the roof ends under them and follows them when they change.

## Motivation

How it works today. `roof-pitched` has a slot `cut_by`: a list of slopes as flat numbers, the `top_surface` of the roof that has priority. The application evaluates roof A, reads its `top_surface`, and pastes the numbers into roof B. If A's slope or boundary changes and the application forgets to paste again, B keeps cutting by stale numbers, silently. Two roofs of different heights, a lower wing against a higher one, and dormer roofs all need this.

What changes: the application names A as a cutter of B; the implementation does the reading and the pasting, in the right order, every time. Existing files: none change; an element without `cut_by` is as before.

## Design

1. **Naming.** An element of a scene (an entry of the list of elements, `others` in the engine) may have `cut_by`: a list of places in that list, counted from 0. The same rule as a host: by place. If elements are added or removed above, the places shift and a different roof may cut. Stable ids for elements and hosts are a separate issue (opo-rs#425); one rule for both.
2. **Order.** Cutters are evaluated first, whatever their place. Elements that cut each other, directly or through others, are an error that names them.
3. **What is passed.** Each cutter's derived value `top_surface` (a list of slopes, each a flat list `x1, y1, z1, …`), raised by the difference of the elements' z where their storeys differ, is appended in order to the element's slot `cut_by`.
4. **Names win.** If the element also has numbers in `cut_by`, they are ignored and a warning says so: the likely cause is a move to names that left the old numbers behind. (Not both: no known case needs both.)
5. **A cutter that cannot cut.** A named place that does not exist, or an element with no `top_surface` (a wall, a roof the engine cannot use), is left out with a warning that names its place; the roof is evaluated without it (all left out: uncut) and is drawn.
6. **Existing files.** None change.

## Drawbacks
Places shift when the list changes; the warning for a missing cutter helps, a wrong but existing cutter does not warn. Stable ids fix it for hosts and cutters together.

## Alternatives considered
- Keep pasting (today): stale numbers.
- Let both names and numbers add up: the same roof would cut twice, once with stale values.
- Find cutters by position (any roof above in plan): would change existing files.

## Conformance tests
An engine test with the library (`OPO_LIBRARY_BUILD`): a low roof named as cut by a high roof gives exactly the result of pasting the numbers; names and numbers together warn and the names win; a missing cutter warns and the roof is uncut; a cycle is an error. A conformance case with two roofs follows when a roof fixture with `cut_by` is added to the suite.

## Open questions
Stable ids for elements and hosts (opo-rs#425).
