---
type: concept
up: "[[Publications-GSD-Corpus]]"
feedsInto: "[[Publications-GSD-Corpus]]"
tags: [corpus, methodology, literature-review]
hub: true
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

## Corpus recall imprecision (a second, distinct quality concern)

`needs_review` above is about *misdiagnosis* — a record correctly about GSD-III whose underlying diagnosis later proved wrong. A related but distinct problem is *recall imprecision*: a keyword-driven literature search pulling in records that are not really about GSD-III at all. Eight examples surfaced while processing this corpus: **Nelson 1984** (a maize/plant-biology paper about a homologous debranching-enzyme deficiency in corn, matched on "debranching enzyme deficiency" with no connection to the human disease), **Lange 1980** (a GSD type Ib mechanism paper that used a GSD-III patient's tissue only as one of three comparison specimens), **Cocjin 1994** (about GSD type IV, not III), **Terribile et al. 2013** (a soil-science paper about mountain-ecosystem geochemistry — "GSD" here means "grain-size distribution," an acronym collision with no relation whatsoever to glycogen storage disease), **Sasse, Dietl & Riede 1977** (a toxicology paper inducing reactive glycogen accumulation in *normal* mouse liver via fructose overload — matched on "glycogenosis" but about a diet-induced phenomenon in healthy animals, not the AGL-deficiency disease), **Miao et al. 2022** (a cucumber genome-wide association study whose stem-diameter gene loci are labeled "gSD1.1" etc. — another acronym collision, like Terribile 2013), and **Barah et al. 2022** (a gallbladder-cancer paper where "GSD" means "gallstone disease" — yet another acronym collision, unrelated to glycogen metabolism entirely). None of these are `needs_review` candidates in the misdiagnosis sense — they are not wrong about a GSD-III diagnosis, they are simply not substantively about GSD-III. This wiki does not give them dedicated GSD-III source-summary pages for that reason; they are noted here as a corpus-quality observation rather than silently treated as GSD-III evidence anywhere else in this wiki.

## Corpus data-quality issue: abstract/title mismatch, and truncation (a third, distinct concern)

Distinct again from misdiagnosis and recall imprecision: some records' stored `abstract` field does not carry real, complete abstract content. **Kuroda, Akazawa & Kojo 1997** ("Specific heart muscle disease associated with glycogen storage disease type III," *European Heart Journal*, PMID 9076400) has a title clearly about GSD-III cardiac disease, but its corpus `abstract` field contains what appears to be an unrelated reference list (LDL-apheresis citations) — almost certainly a scraping error that captured the wrong text block from the source. **Kurita, Yamada & Osawa 1995** and **Bhatti & Parry 2006** are a milder version of the same problem: their stored abstracts are database-summary sentences (the title restated, or a generic case-description blurb) rather than the paper's actual abstract text. **Finegold, Galambos & Karwowski 2011** ("Markedly elevated serum transaminases in glycogen storage disease type III," *Journal of Pediatric Gastroenterology and Nutrition*, PMID 21464753) is a fourth variant: its stored abstract is truncated mid-sentence ("...GSD III can be separated into 4 types depending on which tissues and enzyme functions"), so no actual finding from this paper is available to cite at all. Two more examples surfaced in later processing: **Huijmans, Van Diggelen & Huijmans 1998** ("Glycogen storage disease type III with diagnosis complicated by gluten-sensitive enteropathy," *Journal of Inherited Metabolic Disease*, PMID 9700608) has a stored abstract consisting of author-affiliation text (institution names and addresses), not findings. **Maggiore, Minen & Martelossi 2012** ("Delayed diagnosis of glycogen storage disease type III," *Journal of Pediatric Gastroenterology and Nutrition*, PMID 21691223) is the most severe case: its stored abstract is a garbled mix of unrelated content, including another wiki-cited paper's exact title (Zhi 2022's) and a paragraph about the Rat Genome Database — content that has nothing to do with this paper at all, almost certainly a database cross-contamination error during corpus assembly. In all six cases, this wiki cites only the title's topic where a title is informative, and does not invent further clinical detail, since doing so would mean attributing a claim to a paper based on text that is not actually that paper's complete, correct abstract.

## Papers read but too thin on GSD-III specifically to synthesize

A fourth, distinct category from misdiagnosis, recall imprecision, and abstract quality: some records are genuinely about glycogen storage disease research and correctly mention GSD-III, but GSD-III is such a minor, incidental part of the paper (one patient among a series primarily about other conditions) that this wiki does not attempt to extract a GSD-III-specific finding from them. Five examples: **Al-Bahlani et al. 2023** (domino liver transplantation for maple syrup urine disease, one of twelve domino recipients had GSD-III — cited briefly on [Hepatic Adenoma And HCC Risk In GSD-III](Hepatic-Adenoma-And-HCC-Risk-In-GSDIII) for that reason), **Doederlein Schwartz et al. 2022** (gut microbiome metabolites in GSD-Ia, with 1 of 24 patients having GSD-III, not otherwise mentioned in this wiki), **Boudjemline et al. 2008** (a short French-language editorial on the general need for pediatric-adult collaboration in managing hepatic GSDs, with no GSD-III-specific data), **Labrune et al. 2003** (hemostatic-protein hyperproteinemia in GSD-Ia, with 1 of 15 hepatic-adenoma patients having GSD-III, used only as part of a comparison group), and **Benke, Gold & Benke 1978** (uric acid metabolism in GSD-I therapy, where the single GSD-III patient served only as a control comparator, not a subject of the study's own findings). This differs from recall imprecision: these papers are correctly about glycogen storage disease, just not substantively about GSD-III.

This page is marked `hub: true`: every synthesis page's citation-scaling note links here, and this page is not expected to individually link back to each one — see the Index for the full list of synthesis pages that reference this policy.

## Citation scaling for large batches

As the paper count ingested into this wiki grows past the original 13-paper pilot, not every paper gets its own `type: source-summary` page. A paper whose full contribution is captured as evidence for one (or more) `type: synthesis` page is cited there directly — author names, year, journal, DOI/PMID, and the specific fact it contributes — rather than given a separate page whose only content would duplicate what the synthesis page already says. A paper only gets its own page when its contribution does not fit any existing or new synthesis theme at the time it is processed. [Hindmarsh 1995](Hindmarsh-1995-Polycystic-Ovaries-Hepatic-GSD) is the worked example of the full lifecycle: it was first ingested as a standalone page (no second paper yet on GSD-III reproductive/endocrine complications), then — once a later batch surfaced enough related papers — was folded into the new [Systemic And Endocrine Complications Of GSD-III](Systemic-And-Endocrine-Complications-Of-GSDIII) synthesis page while keeping its own page too. A standalone page is provisional, not a permanent category. This keeps every ingested paper accounted for somewhere in the wiki without requiring hundreds of thin, duplicative pages.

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
