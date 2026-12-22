---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "opo-format/library (to_verify audit)"
spec_version: "0.2"
---

# 0042. Provenance for constants in formulas and for options of a choice

## Summary

`opo::provenance` today can only name a parameter default, a `values.*` entry or a `ruleset.values.*` entry. This proposal makes three additive changes: (1) a provenance path may end in `@<number>` (optionally `@<number>#<n>`), which names a **numeric literal inside a formula** (a derived value, a check, a recipe argument); (2) a provenance path may name **one option of a choice parameter** (`parameters.<name>.options.<value>`); (3) the YAML source gets one top-level map `provenance:` in `object.yaml` that is copied into `opo::provenance` of the type node. Nothing existing changes meaning: every old file stays valid and builds to the same package.

## Motivation

Decision 0017 says every value taken from a norm or a maker records its source and status. Two kinds of value cannot say so:

- **Constants inside formulas.** `heating-radiator` has `tube_count: "max(2, floor(length / 0.046))"` and `column_depth: "(column_rows - 1) * 0.045 + 0.025"`: tube sizes that are illustrative, in an expression. An inline `{value, status}` replaces a whole value, so it cannot mark one number among several in one string. Other examples: a 0.92 m recess check, a 1.0 m limit for a hinged door.
- **Options of a choice and market tables.** `electrical-socket-outlet` has `plate_preset` with options `eu_86` (86 mm) and `us_single_gang` (2¾ × 4½ in); the numbers sit in `plate_w` and `plate_h`. `site-furniture` and `appliance-kitchen-laundry` have parameters whose default is `0` meaning "use the typical size of the kind", and those typical sizes live in formulas.

The result is that `opo check` undercounts the values still to verify, and a `stable` object can pass the gate with unchecked numbers in it.

## Design

### 1. Paths may end in a literal selector

A provenance path is today `attribute.key.key…` (spec §4.14; lists are entered by the `name` or `id` of an element). A path may now end with a **selector** `@<number>`, optionally followed by `#<n>`:

```
rules.derived.tube_count.expr@0.046
recipe.plates_body.args.do@0.055#2
rules.checks.recess_ok.expr@0.92
```

- The part before `@` must name a **text value** (a formula). It is resolved as before.
- `<number>` is a decimal number as written in formulas (`0.046`, `2`, `1e-3`; an optional leading `-` is not part of the selector: write the digits). It selects every **numeric literal** of the formula that has that value (compared as numbers: `0.50` and `0.5` are the same). Numbers inside string literals (`"22"`) and parts of names (`wall2`) are not literals.
- `#<n>` (1-based) selects only the n-th occurrence of that literal, counted left to right. Without it, every occurrence is meant.
- A selector that matches no literal, or `#n` beyond the count, is an error of the check: the path "names no value".
- Status, source and note mean what they mean for a plain value: this number comes from there. Several entries may name different numbers of one formula. An entry for the whole formula (the path without `@`) is still allowed.

The selector does not change what the formula computes. It is data about the formula, like a note.

### 2. A path may name an option

`parameters.<name>.options.<value>` names the option `<value>` of a choice parameter (the option is the string in `options`). The option exists if `<value>` is one of the strings of `options`. It is used for what the option stands for as a whole: the market preset `eu_86`, a kind with its typical size. The numbers behind the option are marked with §1; the two entries may point at each other in their notes.

Option values with characters other than letters, digits and `_` cannot be addressed in this version.

### 3. YAML source: the `provenance` map

`object.yaml` may have a top-level key `provenance`: a map from a path (§1, §2, or any path allowed before) to `{source, status, note}` with the rules of decision 0017 (`norm` and `maker` need a `source`, the others a `note`).

```yaml
provenance:
  "rules.derived.tube_count.expr@0.046":
    {status: illustrative, note: "Tube pitch along the length; typical radiator size, no maker table entered."}
  "parameters.plate_preset.options.us_single_gang":
    {status: to_verify, note: "2¾ × 4½ in single gang plate: check against the US industry size."}
```

`opo build` copies the map into `opo::provenance` of the type node, together with the entries made from inline `{value, status}` objects. If the same path is given inline and in the map, the build is refused naming the path. Paths are validated by `opo check` against the built object.

Layer files keep their own forms (`values` and `ruleset` entries are inline). The map is allowed in `object.yaml` only.

### 4. Schema, check and reports

- `schema/0.1/provenance.json`: the path pattern accepts the selector suffix. The structure of an entry is unchanged.
- `opo check`: a path with a selector resolves to a string, and the literal (and `#n`) exists; a path with an option resolves to a string of `options`. The `to_verify` list counts these entries like any other.
- `schema/source/0.1/object.json`: the `provenance` key.

## Drawbacks

- A selector breaks when the formula is edited and the number changes; the check reports it, which is what we want (the note was about that number).
- Literals are found by a simple scan of the formula text, not by a FEEL parse. A number that is part of a larger token (an identifier, a string) is skipped; this is specified in §1.
- Two numbers with the same value but different meaning in one formula cannot be told apart without `#n`.

## Alternatives considered

- **Inline `{value, status}` anywhere a number appears in a formula.** It would make formulas into data structures and break FEEL-as-string. Rejected.
- **Move constants into parameters or `values`.** It changes objects and their interface, and some constants (a tube pitch) are not meant to be edited. Rejected as the only fix; authors may still do it.
- **Paths by position (character offset).** Fragile; the literal is stable and readable.

## Conformance tests

`conformance/provenance/paths.json` (see its README entry): a small node and a list of paths, each valid or refused: a literal that exists once, in two places (all), with `#2`, `#3` beyond the count (refused), a literal in a string (refused), `0.50` against `0.5` (valid), an option that exists and one that does not, a selector on a non-formula (refused), and the existing paths (still valid).

## Open questions

1. Should layer files get the map too? Not needed by the library today; left out.
2. Should a selector accept a negative number? No: the minus sign is an operator in formulas.
