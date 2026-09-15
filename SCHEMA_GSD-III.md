---
type: reference
title: "Wiki Schema — GSD-III"
description: "The authoritative wiki conventions reference: page format, frontmatter, evidence grading, and operations."
up: "[[Home_GSD-III]]"
tags: [conventions, schema]
lifecycle: active
sources: ["https://github.com/la3d/llm-wiki-colab"]
updated: 2026-09-11
---

# Wiki Schema — GSD-III

This file is the authoritative conventions reference for this wiki. It defines the page format, frontmatter, page types, evidence grading, ontology binding, tag taxonomy, cross-linking rules, epistemic safeguards, and the domain scope + operations pointers. Read it before non-trivial wiki work; when in doubt, defer to this file. Based on the [llm-wiki pattern](https://github.com/tobi/llm-wiki).

This is a research reference, NOT medical advice (see Epistemics below).

## Purpose & domain scope

This wiki is a persistent, compounding, source-grounded knowledge base on the fundamental medical and physiological causes of the disease this project covers, and its potential treatments. The LLM writes and maintains all pages; the human curates sources, directs analysis, and asks questions. Knowledge is compiled once and kept current, not re-derived every session. It is a research reference, not medical advice.

In scope: pathophysiological mechanisms + evidence; biomarkers/diagnostics/phenotypes/case-definitions; treatments/interventions (pharma/device/behavioral/rehab) incl. trial status; epidemiology/risk/prevention; relevant animal models, immunology, translational science; genetic factors and variants. Out of scope: acute clinical management unrelated to long-term risk; individualized diagnosis/dosing/treatment advice; political/culture-war framing. This schema is disease-agnostic — nothing below is specific to any one condition. Applying it to a different disease project means pointing ingestion and the ontology lookup script at that disease's literature; nothing else changes.

## Source of Truth — three layers

**raw sources/** (immutable — ingested, never edited after ingest):
- `publications_gsd.json` — a single corpus file containing every ingested paper's metadata and abstract (title, authors, DOI, PubMed ID, journal, abstract text). One record per paper inside one file, not one file per paper.
- Full papers, when available, are one PDF per paper. Storage location is not yet decided (a shared cloud folder is one option) — see Full-text store below for the pointer fields that will record wherever they end up.
- Immutable source-of-truth layer either way: nothing in `raw sources/` (or wherever full papers end up) is edited after ingestion.

**The wiki** (LLM-owned — create, update, cross-reference, maintain):
- All `.md` pages in this directory, interlinked with `[[wikilinks]]`.
- Schema layer — this `SCHEMA_GSD-III.md` (authoritative conventions), `index_GSD-III.md` (catalog), `log_GSD-III.md` (changelog).

## Page Format

Every content page should include:

1. **Title** — `# Page Name` as H1
2. **Opening line** — One sentence summarizing what this page is about
3. **Body** — Tables, prose, code blocks as appropriate. Concise reference style.
4. **Cross-references** — `See also:` line at the bottom with `[Display Name](Page-Name)` links

## Frontmatter

Every page carries one YAML frontmatter block. It serves both the domain conventions (evidence, lifecycle, tags, ontology) and the knowledge-graph pipeline (`up:` and typed edges).

```markdown
---
type:        # source-summary | concept | entity | treatment | synthesis  (+ index | reference for nav/schema pages)
title:       # human-readable page title
description: # one line
up: "[[Parent-Page]]"          # KG parent edge (required; usually a category/concept/index)
tags:        # from the tag taxonomy below (mechanism/ system/ evidence/ intervention/ population/ status/)
evidence:    # A | B | C | D | R  — required on claim-bearing pages; OMIT on pure entity pages
lifecycle:   # seed | active | stable | contested | superseded | candidate
sources:     # list of raw/ ids or DOIs/URLs backing every claim on the page
updated:     # ISO date
ingestion_depth: # abstract | full-text — required on source-summary pages, see Ingestion Depth below
# --- optional KG typed edges (add when the relationship is real) ---
source:      # SINGULAR — the primary external source this page summarizes (DOI/URL/raw id); source-summary pages
supports:    # "[[Page]]" — evidence FOR a claim/mechanism/treatment
criticizes:  # "[[Page]]" — evidence AGAINST / a critique of the target
extends:     # "[[Page]]" — builds upon the target concept
related:     # "[[Page]]" — lateral link (fallback; prefer a specific edge)
# --- ontology binding (see Ontology Binding below) ---
ontology_id: ontology_label: ontology_xrefs:
# --- optional full-text pointers (see Full-text store section) ---
fulltext / fulltext_url / fulltext_sha256 / fulltext_fetched / fulltext_access / fulltext_by
---
```

Required on every page:
- `type:` — one of the domain page types (below). Use `untyped` only if genuinely unclassifiable.
- `up:` — parent page in the hierarchy (KG breadcrumb edge).
- `title:`, `description:`, `tags:`, `lifecycle:`, `sources:`, `updated:`.

Required on claim-bearing pages (`concept`, `treatment`, `synthesis`, `source-summary`):
- `evidence:` — the A/B/C/D/R grade (see Evidence grading below). Omit for pure entity pages (trials, labs, researchers, genes), which carry no standalone evidence claim — trial status lives in the body.

Required on `source-summary` pages:
- `ingestion_depth:` — `abstract` or `full-text` (see Ingestion Depth below).

`type:` maps to the five domain types:

| type: | Use for | Claim-bearing? |
|---|---|---|
| `concept` | mechanisms, biomarkers, phenotypes, case definitions | yes — `evidence:` required |
| `treatment` | interventions (pharma / device / behavioral / rehab), tagged by mechanism + trial status | yes — `evidence:` required |
| `entity` | trials, cohorts, labs/consortia, researchers, drugs, genes, institutions, datasets | no — omit `evidence:` |
| `source-summary` | one per ingested paper/preprint/trial-record/guideline | yes — `evidence:` = grade of that study |
| `synthesis` | cross-source answers to central research questions ("evolving thesis") | yes — `evidence:` required |
| `index` / `reference` | namespaced nav files, this SCHEMA, Edge-Types | n/a |

## Lifecycle & candidate stubs

`lifecycle:` is one of `seed | active | stable | contested | superseded | candidate`. `candidate` marks an unverified stub — an intervention, mechanism, or subtype that has been named (by a claim or by the literature) but not yet worked up. Stubs are graded D, carry NOT-MEDICAL-ADVICE (treatments), and cite what named them. `sources:`/`source:` hold the citable record (DOI/URL) or, for a stub that has none yet, the page that named it. A stub graduates to `active`/`stable`/`contested` once a real source page and evidence grade are attached.

**Stub invariant.** Every intervention or mechanism named on any page as the subject of a claim has at least a stub. For an intervention: a `treatment` (or trial `entity`) stub. For a mechanism: at minimum a `candidate` mechanism entry. When in doubt, stub it — a thin KG node is cheap.

## Ingestion Depth

Source material arrives in two possible depths, and both are first-class — neither is a placeholder for the other.

- **`abstract`** — the page is built from title/authors/abstract/metadata only (e.g. from a `raw sources/*.json` corpus). Claims are limited to what the abstract states; do not infer methodology or results detail the abstract doesn't contain.
- **`full-text`** — the page is built from (or has been enriched with) the complete paper. Claims can draw on methods, results tables, and discussion sections not visible in the abstract alone.

**Upgrade path.** An `abstract`-depth page is not wrong or temporary — it can stand indefinitely as a valid, if less detailed, source-summary. When the full text later becomes available for the same paper:
1. Re-read the page's existing claims against the full text; correct any that the abstract implied but the full text contradicts or narrows.
2. Add whatever additional claims the full text supports (with the same `evidence:` rigor).
3. Flip `ingestion_depth: abstract` → `ingestion_depth: full-text`.
4. Add the `fulltext_*` pointer fields (see Full-text store below).
5. Bump `updated:` and log the upgrade.

**Never claim `full-text` depth without having actually read the full paper.** If only the abstract was used, `ingestion_depth: abstract` is the correct and complete value.

## Ontology Binding

Disease and phenotype references are grounded in authoritative ontologies rather than free text — see [Ontology Binding Skill](../../.claude/skills/ontology-binding/SKILL.md) for the operational rule; this section defines the frontmatter contract.

**Required on the top-level disease entity page** — the page most other pages `up:`-reference (the page for the disease this wiki is about).

**Optional but encouraged** on any other `entity`/`concept` page describing a specific phenotype, gene, or other ontology-indexed concept.

- `ontology_id:` — term ID from an authoritative ontology (e.g. `MONDO:0009291` for disease, `HP:0002240` for a phenotype, `GO:0005977` for a biological process, `NCIT:...` for a treatment, `UBERON:...` for anatomy). Must be looked up via `scripts/kg/lookup-ontology-term.py`, never typed from memory.
- `ontology_label:` — exact label string returned by the same lookup, must match `ontology_id` verbatim.
- `ontology_xrefs:` — optional list of cross-references to other vocabularies for the same entity (e.g. `[OMIM:232400, MESH:D006010, Orphanet:366]`), if the lookup tool returns them.

**Rule**: never hand-type an `ontology_id`. Run the lookup script, and paste its output verbatim. This keeps every ID traceable to a reproducible command instead of to someone's memory of an ontology browser page.

**Subtype caution**: a clinical subtype does not necessarily have its own ontology term. Check with the lookup script before assuming one exists — if it returns nothing, bind only the parent disease/concept and note the subtype distinction in the page body instead.

## Evidence grading (required on claim-bearing pages)

- **A** — High: multiple RCTs / strong meta-analyses agree, or robust replicated mechanistic + clinical data.
- **B** — Moderate: one good RCT, or consistent large observational + mechanistic support.
- **C** — Low: small / observational / uncontrolled, single lab, or mixed results.
- **D** — Preliminary/contested: preprint-only, unreplicated, or actively disputed. Preprints are always tagged `evidence/preprint` and graded D until peer-reviewed.
- **R** — Refuted/negative: well-powered evidence against. Keep the page; mark `lifecycle: superseded` (or a `status/refuted` tag); never delete.

Always distinguish association vs. causation and prevention vs. treatment. A failed treatment targeting a mechanism does not by itself refute the mechanism.

**Tag taxonomy** (compose freely, prefix by facet): `mechanism/…`, `system/…`, `evidence/…` (rct, observational, mechanistic, review, meta-analysis, preprint, case-series, guideline), `intervention/…` (pharma, device, behavioral, rehab, prevention), `population/…`, `status/…` (emerging, replicated, contested, refuted).

`sources:` vs `source:` — both exist by design. `sources:` (plural) is the list of DOIs/URLs backing every claim on the page; it appears on `concept`/`treatment`/`synthesis` pages. `source:` (singular) is the KG edge naming the one external artifact a `source-summary` page summarizes; it appears on source-summary pages and is what the KG grounding-check traverses. A source-summary page typically carries both.

**Provenance vs. bookkeeping.** `source:`/`sources:` hold only citable external records (a DOI, a URL, a raw-source id) — never an internal bookkeeping token (an ingest-batch label, an audit-pass marker, a processing-run identifier). If such tokens are ever needed, they belong in `tags:`, prefixed distinctly (e.g. `batch/2026-09-08`), so they're filterable without being mistaken for evidence.

**Rules**:
- Every page gets frontmatter — no exceptions. Use `type: untyped` rather than skipping it.
- Cross-references in frontmatter edge fields use `[[Page-Name]]` wikilink format (Obsidian graph).
- Cross-references in body text use `[Display](Page-Name)` format (GitHub wiki compatibility).
- The frontmatter feeds the knowledge graph pipeline for SPARQL queries. Non-edge fields (`title`, `description`, `tags`, `evidence`, `lifecycle`, `sources`, `updated`, `ingestion_depth`, `ontology_id`, `ontology_label`) are emitted as node properties; edge fields (`up`, `source`, `supports`, `criticizes`, `extends`, `related`) emit graph edges.

## Page types

The five domain page types are defined in the Frontmatter section above (`concept`, `treatment`, `entity`, `source-summary`, `synthesis`). Most have no required structure beyond the page format, but follow these domain conventions:

- **`source-summary`** — one per ingested item. Include a Bibliographic block (authors, venue, date, identifier/DOI), study type, N, population, key findings, limitations, quality tier (see Source quality tiers below), and the `evidence:` grade. Wire every claim it supports to the concept/treatment page it lands on. Carries `ingestion_depth:` (see above).
- **`concept`** — a mechanism, biomarker, phenotype, or definition. State the core claim plainly, the current `evidence:` grade, the strongest supporting AND strongest refuting sources, and links to the treatments that target it. For contested mechanisms, present both the strongest case and the strongest critique (see Epistemics below).
- **`treatment`** — an intervention. Tag the mechanism(s) it targets and its trial status. Separate prevention from treatment-of-established-disease (see Epistemics below). Include a NOT MEDICAL ADVICE note (off-label/investigational therapies require a qualified clinician, ideally a trial setting).
- **`entity`** — a trial, cohort, lab/consortium, researcher, drug, gene, or institution. Link to the mechanism/treatment it tests or studies. Trial entities track status and results in the body.
- **`synthesis`** — a cross-source answer to one of the project's central research questions. Make the current best-supported position explicit, with dissent noted.

Two additional query-driven types (`analysis`, `decision`) carry required structure, because they exist to capture content that would otherwise be dropped on the floor mid-session.

### `analysis`

A query-driven assessment or evaluation. Use when the user asks a synthesis question (`why X`, `compare A and B`, `should we ...`) and the answer is fileable.

**Required sections**: Question, Context, Analysis, Conclusion, Open follow-ups.

**Required frontmatter**: `derived_from:` listing the source pages synthesised (one or more wikilinks).

### `decision`

A design choice with rationale. Use when the project picks one option over alternatives and the reasoning should outlast the decision.

**Required sections**: Question, Options considered, Decision, Rejected alternatives, Revisit triggers.

**Required frontmatter**: `decided_at: YYYY-MM-DD`. **Optional**: `superseded_by: [[Page]]`.

## Naming Convention

- Use `Title-Case-Hyphenated.md` for page files (e.g., `Hepatic-Adenoma-And-HCC-Risk.md`)
- Navigation files are namespaced: `index_GSD-III.md`, `log_GSD-III.md`, etc.

## Special Files

### index_GSD-III.md
- Catalog of every page with one-line descriptions
- Organized by category
- **Update on every ingest**

### log_GSD-III.md
- Append-only chronological record
- Format: `## [YYYY-MM-DD] verb | Subject` (verbs: ingest, query, lint, update, create)
- The first bullet of every entry is the `- by:` attribution line (see Log Entry Attribution)
- Then 2-5 bullet points describing the operation
- **Append on every operation**, and commit each entry on its own (see Log Entry Attribution)

### Home_GSD-III.md
- Human-facing entry point. Project description + a `## Categories` section mirroring the top-level categories in `index_GSD-III.md`, with 1-3 representative links per category. **Not** a comprehensive catalog; that is the Index's job.
- **Update when a new top-level category emerges in the Index, or when a page lands that is significant enough to be one of its category's representative links.** Routine page additions inside an existing category: Index-only, no Home update needed.
- Distinct from `Home.md` (the GitHub-wiki redirect below), which is never edited.

### Home.md
- GitHub wiki redirect only — do not edit
- Real home page is [Home_GSD-III](Home_GSD-III)

## Cross-Referencing

- Use `[Display Text](Page-Name)` format in body text (GitHub wiki style)
- Use `[[Page-Name]]` wikilinks in frontmatter edge fields (Obsidian graph)
- Every page should have at least 2 inbound and 2 outbound links
- Link concepts on first mention within a page
- Bidirectional: if A links to B, B should link back to A
- **Any-means reciprocity.** A treatment page that names a target mechanism by any means — a `mechanism/x` tag, a body link, OR a typed edge — must have a reciprocal listing in that mechanism page's `## Related` section. Reciprocity is not satisfied by typed edges alone: a stub whose only mechanism link is a tag or body link still owes the back-reference. Where the relationship is a real page-level edge, also add a `related:` (or `supports:`) typed edge so the KG makes it explicit.
- Cross-linking rules: every claim links to its source; every mechanism links to the treatments that target it and vice-versa; every trial links to the mechanism/treatment it tests. Flag orphans and contradictions during audits.

## Edges as Interface Operations

A typed edge is not a label that says "these two things are related." It is an **interface contract** that defines an *operation* the agent should perform when it traverses the edge.

| Edge | Inverse | What it licenses the agent to do |
|---|---|---|
| `extends:` | `extendedBy` | Inherit semantic context from the parent. Treat the parent's claims as background assumptions for the current page. |
| `supports:` | `supportedBy` | Evidence aggregation. When traversing this edge, expect to combine claims; consistency across supporting pages is desirable. |
| `criticizes:` | `criticizedBy` | Contradiction detection. Expect an unresolved tension that should trigger conflict-resolution logic before combining evidence. |
| `source:` | (none — external) | Grounding check. The target is an external source; verify that any cited claim traces back to the source. |
| `up:` | (none — implicit) | Parent / breadcrumb. Navigate upward in the hierarchy for category context. |
| `related:` | (none — symmetric) | Fallback — no specific operation contract. Prefer a more specific edge type where one applies. |

**Inverses are materialised by the KG, not authored.** The KG build pipeline (`scripts/kg/`) emits the inverse triple automatically from each forward assertion. **Agents do not write `extendedBy:`, `supportedBy:`, etc. in source documents.** When a back-reference would help a reader navigate, add it at the body level (typically in the target page's See also section). See [Edge-Types](Edge-Types) for the full 16-predicate vocabulary.

Practical implications:
- Different edge types license different retrievals. The KG pipeline (`scripts/kg/`) consumes these typed edges to build a SPARQL-queryable graph.
- Edge types have domain and range. `extends:` points at a concept or theory; `source:` points at an external resource.
- Populate edge fields with the most specific type you can justify. Treat `related:` as a fallback.

## Inline body annotations (Variant 1)

The same predicates from `extends:` / `supports:` / `criticizes:` etc. in frontmatter can be applied inline to body links:

```markdown
This claim extends the framing in [Theory X](Theory-X) ([*extends*](Edge-Types#extends)).
```

**Frontmatter versus inline.** Frontmatter asserts a page-level relationship: the entire page `extends:` X. Inline asserts a per-mention relationship: this specific paragraph's reference to X carries the typed edge. Use frontmatter when the whole page relates to the target that way; use inline when only one particular reference carries the relationship.

**Agent judgment, not heuristic.** Apply the most specific predicate that fits. Default to no annotation when uncertain — sparse-accurate beats dense-speculative.

**When to annotate**: the predicate is clearly the most-specific fit, the relationship is a per-mention claim, the target is a real wiki page.

**When not to annotate**: multiple predicates plausibly fit and none clearly wins; the relationship is too vague to commit to; the link target is a fragment (`Page-Name#section`).

## Topology vs Content (when to use the KG)

- **Topology questions** — *what connects to what*. Multi-hop relationships, concept chains, parent/child rollups, hub detection. Use the KG via SPARQL queries against `scripts/kg/build/graph-full.ttl`.
- **Content questions** — *what does this page actually say*. Definitions, prose claims, specific numbers, source quotations. Use a direct file read or grep.

The right pattern: use the KG to discover *where* to look, then file tools to read *what* the chosen pages say.

## Log Entry Attribution

**The `by:` field.** The first bullet of every `log_GSD-III.md` entry is an attribution line:

```
- by: <human> via <agent>
```

- `<human>` is the value of `git config user.name` in the wiki repo at the time of the operation. Read it; do not invent it.
- `<agent>` is the coding assistant the operation ran under, e.g. `claude-code` or `cursor`.

**One commit per log entry.** Never bundle multiple log operations into a single commit.

**Two records, one source of truth.** The `by:` field is the human-readable copy; git history is the verifiable record. If they disagree, trust git and correct the field.

## Epistemics — hard rules

These are hard rules, not stylistic preferences.

- **Not medical advice.** The wiki summarizes research; it must never give individualized diagnosis, dosing, or treatment recommendations. Treatment pages carry an explicit NOT-MEDICAL-ADVICE note.
- **Evidence grade required.** Every claim-bearing page carries an `evidence: A–R` grade, and states the study design and whether causation (not just association) is established.
- **Association ≠ causation; prevention ≠ treatment.** State study design; tag and separate prevention signals from treatment-of-established-disease signals.
- **Preprints are provisional.** Tag `evidence/preprint`, grade D, re-grade on peer review.
- **Represent contested science fairly.** For genuinely disputed mechanisms, present the strongest case and the strongest critique; record the debate rather than resolving it prematurely.
- **Never delete superseded content.** Mark it `lifecycle: superseded` (or a `status/refuted` tag) and keep the trail. Propagate retractions and failed replications to every dependent page.
- **A failed treatment does not by itself refute the mechanism it targeted.** Record the failed trial as an open tension on the mechanism page, not as a settled refutation.
- **No hype.** "Breakthrough," "cure," and single-patient anecdotes get flagged, not amplified. Down-tier content farms and protocol-marketing domains even when they surface in search.
- **Abstract-only claims stay abstract-only.** Do not infer methodology, sample size detail, or results nuance beyond what the abstract states on an `ingestion_depth: abstract` page — that's what the full-text upgrade path is for.

## Full-text store (pointer fields)

Referenced papers are often large and copyrighted, so their full content is not committed to git. A `source-summary` page with `ingestion_depth: full-text` may carry optional pointer fields in frontmatter:

```
fulltext:        # e.g. "gdrive:<project-name>/<page-slug>.pdf", or a local gitignored path
fulltext_url:     # a shareable link to the stored file, if applicable
fulltext_sha256:  # hash of the stored file, so re-fetching can verify integrity
fulltext_fetched: # YYYY-MM-DD
fulltext_access:  # open-access | institutional | publisher — provenance / licensing
fulltext_by:      # who fetched it
```

The portable re-acquisition key for anyone without file access is `source:` (DOI/URL); the `fulltext_*` pointers are a local convenience, not a substitute for it. `sources:`/`source:` never hold a raw-text blob or file path directly; only the `fulltext_*` fields do. Storage location (a shared cloud folder, a gitignored local directory, etc.) is a project decision — pick whichever fits and note the choice once in `Home_GSD-III.md` or a `decision` page.

## Source quality tiers

Record each source's tier on its page; prefer primary literature over secondary reporting.

- **Tier 1 (authoritative)**: peer-reviewed journals; registered trial records & posted results; systematic reviews/meta-analyses; official bodies (relevant national/international health agencies, disease registries, professional society guidelines).
- **Tier 2 (primary but unvetted)**: preprints (medRxiv, bioRxiv, Research Square) — ingest but tag `evidence/preprint` + grade D until peer-reviewed.
- **Tier 3 (context only)**: reputable science journalism, university press releases, patient-org research summaries — use for leads/context, never as sole support.
- **Caution / exclude as evidence**: protocol-selling or ideologically-driven sites, supplement marketers, content-farm reprints, single-anecdote "cure" claims.

## Domain operations

The domain workflows live in the Claude Code commands (the authoritative operational procedures); this is the pointer. Currently installed: `/wiki-source` (single-source ingest), `/wiki-experiment` (file experiment results), `/wiki-lint` (health check).

As the corpus grows, a coverage-cadence system may become worth building — a frequent discovery sweep, a lighter periodic reconciliation, and a deeper periodic audit against review-article taxonomies. None of that tooling exists in this project yet; when it's built, document it here with the actual command/script names, not before.

## Operations

### Ingest (new work completed)

1. Read the source material
2. Discuss key takeaways with the user
3. Create new pages or update existing ones (with frontmatter, including `ingestion_depth:` on any `source-summary` page)
4. Update cross-references on all affected pages
5. Update `index_GSD-III.md`
6. Append to `log_GSD-III.md`

A single ingest typically touches 5-15 pages. Ingest works the same whether the source material is abstract-only or full-text — only `ingestion_depth:` and the level of claim detail differ.

### Query (answering questions)

1. Read `index_GSD-III.md` to find relevant pages
2. Read those pages and synthesize an answer
3. If the answer is valuable and reusable, offer to file it as a new page

### Lint (health check)

Periodically check for:
- Orphan pages (no inbound links)
- Dead links (links to non-existent pages)
- Stale claims (superseded by newer work)
- Missing pages (concepts mentioned but lacking their own page)
- Missing cross-references
- **Pages missing frontmatter** — add it based on page content (infer type, parent, tags)
- **Pages with `type: untyped`** — review and assign a proper type if now obvious
- **Pages missing `evidence`, `lifecycle`, `sources`, or `updated`**
- **`source-summary` pages missing `ingestion_depth`** — add based on whether the page was built from an abstract or the full paper
- **The top-level disease entity page missing `ontology_id`/`ontology_label`** — flag as a priority fix; every other ontology binding is optional but this one is required
- **Bookkeeping tokens found in `source:`/`sources:`** — move to `tags:` instead (see Provenance vs. bookkeeping above)

## When to Update

- **Always**: After completing significant work (experiments, milestones, key findings)
- **Always**: When findings contradict or supersede previous ones
- **Often**: When analytical questions produce reusable answers
- **Periodically**: Lint pass every few sessions

## When NOT to Update

- Routine debugging or code fixes (git history is enough)
- Temporary analysis that won't be referenced again
- Speculative plans that haven't been executed

## Git Workflow

After wiki updates:
1. Stage changed files by name
2. Commit with descriptive message
3. Do NOT push unless the user requests it

## Evolution

Update this schema as the project's needs change. It's a living document.
