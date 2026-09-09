---
type: concept
up: "[[Publications-GSD-Corpus]]"
feedsInto: "[[Publications-GSD-Corpus]]"
tags: [corpus, methodology, literature-review]
---

# Corpus Curation Pipeline

This page documents the record schema and quality-control fields the [Publications GSD Corpus](Publications-GSD-Corpus) ([*feedsInto*](Edge-Types#feedsInto)) uses to triangulate multi-source bibliographic search results into one deduplicated, quality-flagged dataset.

## Three-source triangulation

Each record's `sources` field lists which of Google Scholar, PubMed, and Web of Science surfaced it. `overlap_category` is the human-readable label for that combination (`"Matched"` = all three, `"WoS + PubMed"`, `"Google Scholar Only"`, etc. — see [Publications GSD Corpus](Publications-GSD-Corpus) for the current record counts per combination). The per-source raw payload is preserved under `raw_data.{google_scholar,pubmed,web_of_science}` so the original metadata (e.g. a Google Scholar BibTeX blob) survives the merge.

## Quality-control fields

Two independent boolean+reason pairs exist for downstream curation, distinct in purpose:

- **`needs_review` / `needs_review_reasons`** — marks a record as ambiguous or requiring human judgment (e.g. uncertain disease match, duplicate suspected). Intended to be populated by a triage step that has not yet run on the current snapshot (all 811 records read `False` with empty reasons as of this ingest).
- **`corpus_excluded` / `corpus_exclusion_reasons`** — marks a record as determined *not* to belong in the corpus (wrong disease, retracted, not a primary source, etc.), distinct from merely needing review. Also unpopulated on the current snapshot.

The distinction matters for any future filtering: `needs_review == True` should route to a human/LLM triage step, while `corpus_excluded == True` should be a hard filter from downstream analysis. Neither has been exercised yet, so any wiki page or query treating the current corpus as "fully triaged" would be overstating what the data supports.

This is not a hypothetical concern: [Fahiminiya 2014](Fahiminiya-2014-WES-Qatar-GSD9C-Misdiagnosis) documents a real case where a patient with an initial clinical diagnosis of GSD-III was reclassified as GSD9C (a different enzyme deficiency, PHKG2 not AGL) once whole-exome sequencing was performed — that paper carries a `supports` edge to this page for exactly this reason. A corpus built from clinical-diagnosis-era literature can plausibly include records like this — cases whose original GSD-III label was later corrected in the literature or would be corrected today — which is exactly the failure mode the `needs_review` flag exists to catch once a triage pass runs.

## LLM enrichment (`claude_enrichment`)

A subset of records (220 of 811, per the current snapshot) carry a `claude_enrichment` object produced by feeding the record's metadata to an LLM (`model: claude-sonnet-4-6` in every populated record observed) to classify:

- `venue_type`, `publication_type` — structural classification of the publication venue
- `likely_peer_reviewed`, `peer_review_evidence`, `confidence` — a peer-review-status judgment with its evidence basis
- `paper_url`, `page_fetch_method`, `fetched_at` — provenance of any full-text lookup attempted
- `notes` — free-text rationale, duplicated under `raw_llm.notes`

This is judgment-call metadata, not ground truth — `likely_peer_reviewed` is an LLM inference from venue name and abstract framing, not a verified peer-review record lookup. Any downstream page citing peer-review status from this corpus should attribute it to this enrichment step and its stated `confidence`, not present it as independently verified.

## See also

- [Publications GSD Corpus](Publications-GSD-Corpus) — the dataset this pipeline produces, with current record counts
- [GSD-III](GSD-III) — the disease the corpus is about
- [Fahiminiya 2014](Fahiminiya-2014-WES-Qatar-GSD9C-Misdiagnosis) — the misdiagnosis-reclassification precedent behind the `needs_review` flag
