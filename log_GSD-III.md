---
type: index
up: "[[Home_GSD-III]]"
---

# Log — GSD-III

Chronological record of wiki activity.

## [2026-09-08] create | Wiki initialized
- by: MahajabinMostafa11 via claude-code
- Created wiki structure with namespaced navigation files
- Ready for first ingest

## [2026-09-09] ingest | raw sources/publications_gsd.json (Publications GSD Corpus)
- by: MahajabinMostafa11 via claude-code
- Created [GSD-III](GSD-III) as the wiki's first entity page, bound to MONDO:0009291 via `scripts/kg/lookup-ontology-term.py` (exact lookup); confirmed IIIa/IIIb/IIIc/IIId and the Cori/Forbes synonyms have no distinct MONDO term, so only the parent term is bound
- Created [Publications GSD Corpus](Publications-GSD-Corpus) (source-summary) documenting the 811-record bibliographic corpus: source triangulation counts, journal distribution, 1959–2026 year range, and the currently-unexercised `needs_review`/`corpus_excluded`/`claude_enrichment` fields, all from a direct script pass over the raw JSON
- Created [Corpus Curation Pipeline](Corpus-Curation-Pipeline) (concept) documenting the triangulation and quality-flag methodology those fields implement
- Updated `index_GSD-III.md` (Entities / Source summaries / Concepts categories) and `Home_GSD-III.md` (Entities / Literature categories, first non-empty Categories section)
- Flagged as a data-quality note (not asserted as fact): 2 of 811 records carry an additional `NKH` disease code alongside `GSD`, recorded on the corpus page rather than silently treated as a real GSD/NKH link

## [2026-09-09] lint | Full wiki health check
- by: MahajabinMostafa11 via claude-code
- Ran all 10 lint checks over all 9 pages: no orphans, no dead links, no stale claims, no missing/untyped frontmatter, `scripts/wiki-reciprocity.py` reports 0 reciprocity violations across the 3 content pages, naming conventions and special-file integrity all clean
- One gap found and fixed: `SCHEMA_GSD-III.md` and `Edge-Types.md` existed with valid frontmatter and inbound links but were missing from `index_GSD-III.md`'s catalog
- Added a Reference category to `index_GSD-III.md` listing both pages

## [2026-09-09] ingest | Pilot batch: 13 GSD-III papers + 4 synthesis pages
- by: MahajabinMostafa11 via claude-code
- Per user request, moved from one corpus-level page to individual paper pages: created 13 `type: source-summary` pages for corpus records chosen by citation count and topical diversity (704/811 records have a usable abstract; this pilot covers 13 of those), each with real DOI/PMID, quoted abstract findings, and a `concept` edge to [GSD-III](GSD-III)
- Created 4 `type: synthesis` pages consolidating findings that recur across multiple papers rather than repeating them per-page: [AGL Gene And Protein Structure](AGL-Gene-And-Protein-Structure) (3 papers), [AGL Mutation Spectrum And Genotype Phenotype Correlation](AGL-Mutation-Spectrum-And-Genotype-Phenotype-Correlation) (4 papers, including a genuine divergence between subtype-level and mutation-type-level predictive power), [Cardiac And Muscle Involvement In GSD-III](Cardiac-And-Muscle-Involvement-In-GSDIII) (5 papers), [Hepatic Adenoma And HCC Risk In GSD-III](Hepatic-Adenoma-And-HCC-Risk-In-GSDIII) (4 papers, presenting a real tension between two framings rather than flattening it)
- [Fahiminiya 2014](Fahiminiya-2014-WES-Qatar-GSD9C-Misdiagnosis) documents a real GSD3-to-GSD9C misdiagnosis reclassification; cited on [Corpus Curation Pipeline](Corpus-Curation-Pipeline) as concrete precedent for the `needs_review` flag rather than a hypothetical concern
- Fixed a pre-existing directional error on [GSD-III](GSD-III): a `concept` edge annotation had been placed on the entity page pointing at the corpus page, backwards from the domain/range convention (literature page → concept, not the reverse) — corrected to a plain mention, the correctly-directed annotation already existed on [Publications GSD Corpus](Publications-GSD-Corpus)
- Updated `Publications-GSD-Corpus.md` (pilot-batch section grouped by synthesis theme), `GSD-III.md` (Findings from the literature section), `index_GSD-III.md` (Source summaries + new Syntheses category), and `Home_GSD-III.md` (Literature category gained a representative paper link; new Syntheses category added)
