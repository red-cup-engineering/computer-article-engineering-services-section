---
name: next-spec-target
description: "Apply the priority rules to choose which missing specification to write next."
---

# Apply the priority rules to choose which missing specification to write next

## Inputs

`excluded` — optional list of ids to skip (default empty)

## Result

`target` — a kebab-case id of the concept most in need of a spec,
or `"texture-c4-diagram"` when all concepts are specced

---

Inference rules (apply in order; first non-empty result wins).

Before applying any rule: remove all ids in `excluded` from consideration.

1. **Missing-spec rule.**
   Collect every `[text](../../../../../../../../../../../../../../../../../../../../public-services-section/services/personal-services-section/services/emsenn-services-section/lib/legacy/2026-08-19-personal-glossary-source-residue/path/to/id.md)` link target appearing in any file under `spec/` and `skills/`.
   For each linked `id`:
   - If a spec file exists with frontmatter `id: {id}`: skip (already specced).
   - If a `math/*.md` file exists with frontmatter `id: {id}`: skip (math unit,
     not a missing spec).
   - Otherwise: add to `unspecced`.
   If `unspecced` is non-empty:
   count link occurrences per id.
   Output the id with the highest count as `target`.
   Tie-break:
   alphabetical.

2. **Frontmatter-incomplete rule.**
   Scan all `spec/*.md` files for missing required fields in the front matter (`id`, `description`).
   If any exist:
   output the first such file's id as `target`.

3. **Math-without-spec rule.**
   Collect all `id:` values from `math/*.md` frontmatter.
   For each, check whether a spec file exists with that id.
   Collect missing as `math_unspecced`.
   If non-empty:
   output the id appearing most frequently as a link target across `math/` files as `target`.
   Tie-break:
   alphabetical.

4. **Diagram-work rule.**
   All three rules returned empty —
   all linked concepts have spec files.
   The remaining job is to advance the C4 diagram.
   Output `target = "texture-c4-diagram"`.
