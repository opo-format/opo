# Decision records

One file per decision (MADR style, see 0001). Accepted records are not rewritten; a new record supersedes an old one.

| # | Decision | Date | Status |
|---|---|---|---|
| 0001 | [Record decisions as numbered decision records](0001-record-decisions-as-numbered-decision-records.md) | 2026-11-24 | accepted |
| 0002 | [An .opo file is an IFCX document with an opo:: extension](0002-an-opo-file-is-an-ifcx-document-with-an-opo-extension.md) | 2026-11-23 | accepted |
| 0003 | [Formulas use a FEEL subset](0003-formulas-use-a-feel-subset.md) | 2026-11-23 | accepted |
| 0004 | [Every .opo is a zip package](0004-every-opo-is-a-zip-package.md) | 2026-11-23 | accepted |
| 0005 | [Values are stored in metres and degrees](0005-values-are-stored-in-metres-and-degrees.md) | 2026-11-23 | accepted |
| 0006 | [2D drawings use semantic line classes](0006-2d-drawings-use-semantic-line-classes.md) | 2026-11-23 | accepted |
| 0007 | [Sketch constraints are solved by the application](0007-sketch-constraints-are-solved-by-the-application.md) | 2026-11-23 | accepted |
| 0008 | [Library objects are based on open sources, IFC and published norms](0008-library-objects-are-based-on-open-sources-ifc-and-published-norms.md) | 2026-11-23 | accepted |
| 0009 | [European values come from EN and ISO norms only](0009-european-values-come-from-en-and-iso-norms-only.md) | 2026-11-24 | accepted |
| 0010 | [Every IFC element class has a class template](0010-every-ifc-element-class-has-a-class-template.md) | 2026-11-24 | accepted |
| 0011 | [Materials and hatches are embedded in objects](0011-materials-and-hatches-are-embedded-in-objects.md) | 2026-11-24 | accepted |
| 0012 | [Single maintainer with AI agents; decisions by the maintainer](0012-single-maintainer-with-ai-agents-decisions-by-the-maintainer.md) | 2026-11-24 | accepted (merging: superseded by 0019) |
| 0013 | [Split into separate repositories](0013-split-into-separate-repositories.md) | 2026-11-24 | accepted |
| 0014 | [Objects are written in YAML and compiled to .opo](0014-objects-are-written-in-yaml-and-compiled-to-opo.md) | 2026-11-24 | accepted |
| 0015 | [All tooling is Rust; the Python prototypes are retired](0015-all-tooling-is-rust-the-python-prototypes-are-retired.md) | 2026-11-24 | accepted |
| 0016 | [One source of truth; generated files are never edited or committed](0016-one-source-of-truth-generated-files-are-never-edited-or-committed.md) | 2026-11-24 | accepted |
| 0017 | [Every value records its source and status](0017-every-value-records-its-source-and-status.md) | 2026-11-24 | accepted |
| 0018 | [Proposals and objects move through maturity stages](0018-proposals-and-objects-move-through-maturity-stages.md) | 2026-11-24 | accepted |
| 0019 | [Protected main, with direct push and merge for the maintainer and agents](0019-protected-main-with-maintainer-and-agent-bypass.md) | 2026-11-24 | accepted |
| 0020 | [Layers only add; rule sets are their own nodes; values merge through inheritance](0020-layers-only-add-rule-sets-are-nodes-values-merge.md) | 2026-11-24 | accepted |
| 0021 | [OPO is Curva's object format](0021-opo-is-curvas-object-format.md) | 2026-11-26 | accepted |
| 0022 | [Recipes describe exact geometry; each application builds it with its own engine](0022-recipes-describe-exact-geometry.md) | 2026-11-26 | accepted |
| 0023 | [Objects are plain YAML with shared building blocks; generator scripts only while testing](0023-objects-are-plain-yaml-generators-only-while-testing.md) | 2026-11-26 | accepted |
| 0024 | [Elevations are seen from outside](0024-elevations-are-seen-from-outside.md) | 2026-11-26 | accepted |
| 0025 | [Curva work happens in Curva, under its own rules; wall and door first](0025-curva-work-happens-in-curva.md) | 2026-11-26 | accepted |
| 0026 | [Wall joins: the application finds them, OPO computes them](0026-wall-joins-split-between-application-and-opo.md) | 2026-11-26 | accepted |
| 0027 | [Levels of detail follow shared part categories](0027-levels-of-detail-follow-part-categories.md) | 2026-11-26 | accepted |
| 0028 | [A wall is one solid; its layers are drawn, not modelled](0028-a-wall-is-one-solid-layers-are-drawn.md) | 2026-11-26 | accepted |
| 0029 | [Applications get exact geometry only; no meshes](0029-applications-get-exact-geometry-only.md) | 2026-12-06 | accepted |
| 0030 | [The engine mirrors hosted objects for their flips](0030-the-engine-mirrors-hosted-objects-for-their-flips.md) | 2026-12-14 | accepted |
| 0031 | [Every layered element is one solid; its layers are drawn, not modelled](0031-every-layered-element-is-one-solid-layers-are-drawn.md) | 2026-12-22 | accepted |
| 0032 | [Two layers of one element keep the line between them](0032-layers-of-one-element-keep-their-line.md) | 2026-12-22 | accepted |
| 0054 | [Screw-shaped parts are approximated in IFC, within a stated distance](0054-screw-shaped-parts-are-approximated-in-ifc.md) | 2026-12-22 | accepted |

New record: copy `template.md`, take the next number, open a pull request.
