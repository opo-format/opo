---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/opo-rs#101"
spec_version: "0.2"
---

# 0022. Property set values come from `opo::ifc.properties` first, then from parameters

## Summary

`opo::ifc.property_sets` names, for each IFC property set, the properties an object writes in it. The schema says each value comes from "parameters of the same name". Objects use it differently: the example door names IFC properties (`LiningDepth`, `PanelOperation`) whose formulas are in `opo::ifc.properties` under `bsi::ifc::prop::LiningDepth` and so on, while its parameters are called `lining_depth`. A writer that follows the schema finds no such parameter and writes the set empty. This proposal makes a name in `property_sets` look up `bsi::ifc::prop::<name>` in `opo::ifc.properties` first, and a parameter of the same name only if there is none. It also says how the value is typed.

## Motivation

The single swing door in the conformance fixtures (`conformance/fixtures/examples/door/single-swing-door`) has:

```json
"properties": {
  "bsi::ifc::prop::LiningDepth": "lining_depth",
  "bsi::ifc::prop::PanelOperation": "\"SWINGING\"",
  "...": "..."
},
"property_sets": {
  "Pset_DoorLiningProperties": ["LiningDepth", "LiningThickness", "CasingThickness", "CasingDepth", "ThresholdThickness", "ThresholdDepth"],
  "Pset_DoorPanelProperties": ["PanelDepth", "PanelWidth", "PanelOperation", "PanelPosition"]
}
```

Its own note says IFC 4.3 deprecates `IfcDoorLiningProperties` and `IfcDoorPanelProperties` in favour of these two property sets. The door has no parameter called `LiningDepth`, so an export by the schema's rule has no `Pset_DoorLiningProperties` and no `Pset_DoorPanelProperties`. Checked with `opo-rs` at `c7ea77a`: the door's IFC file has only `OPO_Parameters`.

Renaming the door's parameters to IFC's names would break every layer and size catalogue that sets `lining_depth`, and parameter names in OPO are lower case with underscores.

## Design

### 1. Where a value comes from

For each property set *S* in `opo::ifc.property_sets` and each name *N* listed under it, the writer takes, in this order:

1. the FEEL expression at key `bsi::ifc::prop::N` of `opo::ifc.properties`, if there is one;
2. else the parameter named *N*, if there is one;
3. else nothing: *N* is not written, and `opo check` warns that it has no source.

An expression that evaluates to `null` writes nothing for *N* (the door's `CasingThickness` when it has no casing). A set with nothing left in it is not written.

### 2. The same value in two places

A `bsi::ifc::prop::N` key may be listed in a property set and also be an attribute of the element (`OverallWidth` of a door, as opo-rs writes it). Both are written: the attribute and the property hold the same value. A key that no property set lists is written only as an attribute where IFC has one, as today.

### 3. How the value is typed

The writer types the value by the IFC property template of *S* where it knows it (`IfcPositiveLengthMeasure` for `LiningDepth`, `IfcNormalisedRatioMeasure` for `PanelWidth`, `IfcLabel` with an enumeration for `PanelOperation`). Otherwise it types it by the parameter's kind, and failing that by the JSON type of the value, as today.

### 4. Schema text

The description of `property_sets` in `schema/0.1/ifc.json` changes to: "Either a note, or property set name → property names. Each value is the expression at `bsi::ifc::prop::<name>` in `properties`, else the parameter of the same name (proposal 0022)." The structure of the schema does not change.

## Drawbacks

- Two sources for one name: an object that has both a parameter `PanelWidth` and a key `bsi::ifc::prop::PanelWidth` gets the key's value, which may surprise its author. `opo check` should warn when both exist and differ.
- Writers need the IFC property templates to type values well. Without them the type falls back to the parameter's kind, which may be `IfcLengthMeasure` where IFC asks for `IfcPositiveLengthMeasure`.

## Alternatives considered

- **Rename the door's parameters to IFC's names.** Breaks the size catalogues and the naming convention for parameters.
- **List expressions in `property_sets` instead of names** (`{"Pset_DoorLiningProperties": {"LiningDepth": "lining_depth"}}`). Clear, but repeats what `properties` already holds and changes the schema's structure.
- **Keep the schema's rule and drop the two sets from the door.** Loses data IFC 4.3 asks doors to carry in property sets.

## Conformance tests

On the example door with its default values (fixture `single-swing-door`), each length checked to 1e-9:

1. `Pset_DoorLiningProperties` holds `LiningDepth`, `LiningThickness`, `CasingThickness`, `CasingDepth` and `ThresholdThickness`, each equal to the door's own value of `bsi::ifc::prop::<name>` in the fixture.
2. `ThresholdDepth` is not written when the door has no threshold (its expression gives `null`).
3. `Pset_DoorPanelProperties` holds `PanelDepth`, `PanelWidth` (1, typed `IfcNormalisedRatioMeasure`), `PanelOperation` (`SWINGING`) and `PanelPosition` (`MIDDLE`).
4. An object with a parameter `Foo` and no `bsi::ifc::prop::Foo`, listing `Foo` in a set: `Foo` comes from the parameter (today's rule still works).
5. An object listing a name with neither source: the name is not written and `opo check` warns.

## Open questions

1. **Order of the two sources.** Recommendation: `properties` first, as in section 1, because it is the IFC-facing mapping and parameters are the object's own names.
2. **Warn or fail when a listed name has no source.** Recommendation: warn; an object can list a set's full template and fill only what it knows.
