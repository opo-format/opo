---
stage: 1          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "#225"
spec_version: "0.2"
---

# 0066. Sizes and turn of a connection point

## Summary

A port (spec §4.9a) may say its shape (`round`, `rectangular` or `tray`) and its size as the real outline of the body at that end: a `diameter`, or a `width` and a `height`, and for a rectangular end or a tray which way is up (`up`). `nominal_size` stays and means what it means today. An application can then tell whether two ports fit: a 200 x 150 duct end is not a 200 x 200 end, and a 300 x 200 duct does not join one turned on its side.

## Motivation

How it works today. A port has one `nominal_size` expression and a `direction`. A round pipe needs one number. A rectangular duct or a cable tray needs two. Example, library `duct-reducer` at its defaults: the end port declares `nominal_size: width_2` = 0.2; the 0.15 height is lost. `duct-tee` has `branch_width` and `branch_depth`, but its branch port declares only `branch_width`. Cable trays declare the width only. Nothing says which side of a rectangular end is the height, so a turned duct cannot be told from an upright one.

What changes: ports can carry the missing size and turn. Existing files: none change; a port without the new fields is read as before.

Checked with the library (2026-12-27): 21 fitting-to-segment joints (pipe, duct, cable tray: bend, tee, reducer, riser) meet exactly in 3D, so the geometry is right; only the declared connection data cannot say it.

## Design

New optional fields of a port, all FEEL expressions in the object's own frame like `position` and `direction`:

1. `shape`: `"round"`, `"rectangular"` or `"tray"` (an open channel, open on the side `up` points to). Without it the shape is taken from the fields given: `diameter` is round, `width` and `height` rectangular; a tray must say so.
2. `diameter`: length, for a round end.
3. `width` and `height`: lengths, for a rectangular end or a tray. `width` is the size across the end, `height` the size along `up`. Give both or neither.
4. These sizes are **the outside of the body at that end**, the real outline, so they can be checked against the geometry. They are not the trade size: `nominal_size` stays the trade name (a 22 mm copper tube has `nominal_size` 0.022 and an outside diameter that may differ). When the given outline does not match the body at the port (more than 1 mm), the engine warns and returns the given values unchanged.
5. `up`: a direction (3 numbers) at a right angle to `direction`, along which `height` is measured; for a tray it points from the floor of the channel to its open side. If it is not at a right angle, its part along `direction` is removed. If it is missing, it is the object's +z made square to `direction` (so an end that points at an angle gets the part of +z across it); only where `direction` is straight up or down is it the object's +x.
6. `nominal_size` stays required and means what it means today (for rectangular: the width, as a hint). Nothing else changes for it.

**When two ports fit** (an application decides; OPO does not route, §4.9a). Compare in world coordinates, after both objects are placed:

- the `port_type` is the same;
- the directions are opposite, within 1 degree;
- the positions are within 1 mm;
- the shapes are the same (a round end does not fit a rectangular one, a tray does not fit a closed rectangle);
- round: the diameters are within 1 mm; rectangular: the outline rectangles coincide, that is the extent along each of the two axes across the direction is within 1 mm of the other end's, so a 300 x 200 end fits one that is 200 x 300 turned a quarter turn about the direction, and does not fit a 300 x 200 end that is turned only a little;
- tray: as rectangular, and the two `up` vectors point the same way (compare the sign: a tray open at the top does not fit one turned upside down);
- a port with only `nominal_size` fits another port of the same `port_type` with the same `nominal_size` and treats the shape as unknown (as today).

The engine returns, for each active port, `shape`, `diameter`, `width`, `height`, `up` (null where not given) beside `nominal_size`, `position` and `direction`, with `up` already a unit vector.

**IFC.** The port stays an `IfcDistributionPort` nested in the element. Its placement has the local Z axis along `direction` and the local X axis along `up`, so the turn is in the file. The sizes go in the property set of the port, which IFC defines for each type: `Pset_DistributionPortTypeDuct` has `NominalWidth` (width, or the diameter for a round end) and `NominalHeight` (rectangular only); `Pset_DistributionPortTypePipe` has `NominalDiameter`. For cable carriers the exporter writes the width and height into `OPO_Port` (an OPO property set) until a matching IFC property set is confirmed (to verify). IFC says geometry wins if values disagree; the exporter writes the values the engine returns. The exporter does not write ports yet; this proposal does not change that, it says how they must look when it does.

## Drawbacks

Ports of rectangular objects get three more fields to fill in. Objects that skip them are as limited as today.

## Alternatives considered

- `nominal_size` as a list `[width, height]`: changes the meaning of an existing field and breaks readers that expect a number. Rejected: existing files must not change.
- Only `nominal_height`: still says nothing about the turn. Rejected.
- Matching by object name or class: breaks for fittings from different makers. Rejected.

## Conformance tests

`objects/ports-rectangular.json`: a duct end with width, height, `up` given, default `up` for a horizontal and for a vertical direction, `up` not at a right angle, a size that does not match the body (warning), a tray and its upside-down pair (no fit), width without height (invalid), `nominal_size` mismatch (warning). `objects/ports-round.json`. `objects/ports-old.json`: a port with only `nominal_size` returns the new fields null. A scene fixture with a 300 x 200 and a turned 200 x 300 end: fit and no-fit pairs.

## Open questions

1. Cable carrier IFC property set name (to verify against IFC 4.3).
2. Decided: the library fills the new fields in the duct, pipe and cable-tray objects together with the engine change, one object per pull request, no value changes.
