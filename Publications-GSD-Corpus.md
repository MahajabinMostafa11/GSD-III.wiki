---
type: source-summary
up: "[[GSD-III]]"
source: "raw sources/publications_gsd.json"
concept: "[[GSD-III]]"
dependsOn: "[[Corpus-Curation-Pipeline]]"
tags: [corpus, bibliography, literature-review]
---

# Publications GSD Corpus

`raw sources/publications_gsd.json` is a bibliographic corpus of 811 publications on [GSD-III](GSD-III) ([*concept*](Edge-Types#concept)), assembled by triangulating Google Scholar, PubMed, and Web of Science and passing a subset through an LLM-based enrichment pass. All statistics below are from a direct script pass over the file on 2026-09-09 (811 records total).

## Contribution

The corpus is the project's evidence base: every downstream synthesis, ontology binding, or claim about "what the GSD-III literature says" should ultimately trace back to a record in this file. It is a dataset, not a single paper — this page documents the corpus as a whole rather than any one publication in it.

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

This corpus is the raw material for the `scripts/kg/lookup-ontology-term.py` ontology-binding workflow (project repo's `ontology-binding` skill) and for any future per-record or per-theme wiki pages (e.g. subtype-specific literature synthesis, if the `keywords` field is later mined).

## Individual paper pages (pilot batch)

704 of the 811 records have a usable abstract (>20 characters); 107 are title/author-only stubs. As a pilot, 13 of those 704 — chosen for citation count and topical diversity — have been given their own `type: source-summary` page, and 4 recurring findings across them have been consolidated into `type: synthesis` pages rather than repeated on each paper's page. The remaining ~691 abstracted records do not yet have dedicated pages; scaling the pilot to more of the corpus is future work, not implied by anything on this page.

Paper pages (grouped by which synthesis page they feed, where applicable):

- **AGL gene/protein structure**: [Enghild 1992](Enghild-1992-AGL-cDNA-Cloning), [Dawson 1996](Dawson-1996-AGL-Gene-Structure), [Bao 1996](Bao-1996-AGL-Exon3-Mutations-GSDIIIb), [Cheng 2007](Cheng-2007-AGL-Ubiquitination-Cori-Lafora) (related, not folded in) → [AGL Gene And Protein Structure](AGL-Gene-And-Protein-Structure)
- **Genotype-phenotype correlation**: [Wolf 1992](Wolf-1992-GSDIII-Biochemical-Myopathy-Cardiomyopathy), [Bao 1996](Bao-1996-AGL-Exon3-Mutations-GSDIIIb), [Lerner 1997](Lerner-1997-AGL-4455delT-North-African-Jewish), [Hubert 2016](Hubert-2016-GSDIII-Natural-History) → [AGL Mutation Spectrum And Genotype Phenotype Correlation](AGL-Mutation-Spectrum-And-Genotype-Phenotype-Correlation)
- **Cardiac/muscle involvement**: [Wolf 1992](Wolf-1992-GSDIII-Biochemical-Myopathy-Cardiomyopathy), [Bao 1996](Bao-1996-AGL-Exon3-Mutations-GSDIIIb), [Mogahed](Mogahed-Low-BMD-GSDIII), [Sannier 2011](Sannier-2011-Ketogenic-Diet-GSDIII-Cardiomyopathy), [Hubert 2016](Hubert-2016-GSDIII-Natural-History) → [Cardiac And Muscle Involvement In GSD-III](Cardiac-And-Muscle-Involvement-In-GSDIII)
- **Hepatic adenoma/HCC risk**: [Trioche 1997](Trioche-1997-Hepatocellular-Adenomas-GSD-I-III), [Demo 2007](Demo-2007-GSDIII-Hepatocellular-Carcinoma), [Weinstein 2008](Weinstein-2008-Liver-Transplantation-GSD), [Hubert 2016](Hubert-2016-GSDIII-Natural-History) → [Hepatic Adenoma And HCC Risk In GSD-III](Hepatic-Adenoma-And-HCC-Risk-In-GSDIII)
- **Standalone (no consolidation yet)**: [Fahiminiya 2014](Fahiminiya-2014-WES-Qatar-GSD9C-Misdiagnosis) — a documented GSD3-to-GSD9C misdiagnosis reclassification, cited on [Corpus Curation Pipeline](Corpus-Curation-Pipeline) as a real-world precedent for the `needs_review` flag

## Quotes worth keeping

Representative `claude_enrichment.notes` value (record: mouse-model GSDIII study in BBA - Molecular Basis of Disease):

> "BBA-Molecular Basis of Disease ... is a well-established peer-reviewed journal published by Elsevier, and the abstract describes original experimental research on a mouse model of glycogen storage disease type III (GSDIII)."

## Link to the source

`raw sources/publications_gsd.json` (393,215 lines, committed 2026-09-09 in `26ee8fd`). Treated as immutable raw data per [SCHEMA_GSD-III](SCHEMA_GSD-III) — read but never edited by the wiki.

## See also

- [GSD-III](GSD-III) — the disease this corpus documents
- [Corpus Curation Pipeline](Corpus-Curation-Pipeline) — the triangulation and quality-flag methodology
