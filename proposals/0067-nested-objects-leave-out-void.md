---
stage: 1          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "library#776"
spec_version: "0.2"
---

# 0067. A nested object leaves out its void

**Agreed by the coordinator, not yet by the maintainer.** Leave unmerged until the maintainer says yes (5 January 2027 at the latest).

## Summary
`instance` places the geometry of a nested object. Today it also places every item the nested object marks `role: void` (the hole it would cut in a wall or roof) as if it were a body. This proposal says an instance leaves those items out. It lets an ordinary window (`window-casement`) stand inside another object, for example in the front wall of a dormer (library#776).

## Motivation
How it works today. A hosted object such as a window, a door or a recessed ceiling object lists its void as an item with `role: void` in its representations. When another object nests it with `instance(...)`, every item of the chosen representation is returned, void included. The result is a solid box the size of the opening standing inside the window, named after it. Nobody has seen it because no object in the library nests an object with a void item; the dormer's window option would be the first.

What changes: `instance` skips items with `role: void`. A nested object is placed as it looks, not as the cut it would make. The object that nests it makes its own opening with its own recipe (the dormer cuts its front wall).

Existing files: none change. Checked on 2026-12-27 against all 142 current library objects: 18 have void items; 11 objects are nested by others (by id, as a default component or in a recipe), 7 objects call `instance`, and none of the 11 nested objects has a void item. A third-party file that does nest an object with a void item would lose the box; that box was never wanted.

## Design
1. In the step `instance`, the items of the chosen representation with `role: void` are left out of the result. This holds for every representation that can be chosen (`model.*`, `plan.*`, section items): a void item is never a body or a drawing item of the nested object.
2. A void inside an object nested by the nested object is left out the same way, at every depth (the rule is applied by each `instance` as it runs).
3. The nested object's void is not passed to the host and does not cut it. The object that nests makes its own opening.
4. IFC. The nested object's parts become parts of the object that nests it (as nested objects do today). The dormer in IFC is one `IfcBuildingElementProxy` whose parts include "Window" (frame, sash, glass, with the window's own part names and materials). It is not an `IfcWindow` of its own. This is a limit of nesting, not of this change: an `IfcWindow` in the dormer, aggregated to it, needs a proposal about nested objects that keep their own IFC class.
5. Text: the row for `instance` in `spec/04-anatomy.md` gets one sentence: "Items with `role: void` are not part of the result: a nested object's void is not placed."
6. Engine: the loop over the representation's items in `Runner::instance` skips those items.

## Drawbacks
A nested object cannot hand its void to the object that nests it. No known case needs that. If one does, a later proposal can give a way to ask for it by name. The window in a dormer is not a window in IFC (see 4).

## Alternatives considered
- Leave the engine as it is and have the dormer subtract the void: it cannot, the box is mixed in the same list as the real parts.
- Make a second window object for nesting: duplicates a large object.
- Host a window in an object's own wall (a named opening other objects can use): much bigger, and the dormer does not need it for a first version.
- Keep the dormer's `opening: empty` and have the application place a window by hand: works today; the application must know the opening's place.

## Conformance tests
A recipe with `instance` of a test object that has one body item and one void item returns one part, the body. A second case nests that object inside another nested object: the result still has only the body. A third case chooses a `plan.*` representation with a void item: it is left out too.
