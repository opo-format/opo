---
stage: 2          # 0 idea | 1 draft | 2 candidate | 3 final | withdrawn | rejected
issue: "#NN"
spec_version: "0.2"
---

# 0074. Old names of a setting keep working (aliases)

Approved by the maintainer on 2026-12-27 (his message "Agreed to everything", in reply to the coordinator's summary of this proposal). The engine part may now be built. Limit still in force: no library object lists a former name until Curva and Curva Lite have updated their engine to a version that reads `aliases`, so no setting is renamed yet (an older engine refuses an unknown field).

## Summary
A parameter (a "setting") may list `aliases`: its former names. Wherever a value arrives from outside the object by name, the engine reads a value stored under a former name as the value of the current setting. Saved files, variants and nesting objects keep working after a setting is renamed, and the engine tells the application which names it translated so the application can rewrite them at the next save.

## Motivation
Today a setting has one name and that name is its identity. A placed object stores its values by name (`spec/03`, instance), a variant is a named set of values, a nesting object passes values down by name (`spec/04` 4.9), and applications and `opo render --values` give values by name. If a library maintainer renames `wall_thickness` to `sheet_thickness`, every one of those loses the value: the setting falls back to its default and the user's size changes without the user being asked. Today the engine names an undeclared value in a warning (`Object::unknown_names`, opo-rs#482, with the closest declared name), but it still ignores the value, and an application that does not show warnings shows nothing. The format has an alias only for a whole object (`status: deprecated`, `replaced_by`) and a rule that a breaking change to a stable object bumps its major version (`docs/workflow.md`), which does not help a file that is already saved.

A check of the library (`library/consistency-check.md`, 27 Dec 2026, 174 objects, 3,026 settings) found names that should change for clarity: `mount_height` (15 different meanings), `wall_thickness` (sheet metal in 27 objects), `carcass_material` / `carcase_material`, `start_extension` / `extension_start`, `fall` (a ratio in one object, degrees in another). Without aliases these either stay unclear for ever or break saved files.

Example: `duct-segment` has `wall_thickness` (0.0008 m). The maintainer renames it `sheet_thickness`. A saved file that sets `wall_thickness: 0.001` today loses the value. With `aliases: [wall_thickness]` on `sheet_thickness`, the file still gives 0.001.

## Design
1. **Field.** A parameter may have `aliases`: a list of strings, most recent former name first. Absent means empty. In the YAML source it is a key of the parameter; in the object file it is an attribute of the parameter's node. The JSON Schemas for both forms get the optional `aliases` array (unique strings, each a valid setting name).
2. **Names must stay unique.** An alias must not equal the name of any parameter, input slot, derived value or named value (`values`) of the same object, and must not be listed under two settings, or twice. `opo check` reports each case as an error that names the alias and the settings.
3. **Where aliases are read.** Wherever values are supplied by name from outside the object: the instance's stored values, the values of a variant (type), the values a nesting object passes to a nested object, the `values` of an instance `overrides` entry of a grid (they store values by setting name of the component), and the values an application or `opo render --values` gives to the engine. If a name is not a parameter but is an alias of one, the value is the value of that parameter.
4. **Where aliases are not read.** Formulas, recipe arguments and layouts inside the object use the current name only; an alias there stays an unknown name, as now. Provenance paths (`parameters.<name>.default`) use the current name only. This keeps the object's own source free of two names.
5. **Both the current name and an alias given.** The current name wins. The alias value is ignored, and if the two values differ the engine reports one warning `alias_ignored` that names both. If the values are equal nothing is reported.
6. **Two aliases of one setting given.** The one listed first in `aliases` wins; the engine reports `alias_ignored` for each other one whose value differs.
7. **What the engine returns.** The evaluation result lists `renamed`: pairs `{alias, name}` for every alias it translated. An application may rewrite its saved values with the current names at the next save only when the saved file also refers to an object version that declares those names (the version that added the alias or a later one). If the file still refers to an older version of the object, the old names stay, because the older object would not know the new ones. An application must keep reading old names for as long as it opens old files.
8. **Options of a choice.** A choice parameter may have `option_aliases`: a map from a former option value to a current option. A value read from outside the object (the same places as item 3) that is not an option but is an alias of one is read as that option, and reported in `renamed` as `{option_alias, option, name}`. An option alias must not equal a current option or be listed twice; `opo check` reports it.
9. **Saved types, variants and presets.** A variant or a saved preset inside the object is part of the object: it uses current names (the maintainer updates it with the rename). A variant, preset or type saved by an application, or stored in another object, may carry old names and old option values; they are read through items 3 and 8.
10. **Only for the same thing.** An alias is for a setting whose meaning and unit are the same as before. A setting whose meaning, reference point or unit changed (for example `fall` going from a ratio to degrees, or `mount_height` from centre to underside) gets a new name and no alias. The old name is dropped, so a stored value is not read wrongly: the setting falls back to its default and the engine names the unknown value in its warning, as it does today. `opo check` cannot see a change of meaning (it judges one file on its own), so the rule is written in the library's AGENTS.md and the pull request says why the meaning is unchanged; review decides.
10a. **A dropped name is not used again.** The object may list `retired_names`: names that were dropped because their meaning changed. `opo check` reports as an error a parameter, slot, derived value, named value or alias that takes a retired name, so old files cannot be read with a different meaning. A value given under a retired name is ignored and the warning says the name is retired.
11. **How long.** An alias stays for the whole life of the major version in which the rename was made and is removed only in a major version, with a line in the changelog. Applications should rewrite names from `renamed` at the next save, so old names fade out of files.
12. **Lifecycle.** For a stable object, a rename with an alias is not a breaking change and needs no major version. Removing an alias, or changing what a setting means, is breaking.
13. **Older engines.** An engine that does not know `aliases` refuses an object that has the field: the parameter record is closed, and loading gives `unknown field `aliases``, checked on the engine now in the library pin (`opo build` stops with an error; a built object file fails the same way). The same holds for `option_aliases` and `retired_names`. So the field is a new minor version of the format. An application must move to the new engine before the library uses aliases, and the library pin moves first. Library maintainers add no alias before the applications named in the release notes have upgraded.
14. **Library rule.** A rename in the library is its own pull request ("Mechanical changes go in their own pull request"), states the old and new name, and adds the alias in the same pull request.

## Drawbacks
- Old names never quite disappear; each alias is a name that nobody else may use.
- Applications that write names (not only read them) must follow `renamed` to move on; until they do, files carry the old name.
- A little more work in the engine when values come in.

## Alternatives considered
- **Do nothing and bump the major version.** Breaks every saved file with no message; applications must carry their own migration tables.
- **One `renamed_from` string.** Simpler, but a setting renamed twice would need a chain; a list is no harder.
- **A migration script in the applications.** Each application invents its own table; the library knows the old names best.
- **Read aliases inside formulas too.** Keeps old source working, but leaves two names for one thing in the same file and makes `opo check` unable to say which one is current.

## Conformance tests
- A parameter with `aliases: [old]`: a value given as `old` is read as the value of the parameter; `renamed` lists `{old, name}`.
- An alias listed under two settings, or equal to a current setting, option or other name of the object: `opo check` error.
- An option alias: a value given as the old option is read as the new option; an option alias equal to a current option is an error.
- A preset or variant saved with an old name and an old option value is read correctly.
- Both `name` and `old` given with different values: `name` wins, one `alias_ignored` warning. Same value: no warning.
- Two aliases given, no `name`: the first listed wins; the other with a different value gives `alias_ignored`.
- An alias equal to a parameter, slot, derived value or named value name, or to an alias of another parameter: `opo check` error.
- A formula that uses an alias: still an unknown name.
- A nesting object passing a value under a nested object's alias; a variant storing a value under an alias.
- A `retired_names` entry taken by a setting, slot, derived value, named value or alias: `opo check` error; a value under a retired name is ignored with a warning that says so.
- The `values` of a grid `overrides` entry given under an alias are read as the current name.
- A parameter with no `aliases`: every existing conformance result is unchanged.
- An older engine refuses an object with `aliases` (recorded as a known break in the release notes, not a conformance test).

## Open questions
- How many releases should a library keep an alias? The maintainer agrees with the life of the major version; this is recorded here so it is easy to change.
- Does the format version (`spec_version`) number this change 0.3, or is it an addition within 0.2 with the engine version as the gate?
