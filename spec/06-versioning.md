# 6. Versioning and compatibility

- Spec uses semantic versions (1.0, 1.1, 2.0). Every file states its spec version.
- Minor versions only add; readers ignore unknown fields.
- Objects made for 1.x open in every later 1.x reader.
- Long-term rule: files made today must still open in ten years.
- A setting renamed with `aliases` (§4.2) keeps old files working: the engine reads the old name, and reports it so that the application can rewrite it. An alias stays for the whole life of the major version in which the rename was made and is removed only in a major version, with a line in the changelog. For a stable object, a rename with an alias is not a breaking change and needs no major version; removing an alias, or changing what a setting means, is.
