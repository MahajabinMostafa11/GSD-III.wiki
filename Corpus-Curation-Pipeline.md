---
type: concept
title: "Corpus Curation Pipeline"
description: "The record schema and quality-control methodology used to triangulate this wiki's bibliographic corpus."
up: "[[Publications-GSD-Corpus]]"
feedsInto: "[[Publications-GSD-Corpus]]"
tags: [corpus, methodology, literature-review]
hub: true
lifecycle: active
sources: ["raw sources/publications_gsd.json"]
updated: 2026-09-15
---

# Corpus Curation Pipeline

This page documents the record schema and quality-control fields the [Publications GSD Corpus](Publications-GSD-Corpus) ([*feedsInto*](Edge-Types#feedsInto)) uses to triangulate multi-source bibliographic search results into one deduplicated, quality-flagged dataset.

**No `evidence:` grade on this page.** This page describes a curation methodology, not a clinical or mechanistic claim about GSD-III itself — the A–R evidence scale doesn't map onto a description of how records were deduplicated and quality-flagged.

## Three-source triangulation

Each record's `sources` field lists which of Google Scholar, PubMed, and Web of Science surfaced it. `overlap_category` is the human-readable label for that combination (`"Matched"` = all three, `"WoS + PubMed"`, `"Google Scholar Only"`, etc. — see [Publications GSD Corpus](Publications-GSD-Corpus) for the current record counts per combination). The per-source raw payload is preserved under `raw_data.{google_scholar,pubmed,web_of_science}` so the original metadata (e.g. a Google Scholar BibTeX blob) survives the merge.

## Quality-control fields

Two independent boolean+reason pairs exist for downstream curation, distinct in purpose:

- **`needs_review` / `needs_review_reasons`** — marks a record as ambiguous or requiring human judgment (e.g. uncertain disease match, duplicate suspected). Intended to be populated by a triage step that has not yet run on the current snapshot (all 811 records read `False` with empty reasons as of this ingest).
- **`corpus_excluded` / `corpus_exclusion_reasons`** — marks a record as determined *not* to belong in the corpus (wrong disease, retracted, not a primary source, etc.), distinct from merely needing review. Also unpopulated on the current snapshot.

The distinction matters for any future filtering: `needs_review == True` should route to a human/LLM triage step, while `corpus_excluded == True` should be a hard filter from downstream analysis. Neither has been exercised yet, so any wiki page or query treating the current corpus as "fully triaged" would be overstating what the data supports.

This is not a hypothetical concern: [Fahiminiya 2014](Fahiminiya-2014-WES-Qatar-GSD9C-Misdiagnosis) documents a real case where a patient with an initial clinical diagnosis of GSD-III was reclassified as GSD9C (a different enzyme deficiency, PHKG2 not AGL) once whole-exome sequencing was performed — that paper carries a `supports` edge to this page for exactly this reason. A corpus built from clinical-diagnosis-era literature can plausibly include records like this — cases whose original GSD-III label was later corrected in the literature or would be corrected today — which is exactly the failure mode the `needs_review` flag exists to catch once a triage pass runs.

## Corpus recall imprecision (a second, distinct quality concern)

`needs_review` above is about *misdiagnosis* — a record correctly about GSD-III whose underlying diagnosis later proved wrong. A related but distinct problem is *recall imprecision*: a keyword-driven literature search pulling in records that are not really about GSD-III at all — a different GSD subtype, an unrelated disease, or a bare keyword/acronym collision (e.g. "GSD" meaning grain-size distribution or gallstone disease, or a gene symbol shared with an unrelated species). 67 such records have surfaced across this wiki's ingestion passes so far. None of these are `needs_review` candidates in the misdiagnosis sense — they are not wrong about a GSD-III diagnosis, they are simply not substantively about GSD-III — and this wiki does not give them dedicated source-summary pages for that reason. The full per-paper list, with what each record actually is and why it was excluded, now lives on [Corpus Excluded Papers](Corpus-Excluded-Papers) rather than duplicated here.

## Corpus data-quality issue: abstract/title mismatch, and truncation (a third, distinct concern)

Distinct again from misdiagnosis and recall imprecision: some records' stored `abstract` field does not carry real, complete abstract content — scraping errors that captured the wrong text block, cross-record contamination (one record's abstract bleeding into another's), truncation mid-sentence before any usable finding, or the same underlying paper duplicated under a different author-name ordering. 44 such records have surfaced so far, including one striking cluster of 8 *Journal of Medical Genetics* letters that all carry the identical (and unrelated) stored abstract text from a batch-scraping error. In every case, this wiki cites only what a title reliably establishes and does not invent clinical detail from corrupted text. The full per-paper list is on [Corpus Excluded Papers](Corpus-Excluded-Papers).

## Papers read but too thin on GSD-III specifically to synthesize

A fourth, distinct category from misdiagnosis, recall imprecision, and abstract quality: some records are genuinely, correctly about GSD-III, but GSD-III is such a minor or incidental part of the paper (a single comparator patient among a series primarily about other conditions, a passing mention in a broad multi-subtype review, or an abstract truncated before any GSD-III-specific content) that no single-paper claim can honestly be extracted. 123 such records have surfaced so far. This differs from recall imprecision: these papers are correctly about glycogen storage disease, just not substantively about GSD-III specifically. The full per-paper list is on [Corpus Excluded Papers](Corpus-Excluded-Papers).

**Correction (2026-09-15)**: a batch of 10 records added to this category during the Group-B heuristic-exclusion re-review (see `log_GSD-III.md`) were found by individually reading each abstract/title, not by the loose text-matching heuristic that produced false positives elsewhere in this project — see that log entry for the full account of the bug this re-review corrects.

This page is marked `hub: true`: pages carrying a citation-scaling note link here, and this page is not expected to individually link back to each one — see the Index for the full page catalog.

## Citation scaling for a growing corpus

**Historical note (superseded 2026-09-11)**: this section originally described routing papers into one of 8 broad `type: synthesis` pages. That structure was retired — see `log_GSD-III.md`'s "Full knowledge-graph rebuild: retire synthesis pages, ~82 focused entity/concept/treatment pages" entry — and the underlying policy below now applies to `type: concept`/`type: entity`/`type: treatment` pages generally, of which there are now 97, not 8.

As the paper count ingested into this wiki grew past the original 13-paper starting set, not every paper gets its own `type: source-summary` page. A paper whose full contribution is captured as evidence for one (or more) `type: concept`, `type: entity`, or `type: treatment` page is cited there directly — author names, year, journal, DOI/PMID, and the specific fact it contributes — rather than given a separate page whose only content would duplicate what the topic page already says. A paper only gets its own page when its contribution does not fit any existing or new topic page at the time it is processed. [Hindmarsh 1995](Hindmarsh-1995-Polycystic-Ovaries-Hepatic-GSD) is the worked example of the full lifecycle: it was first ingested as a standalone page (no second paper yet on GSD-III reproductive/endocrine complications), then — once enough related papers surfaced later — was folded into the new [Reproductive Endocrinology In GSD-III](Reproductive-Endocrinology-In-GSD-III) `concept` page while keeping its own page too. A standalone page is provisional, not a permanent category. This keeps every ingested paper accounted for somewhere in the wiki without requiring hundreds of thin, duplicative pages.

## LLM enrichment (`claude_enrichment`)

A subset of records (220 of 811, per the current snapshot) carry a `claude_enrichment` object produced by feeding the record's metadata to an LLM (`model: claude-sonnet-4-6` in every populated record observed) to classify:

- `venue_type`, `publication_type` — structural classification of the publication venue
- `likely_peer_reviewed`, `peer_review_evidence`, `confidence` — a peer-review-status judgment with its evidence basis
- `paper_url`, `page_fetch_method`, `fetched_at` — provenance of any full-text lookup attempted
- `notes` — free-text rationale, duplicated under `raw_llm.notes`

This is judgment-call metadata, not ground truth — `likely_peer_reviewed` is an LLM inference from venue name and abstract framing, not a verified peer-review record lookup. Any downstream page citing peer-review status from this corpus should attribute it to this enrichment step and its stated `confidence`, not present it as independently verified.

## See also

- [Corpus Excluded Papers](Corpus-Excluded-Papers) — the full per-paper catalog (224 papers) behind the three exclusion categories above
- [Publications GSD Corpus](Publications-GSD-Corpus) — the dataset this pipeline produces, with current record counts
- [GSD-III](GSD-III) — the disease the corpus is about
- [Fahiminiya 2014](Fahiminiya-2014-WES-Qatar-GSD9C-Misdiagnosis) — the misdiagnosis-reclassification precedent behind the `needs_review` flag
