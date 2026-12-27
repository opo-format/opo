---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "to be opened (opo)"
spec_version: "0.2"
---

# 0070. A project gives an element its own IFC properties, with their source

**Approved by Lourenço on 27 December 2026** ("Agreed to everything", in answer to the coordinator's list of five changes). Stage 2: the spec text, the schema, the conformance cases and the engine follow it.

## Summary
An instance (a placed object, a wall, a slab, a roof, any element in a project file) may carry a list of **IFC properties of its own**: `{set, name, value, source, status, note}`. The writer puts them into the element's IFC property sets. Where the object already writes a property of the same set and name, the instance's value wins. OPO never fills such a property in by itself: a fire rating, an acoustic rating, a thermal transmittance, a Status or a Reference is in the IFC file only if a person put it in the project.

## Motivation
An architect delivering IFC is asked for the fire rating of every wall, the thermal transmittance of every roof, the Status (NEW, EXISTING) and Reference of every element. These belong to the project, not to the library object: the same `wall-brick-cavity` is EI 60 in one building and has no rating in the next, and OPO has no value from a norm or a maker for it (decision 0017: never invent one). Today there is no place to put them, so the IFC of the example house has none: its walls have `Pset_WallCommon` with only `IsExternal` and `LoadBearing`, and the architect must add the rest in Revit or Rhino by hand, again after every export.

## How it works today
An object decides its own properties. In its `opo::ifc` block it lists `property_sets` and `properties` (spec chapter 7, proposal 0022): each value is an expression over the object's parameters. An instance can only change parameter values, so it can change a property only if the object made that property a parameter. No library object writes `Pset_WallCommon.FireRating`, or any other rating, as an IFC property today (checked 27 Dec 2026 over all 174 objects): a default would be a made-up rating. The one nearby thing is the text parameter `fire_rating` of the two door objects (free text, empty by default, stored only in the `OPO_Parameters` set, never in a standard set). A wall in a project file today:

    {"folder": "library/objects/wall-brick-cavity",
     "values": {"is_external": true, "unconnected_height": 3.0},
     "inputs": {"path": [[0, 0], [10, 0]]}}

Its IFC (read back):

    Pset_WallCommon:  IsExternal = true, LoadBearing = false
    (no FireRating, no Reference, no Status)

## Design

### The field
Every instance has an optional list `ifc_properties`, beside `values` and `inputs` (in a `.opo` project file `opo::instance.ifc_properties`; in IFCX the same list under the instance node). The same field is allowed on walls, slabs, roofs, coverings, curtain walls and placed objects: every instance.

    {"folder": "library/objects/wall-brick-cavity",
     "values": {"is_external": true, "unconnected_height": 3.0},
     "inputs": {"path": [[0, 0], [10, 0]]},
     "ifc_properties": [
       {"set": "Pset_WallCommon", "name": "FireRating", "value": "EI 60",
        "source": "project-fire-strategy-rev-c", "status": "project"},
       {"set": "Pset_WallCommon", "name": "Reference", "value": "W-01"},
       {"set": "Pset_WallCommon", "name": "ThermalTransmittance", "value": 0.21,
        "source": "project-calc-12", "status": "to_verify", "note": "hand calculation, check"}]}

After: the IFC has `Pset_WallCommon` with `IsExternal`, `LoadBearing` (from the object) and `FireRating`, `Reference`, `ThermalTransmittance` (from the instance). The same field on a slab, a roof, a door, a column or a kitchen unit.

### Entry
- `set` (text, required): the property set name. `name` (text, required): the property name. `value` (text, number, boolean or a list of these; required). `source` (text, optional), `status` (optional), `note` (optional).
- `source` names where the value comes from: a reference id of the project's reference list, or free text. `status` is one of the words of decision 0017 (`norm`, `maker`, `typical`, `illustrative`, `to_verify`) or `project` (a decision of the project team). Both are optional; `opo check --sources` lists every entry with `status` `to_verify`, and every entry without a `source`.
- Values are SI: metres, square metres, kilograms, degrees, W/(m²K) for a transmittance (decision 0005). Text is plain.

### Which set and property names are accepted
- **A standard set** (its name starts with `Pset_` or `Qto_`): the set must be defined by IFC for the element's class (the IFC 4.3 property templates the writer already reads: `opo ifc` writes them to `psets.json`), and the property must be in that set. Otherwise the entry is an **error**, naming the element, the set and the property, and for a name that is close to a real one, the real one: `"Pset_WallCommon" has no property "FireRatng"; did you mean "FireRating"?` A `Qto_` set is refused for an instance (quantities are measured by the writer, never typed in).
- **The type of the value** is checked against the template: a text property takes text, a measure takes a number, a boolean takes `true` or `false`, an enumeration takes one of its listed words (an error lists them), a list property takes a list. A wrong type is an **error**: `"Pset_WallCommon.ThermalTransmittance" is a number (IfcThermalTransmittanceMeasure), got the text "0,21"`. The error is never turned into a guess: no conversion of "0,21" or of "EI60" in a number field.
- **A custom set** (a name that does not start with `Pset_` or `Qto_`, for example `Project_Office`): any property name; the type is the JSON type (text → `IfcLabel`, number → `IfcReal`, boolean → `IfcBoolean`), or `type` in the entry (`"IfcLengthMeasure"` …) when the entry gives it. Names are not checked. A custom set may not be named `OPO_Parameters`: that set belongs to the object's parameters and is refused (it would let a file contradict its own parameters).
- **A set the class does not allow** (a door set on a wall): error.

### What wins
For the same set and name, the instance's entry replaces the object's property. Other properties of the set stay as the object wrote them. Two entries of one instance with the same set and name: error (not "the last wins"). An entry may not be `null`: to remove a property the object writes, give `"remove": true` instead of `value`; the writer then leaves it out.

### How it is written
Each entry becomes an `IfcPropertySingleValue` (or `IfcPropertyEnumeratedValue`, `IfcPropertyListValue` by the template) in the element's property set, with the name, the typed value, and in `Description` the text `source: <source>; status: <status>` when either is given. IFC has no field for a source, and `Description` is the place readers show. IFC 4 and IFC 4.3 alike. An instance that is a nested part of an object is not addressed: the field is for instances of the project.

### Never filled in by OPO
These properties are ratings or project records: `FireRating`, `AcousticRating`, `ThermalTransmittance`, `SecurityRating`, `Status`, `Reference`, `SmokeStop`, `FireExit`, `CombustionBehaviour`, `SurfaceSpreadOfFlame`, `Compartmentation`, `HandicapAccessible`, `WaterproofingRating`, `ThermalResistance`. OPO writes one **only from what a person typed in**: an instance entry, or a text parameter of the object that is empty by default (like the doors' `fire_rating`; empty means "not stated" and nothing is written). A library object that gives one of them a **default value** (a number, a word, `true`) in `opo::ifc.properties` or a parameter feeding it is refused by `opo check`. Today no object does (all 174 checked), so no existing file changes. Two nearby parameters are not in this list and stay as they are: `sanitary-washbasin.accessible` (default `false`, a geometry choice written only to `OPO_Parameters`) and `reference` on slabs and roofs (a geometric reference, top or bottom, not the IFC `Reference`). If an instance entry and an object's typed-in value differ, the **instance wins** and `opo check` warns, naming both. `IsExternal` and `LoadBearing` stay as today, from parameters the architect set.

### IFC 4 and IFC 4.3
The sets and properties are not identical in the two versions. `opo check` checks entries against IFC 4.3. The IFC 4 export writes an entry only if its set and property exist in IFC 4 with the same type; otherwise it **leaves the entry out and names it in a warning** (element, set, property, "not in IFC 4"). Never silently. A custom set is valid in both.

### Units
Values are SI and the file's unit assignment gives metre, square metre, cubic metre and radian only, so mass (kg), thermal transmittance (W/(m2K)) and temperature (K) take the IFC default, which is SI. A test writes `ThermalTransmittance = 0.21`, reads it back with IfcOpenShell and its unit helpers, and checks the value is 0.21 in W/(m2K) with no unit scale applied.

### An element written as several IFC elements
If a wall, slab or roof is ever written as several IFC elements (a wall split at a storey, a roof in parts), **each piece carries every entry**, with the same set, name, value and source. Today each instance is one IFC element.

### What does not change
Objects, parameters, geometry, drawings, quantities and the existing property sets are unchanged. A project without `ifc_properties` produces the same IFC as today. Curva may ignore the field.

## Drawbacks
- A project file carries data the library cannot validate against a norm; only its form is checked.
- Large projects need the field on many instances (200 walls with one rating). A table keyed by a name pattern would be shorter; see Alternatives.
- `Description` as the place for source and status is a convention, not an IFC field.

## Alternatives considered
- **A parameter on every object** (`fire_rating`): needs a default, and a default is a made-up rating; 170 objects would each grow the same parameters. Rejected.
- **A project table by rule** ("all walls named W-*: FireRating EI 60"). Shorter, but needs a query language; leave for a later proposal on top of this one.
- **Do nothing**: the architect keeps adding ratings by hand after every export, and a re-export loses them.
- **Allow `Qto_` values**: no, quantities are measured (spec chapter 7).

## Conformance tests
- `objects/instance-properties.json`: a wall and a slab with entries; the IFC has the sets and values, with `Description` for an entry with a source.
- Instance wins over the object's property of the same name; others stay.
- Errors: unknown set for the class, unknown property (with the near name), wrong type, enumeration word not listed, duplicate entry, `OPO_Parameters`, a `Qto_` set, a standard set the class does not allow.
- `remove: true` leaves a property out.
- A library object with a default value for a rating fails `opo check`; a text parameter that is empty by default does not. An instance entry that differs from a typed-in object value wins and warns.
- An entry valid in 4.3 but not in IFC 4: left out of the IFC 4 file with a warning naming it.
- `ThermalTransmittance` reads back as 0.21 W/(m2K).
- A split element: each piece carries the entries.
- A project without the field gives the IFC it gave before.
- IFC 4 and IFC 4.3 files both validate.

## Open questions
- Settled with the coordinator on 27 Dec: a door does not inherit its wall's rating, and there is one way to write an entry (no short key).
- To settle later: where the entry lives in IFCX, the instance node (as above) or `bsi::ifc::prop` on the node, with the IFCX mapping owner.
