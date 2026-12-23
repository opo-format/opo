---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/library (to_verify audit)"
spec_version: "0.2"
---

# 0042. Provenance for numbers in formulas and for options of a choice

## Summary

`opo::provenance` today can only name a parameter default, a `values.*` entry or a `ruleset.values.*` entry. This proposal makes three additive changes: (1) a number that a formula, a check or a recipe argument uses can be given a **name** in the type node's `opo::values` (a *named constant*), which the expression reads by name; its provenance is the existing path `values.<name>`; (2) a provenance path may name **one option of a choice parameter** (`parameters.<name>.options.<value>`); (3) the YAML source gets two top-level maps in `object.yaml`: `values:` (the constants) and `provenance:` (entries that cannot be written inline, such as an option). Nothing existing changes meaning: every old file stays valid and builds to the same package.

## Amendment (before any use)

The first merged text (opo#170) let a path end in `@<number>` or `@<number>#<n>` to point at a numeric literal inside a formula. Before any object used it, this was replaced by named constants. Why:

- A selector identifies a number **by its value or position**. Correcting the number (0.046 to 0.0455) or reordering the formula breaks the link, and the entry then says "names no value" for the very number that was just fixed.
- The check scanned formula text for literals, a second, weaker reader of the formula language next to the FEEL parser.
- A named constant makes the number visible, named and editable in one place, and the formula reads better (`length / tube_pitch`).

What stays: the option paths (§2) and the `provenance:` map (§3). The `@` form was never released (it is in no opo-rs release; the opo-rs tag 0.3.0 does not have it), so it is removed, not deprecated.

## Motivation

Decision 0017 says every value taken from a norm or a maker records its source and status. Two kinds of value cannot say so:

- **Constants inside formulas.** `heating-radiator` has `tube_count: "max(2, floor(length / 0.046))"` and `column_depth: "(column_rows - 1) * 0.045 + 0.025"`: tube sizes that are illustrative, in an expression. An inline `{value, status}` replaces a whole value, so it cannot mark one number among several in one string. Other examples: a 0.92 m recess check, a 1.0 m limit for a hinged door.
- **Options of a choice and market tables.** `electrical-socket-outlet` has `plate_preset` with options `eu_86` (86 mm) and `us_single_gang` (2¾ × 4½ in); the numbers sit in `plate_w` and `plate_h`.

The result is that `opo check` undercounts the values still to verify, and a `stable` object can pass the gate with unchecked numbers in it.

## Design

### 1. Named constants

The type node's `opo::values` may hold **named constants**: a map from a snake_case name to a number, text, boolean or list (not `null`). Formulas, derived values, checks and recipe arguments read a constant by its name, like a parameter. A constant is not an input: it has no label and is not shown to the user.

- The name must not be the name of a parameter, a slot or a derived value (an error of the check).
- A variant or an instance may give its own `opo::values` entry of the same name; it wins over the constant. Variants inherit the type node, so they carry the constants too (the merge of §4.14 and decision 0020 is unchanged).
- Provenance of a constant is the existing path `values.<name>`.

`values` needed no change in what an expression may read, except this one: before, expressions read only parameters, slots, host inputs and derived values, and `opo::values` of the type node was not read by the engine (it held the overrides of variants and instances). The engine now puts the type node's `opo::values` into the scope below the parameters. That is the minimum change that makes the mechanism work, and it is part of this proposal.

In `object.yaml`, `values:` is a top-level map; each entry may be a plain value or `{value, status, source, note}` (decision 0017). `opo build` strips the inline provenance into `opo::provenance` under `values.<name>` and writes the plain values to `opo::values` of the type node.

```yaml
values:
  tube_pitch: {value: 0.046, status: illustrative, note: "Tube pitch along the length; typical size, no maker table."}
rules:
  derived:
    tube_count: "max(2, floor(length / tube_pitch))"
```

### 2. A path may name an option

`parameters.<name>.options.<value>` names the option `<value>` of a choice parameter (the option is the string in `options`). The option exists if `<value>` is one of the strings of `options`. It is used for what the option stands for as a whole: the market preset `eu_86`, a kind with its typical size. The numbers behind the option are named constants (§1); the two entries may point at each other in their notes.

Option values with characters other than letters, digits and `_` cannot be addressed in this version.

### 3. YAML source: the `provenance` map

`object.yaml` may have a top-level key `provenance`: a map from a path to `{source, status, note}` with the rules of decision 0017 (`norm` and `maker` need a `source`, the others a `note`).

```yaml
provenance:
  "parameters.plate_preset.options.us_single_gang":
    {status: to_verify, note: "2¾ × 4½ in single gang plate: check against the US industry size."}
```

`opo build` copies the map into `opo::provenance` of the type node, together with the entries made from inline `{value, status}` objects. If the same path is given inline and in the map, the build is refused naming the path. Paths are validated by `opo check` against the built object. Layer files keep their own forms. The map is allowed in `object.yaml` only.

### 4. Schema, check and reports

- `schema/0.1/provenance.json`: the path pattern is `attribute.key…` (as before 0042).
- `opo check`: a path with an option resolves to a string of `options`; a `values.<name>` path resolves to a constant; a constant whose name is a parameter, slot or derived value is an error. The `to_verify` list counts these entries like any other.
- `schema/source/0.1/object.json`: the `values` and `provenance` keys.

## Drawbacks

- A constant is a new kind of name in the scope. A constant that the author later wants the user to edit must be turned into a parameter (an interface change, as it would be today).
- A formula that used a literal now needs a rewrite to use the name; this is a source change that does not change what the object builds.

## Alternatives considered

- **Selectors `@<number>` and `@<number>#<n>` (the first text of this proposal).** Rejected in the amendment above: they name a number by value or position, so correcting the number breaks the link.
- **Paths by position (character offset).** Fragile: any edit of the formula moves it.
- **Inline `{value, status}` anywhere a number appears in a formula.** It would make formulas into data structures and break FEEL-as-string. Rejected.
- **Move constants into parameters.** It changes the interface of the object and offers the user numbers (a tube pitch) that are not meant to be edited. Rejected as the only fix; authors may still do it where the number is an input.

## Conformance tests

`conformance/provenance/paths.json` (see its README entry): a small node (parameters, `opo::values`, rules, recipe) and a list of paths, each valid or refused: a parameter default, a constant that exists and one that does not, a whole formula, a check, a recipe argument, an option that exists (also one written with digits) and one that does not, an option of a parameter that is not a choice, and malformed paths, among them the withdrawn `@<number>` and `@<number>#<n>` forms (refused as malformed). The opo-rs tests also check that a constant is read by a formula and that a constant named like a parameter is refused.

## Open questions

1. Should layer files get the `provenance:` map too? Not needed by the library today; left out.
