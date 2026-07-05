# SPEC: kir-logseq-adapter

Knowledge IR → Logseq mapping specification.

## 1. Input Contract

Reads Knowledge IR from YAML files produced by `kir compile`. The adapter
consumes the `knowledge_ir.yaml` artifact. Schema:

```yaml
compiler_version: "2.0.0"
schema_version: "1.1.0"
prompt_version: "1.0"
source_document_ids: [doc-1, doc-2]
concepts: [...]
relations: [...]
taxonomy: {nodes: [...], edges: [...]}
aliases: [...]
conflicts: [...]
diagnostics: [...]
pass_manifest: [...]
```

See [KIR domain models](https://github.com/compile-knowledge/kir/tree/main/src/kir/core/domain/models)
for field-level documentation.

## 2. Mapping Rules

### 2.1 Concept → Page

Each `Concept` produces one `.md` file at `pages/{slug}.md`.

| KIR field | Logseq output |
|-----------|---------------|
| `canonical_name` | Page title (H1) and filename slug |
| `aliases` | `alias:: alias1, alias2` in frontmatter |
| `category` | `tags:: [[CategoryPage1]], [[CategoryPage2]]` in frontmatter (split on `/`) |
| `definition_candidates[is_preferred=true]` | Primary definition block quote |
| `definition_candidates[is_preferred=false]` | Listed under "## Alternative Definitions" |
| `provenance` | Footer with source links `source:: [[SourceDoc]]` |

**Filename slug rules:**
- Lowercase, replace spaces with `-`, strip non-alphanumeric (except `-` and `_`)
- Max 100 chars, truncate with hash suffix if collision
- Example: `"Authentication Method"` → `authentication-method.md`

**Page template:**
```markdown
---
title: {canonical_name}
alias:: {aliases, comma-separated}
tags:: {category pages, as [[wikilinks]]}
---

# {canonical_name}

> {preferred definition text}

## Alternative Definitions
- {definition 2}
- {definition 3}

## Related Concepts
{[[wikilinks]] to related concepts via relations}

---
source:: [[{source_document_id}]]
```

### 2.2 Relation → Links

`Relation` objects become `[[wikilinks]]` on **source** concept page and
backlinks on **target** page.

| relation_type | Rendering |
|---------------|-----------|
| `depends_on` | `depends on [[target]]` |
| `part_of` | `part of [[target]]` |
| `implements` | `implements [[target]]` |
| `uses` | `uses [[target]]` |
| `authenticates_with` | `authenticates via [[target]]` |
| `deprecated_by` | `deprecated by [[target]]` |
| `has_instance` | `has instance [[target]]` |
| `related_to` | `related to [[target]]` |
| unknown (future) | `→ [[target]]` (generic relation type label) |

Relations are grouped under `## Related Concepts` on the source concept page,
one per line with relation type prefix.

### 2.3 Taxonomy → Namespace Pages + Tags

`Taxonomy` is a polyhierarchy. Mapping:

1. **Each TaxonomyNode** with `concept_ids` → **namespace page** at `pages/{facet}/{label}.md`
   with hierarchical properties and child list.
2. **Each TaxonomyEdge** → `tags:: [[parent]]` property on child concept pages, using
   `is_main_parent=true` for primary tag.

**Namespace page template:**
```markdown
---
title: {label}
facet:: {facet}
---

# {label}

## Concepts
{list of [[links]] to concepts under this node}
```

**Namespace parent page** includes `## Subcategories` with links to child nodes.

### 2.4 Conflict → Callout Blocks

Each `Conflict` produces:

1. A **callout block** on each affected concept page:
   ```markdown
   WARNING:: {severity} conflict: {description}
     Type: {conflict_type}
     Source: {source_pass}
   ```

2. An **index page** at `pages/conflicts.md` listing all conflicts grouped by severity.

| severity | Callout type |
|----------|-------------|
| `error` | `WARNING::` |
| `warning` | `CAUTION::` |
| `info` | `TIP::` |

### 2.5 Alias → Redirect Pages

Each `AliasEntry` produces a stub redirect page:
```markdown
---
title: {alias_name}
alias:: {canonical_concept_id}
---

# {alias_name}

> This is an alias for [[{canonical_concept_id}]]
```

## 3. Graph Configuration

Generate `logseq/config.edn`:
```clojure
{:default-home {:page "index"
                :journal "journals"}
 :pages-directory "pages"
 :journals-directory "journals"
 :preferred-format :markdown
 :hidden [:properties :macros]}
```

## 4. Reconciliation Mode

On re-run, the adapter MUST:

1. Track which blocks/headings it generated (via HTML comment markers):
   ```markdown
   <!-- kir:generated:concept:auth start -->
   ... generated content ...
   <!-- kir:generated:concept:auth end -->
   ```
2. Replace only generated blocks, preserving user content outside markers.
3. Generate new pages for new concepts without touching existing user-only pages.
4. **Never delete** pages or blocks without markers.

## 5. Edge Cases

- **Concepts without relations**: page still generated, no "Related Concepts" section.
- **Concepts without taxonomy**: no `tags::` property, category = "uncategorized".
- **No preferred definition**: use first definition candidate as preferred.
- **Duplicate concept names after slugging**: append numeric suffix `-2`, `-3`.
- **Non-ASCII canonical names**: transliterate to ASCII for filename, keep original as title.
- **Empty Knowledge IR**: generate minimal graph with only an index page.
- **Circular relations**: render all, no special handling (graph is directed).

## 6. Implementation Notes

- Read Knowledge IR via `ruamel.yaml.YAML(typ="safe")` — matches KIR's serialization.
- Build in-memory lookup maps (concept_id → Concept, concept_id → Relations) for O(1) access.
- Generate pages in dependency order: namespace pages first, then concept pages, then index pages.
- **No KIR import dependency** — treat the YAML schema as a stable contract. Validate `schema_version` on read.
