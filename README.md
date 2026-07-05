# kir-logseq-adapter

Knowledge Reconciler: Knowledge IR → Logseq graph.

## What

Projects the canonical [Knowledge Intermediate Representation (KIR)](https://github.com/compile-knowledge/kir)
into a **Logseq graph** — a directory of interlinked Markdown files with `[[wikilinks]]`,
Logseq-specific frontmatter, and hierarchical page organization.

This is a **one-way reconciler** (desired-state projection), not a bidirectional sync.
Manual edits to generated Logseq pages may be preserved across re-projections (reconciliation
pattern), but manual wiki edits do **not** flow back into the Knowledge IR.

## Architecture

```
Knowledge IR (YAML)
        │
        ▼
  kir-logseq-adapter
        │
        ▼
  Logseq graph (Markdown + [[wikilinks]])
```

Performs **no semantic reasoning** — all semantic decisions were already made by the
KIR Knowledge Compiler. This adapter only maps a stable semantic model to Logseq's
conventions.

## Input

- Path to Knowledge IR directory (YAML files produced by `kir compile`)
- Knowledge IR schema (see [KIR domain models](https://github.com/compile-knowledge/kir/tree/main/src/kir/core/domain/models))

## Output

- Logseq graph directory:
  - `pages/` — one `.md` file per Concept
  - `journals/` — optional date-keyed index pages
  - `logseq/config.edn` — graph configuration
  - `logseq/custom.css` — optional styling

## Key Design Decisions

1. **One page per Concept** — each canonical concept becomes a Logseq page
2. **Relations become [[wikilinks]]** — directed relations rendered as inline or property links
3. **Taxonomy → namespace pages + tags** — hierarchy nodes become namespace pages; leaf concepts get `tags::` properties
4. **Conflicts → callout blocks** — conflicts rendered as Logseq warning/tip callouts on affected pages
5. **Aliases → frontmatter `alias::`** — canonical name is the page title; aliases live in page properties
6. **Reconciliation mode** — on re-run, updates existing pages without destroying manual user content outside generated blocks

## Dependencies

- Python 3.13+
- ruamel.yaml (reading KIR YAML)
- No KIR source dependency — consumes Knowledge IR YAML as a stable contract

## Status

**Stub** — this repository contains the architectural specification.
Implementation is pending (post-M3).

See [SPEC.md](SPEC.md) for the detailed mapping specification.
