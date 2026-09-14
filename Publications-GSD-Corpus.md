---
type: source-summary
title: "Publications GSD Corpus"
description: "The 811-record bibliographic corpus of GSD-III literature this wiki is built from."
up: "[[GSD-III]]"
source: "raw sources/publications_gsd.json"
ingestion_depth: abstract
concept: "[[GSD-III]]"
dependsOn: "[[Corpus-Curation-Pipeline]]"
tags: [corpus, bibliography, literature-review]
hub: true
lifecycle: active
sources: ["raw sources/publications_gsd.json"]
updated: 2026-09-11
---

# Publications GSD Corpus

`raw sources/publications_gsd.json` is a bibliographic corpus of 811 publications on [GSD-III](GSD-III) ([*concept*](Edge-Types#concept)), assembled by triangulating Google Scholar, PubMed, and Web of Science and passing a subset through an LLM-based enrichment pass. All statistics below are from a direct script pass over the file on 2026-09-09 (811 records total).

**No `evidence:` grade on this page.** This page describes the bibliographic corpus itself, not a study or clinical claim — the A–R evidence scale grades the strength of a piece of evidence, which doesn't apply to a dataset of citations. Every individual paper cited from this corpus carries its own evidence grade on the `concept`/`entity`/`treatment` or `source-summary` page that cites it.

## Contribution

The corpus is the project's evidence base: every downstream `concept`/`entity`/`treatment` page, ontology binding, or claim about "what the GSD-III literature says" should ultimately trace back to a record in this file. It is a dataset, not a single paper — this page documents the corpus as a whole rather than any one publication in it.

## Composition

- **811 records**, `publication_year` populated for 807 of them, ranging **1959–2026**.
- **Disease tagging**: 809 records tagged `GSD` only; 2 records additionally carry an `NKH` (non-ketotic hyperglycinemia) disease code alongside `GSD`. This looks like corpus noise or a comorbidity mention rather than a GSD-III/NKH link — flagged here rather than silently treated as a real disease association; no NKH-specific claim is made anywhere else in this wiki.
- **Source triangulation** (`sources` field, by combination):

  | Combination | Records |
  |---|---|
  | Google Scholar only | 245 |
  | PubMed only | 194 |
  | PubMed + Web of Science | 146 |
  | All three (Google Scholar + PubMed + Web of Science) | 144 |
  | Google Scholar + PubMed | 60 |
  | Web of Science only | 16 |
  | Google Scholar + Web of Science | 6 |

  Per-source raw payload presence (`raw_data` keys): PubMed 544, Google Scholar 455, Web of Science 312.
- **Identifier coverage**: DOI present on 436 records, PubMed ID present on 544.
- **Keyword coverage**: 534 records carry a non-empty `keywords` list (unmined by this ingest — a candidate for a future thematic-clustering pass, not asserted here).
- **Top journals** by record count: Journal of Inherited Metabolic Disease (52), Journal of Pediatrics (17), Molecular Genetics and Metabolism (14), Muscle & Nerve (12), European Journal of Pediatrics (11), JIMD Reports (10), Journal of Medical Genetics (10), Orphanet Journal of Rare Diseases (9).
- **Corpus assembly window**: per-record `created_at` timestamps span 2026-04-16 to 2026-08-25, i.e. the corpus was built over roughly four months before being committed to the project repo.

## Quality-control fields (see also Corpus Curation Pipeline)

The schema carries `needs_review` / `needs_review_reasons` and `corpus_excluded` / `corpus_exclusion_reasons` flags, plus a `claude_enrichment` object. As of this ingest:

- `needs_review` is `False` and `corpus_excluded` is `False` on all 811 records — no record has been flagged yet. This does not mean every record is confirmed correct; it means the flagging step has not been exercised on this snapshot.
- `claude_enrichment` is non-empty on 220 records. Where present it always carries the same key set: `model`, `notes`, `raw_llm`, `paper_url`, `confidence`, `fetched_at`, `venue_type`, `publication_type`, `page_fetch_method`, `likely_peer_reviewed`. All 220 sampled records used `model: claude-sonnet-4-6`.

The mechanics of how the triangulation, overlap categorization, and enrichment are meant to work are documented separately in [Corpus Curation Pipeline](Corpus-Curation-Pipeline) ([*dependsOn*](Edge-Types#dependsOn)) — this page reports what the current data snapshot actually contains, that page documents the reusable methodology this page's quality-flag claims rely on.

## Where this intersects with the project

This corpus is the raw material for the `scripts/kg/lookup-ontology-term.py` ontology-binding workflow (project repo's `ontology-binding` skill) and for any future per-record or per-theme wiki pages (e.g. further subtype-specific `concept` pages, if the `keywords` field is later mined). It is also the source for [Research Groups And Cohorts](Research-Groups-And-Cohorts), which mines this corpus's affiliation/authorship fields to identify the recurring institutions and population cohorts behind the literature.

## Individual paper pages and topic-page coverage

704 of the 811 records have a usable abstract (>20 characters); 107 are title/author-only stubs. Every processed record ends up in one of three places: (a) cited as evidence inside a `type: concept`, `type: entity`, or `type: treatment` page alongside other papers making a related claim, (b) given its own `type: source-summary` page when its contribution doesn't fit any existing or new topic page, or (c) flagged as a corpus-quality case on [Corpus Curation Pipeline](Corpus-Curation-Pipeline) (recall imprecision, misdiagnosis, or abstract/title mismatch) when it isn't usable GSD-III evidence at all. **All 704 abstracted records have now been processed** this way (the original 13-paper pilot plus seventeen scaled batches, the last a 51-record final batch covering the oldest records in the corpus, 1960-1990) — see `log_GSD-III.md` for the full batch-by-batch history. The remaining 107 records are title/author-only stubs with no usable abstract; this wiki has not attempted to extract findings from them, since doing so would mean inventing content not actually present in the corpus. A stub record could in principle still be looked up by title/DOI outside this corpus if a specific one becomes relevant to a future question, but as a bulk category they are not synthesized here.

**Historical note**: the four page-lineage mappings below trace back to the original 2026-09-09 ingest, when this wiki organized citation-heavy content into 8 broad `type: synthesis` pages. That structure was retired on 2026-09-11 — see `log_GSD-III.md`'s "Full knowledge-graph rebuild: retire synthesis pages, ~82 focused entity/concept/treatment pages" entry — and its content was redistributed into 97 smaller, single-topic `concept`/`entity`/`treatment` pages (43 concept, 50 entity, 4 treatment, per a direct script count of frontmatter `type:` fields). The four target pages named below happen to have kept their original names through that restructure (now `type: concept`), so the lineage is still accurate; it is no longer representative of the wiki's overall page count or structure. See `index_GSD-III.md` for the current, complete catalog.

Dedicated paper pages (`type: source-summary`):

- **AGL gene/protein structure**: [Enghild 1992](Enghild-1992-AGL-cDNA-Cloning), [Dawson 1996](Dawson-1996-AGL-Gene-Structure), [Bao 1996](Bao-1996-AGL-Exon3-Mutations-GSDIIIb), [Cheng 2007](Cheng-2007-AGL-Ubiquitination-Cori-Lafora) (related, not folded in) → [AGL Gene Structure And Cloning](AGL-Gene-Structure-And-Cloning)
- **Genotype-phenotype correlation**: [Wolf 1992](Wolf-1992-GSDIII-Biochemical-Myopathy-Cardiomyopathy), [Bao 1996](Bao-1996-AGL-Exon3-Mutations-GSDIIIb), [Lerner 1997](Lerner-1997-AGL-4455delT-North-African-Jewish), [Hubert 2016](Hubert-2016-GSDIII-Natural-History) → [AGL Genotype-Phenotype Correlation](AGL-Genotype-Phenotype-Correlation)
- **Cardiac/muscle involvement**: [Wolf 1992](Wolf-1992-GSDIII-Biochemical-Myopathy-Cardiomyopathy), [Bao 1996](Bao-1996-AGL-Exon3-Mutations-GSDIIIb), [Mogahed](Mogahed-Low-BMD-GSDIII), [Sannier 2011](Sannier-2011-Ketogenic-Diet-GSDIII-Cardiomyopathy), [Hubert 2016](Hubert-2016-GSDIII-Natural-History) → [GSD-III Cardiomyopathy Prevalence And Progression](GSD-III-Cardiomyopathy-Prevalence-And-Progression)
- **Hepatic adenoma/HCC risk**: [Trioche 1997](Trioche-1997-Hepatocellular-Adenomas-GSD-I-III), [Demo 2007](Demo-2007-GSDIII-Hepatocellular-Carcinoma), [Weinstein 2008](Weinstein-2008-Liver-Transplantation-GSD), [Hubert 2016](Hubert-2016-GSDIII-Natural-History) → [GSD-III Hepatic Adenoma And HCC Risk](GSD-III-Hepatic-Adenoma-And-HCC-Risk)
- **Standalone/hybrid**: [Fahiminiya 2014](Fahiminiya-2014-WES-Qatar-GSD9C-Misdiagnosis) (misdiagnosis precedent for `needs_review`, standalone), [Hindmarsh 1995](Hindmarsh-1995-Polycystic-Ovaries-Hepatic-GSD) (reproductive/endocrine complications — now also supports a `concept` page, see below)

Today, citation-heavy pages populated overwhelmingly from author/year/DOI mentions rather than dedicated `source-summary` pages number in the dozens, not 8 — see `index_GSD-III.md` for the current, complete catalog and `Home_GSD-III.md`'s Categories section for a one-line description of each. The 17 scaled ingest rounds beyond the original pass added several hundred more citation-only papers across this wiki, spread across all of those pages, without creating any further dedicated `type: source-summary` pages; the "Dedicated paper pages" list above has been stable since that original 2026-09-09 pass.

## Quotes worth keeping

Representative `claude_enrichment.notes` value (record: mouse-model GSDIII study in BBA - Molecular Basis of Disease):

> "BBA-Molecular Basis of Disease ... is a well-established peer-reviewed journal published by Elsevier, and the abstract describes original experimental research on a mouse model of glycogen storage disease type III (GSDIII)."

## Link to the source

`raw sources/publications_gsd.json` (393,215 lines, committed 2026-09-09 in `26ee8fd`). Treated as immutable raw data per [SCHEMA_GSD-III](SCHEMA_GSD-III) — read but never edited by the wiki.

This page is marked `hub: true`: nearly every content page in the wiki carries `up:` pointing here (directly or via `GSD-III`), and this page is not expected to individually enumerate each one back — see [Index](index_GSD-III) for the full catalog.

## See also

- [GSD-III](GSD-III) — the disease this corpus documents
- [Corpus Curation Pipeline](Corpus-Curation-Pipeline) — the triangulation and quality-flag methodology
