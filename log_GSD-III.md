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

## [2026-09-09] ingest | Scaled batch 1/~17: 40 more corpus papers (top-cited by citation count)
- by: MahajabinMostafa11 via claude-code
- Per user request, processing the full remaining 691 abstracted corpus records rather than deferring to future work; user confirmed (via question) the approach: cite matched papers as evidence inside synthesis pages rather than giving each its own page, and create new synthesis pages as real recurring themes emerge
- Extended all 4 existing synthesis pages with real per-paper evidence from this batch: [AGL Gene And Protein Structure](AGL-Gene-And-Protein-Structure) (+4 papers, incl. the GDE crystal structure), [AGL Mutation Spectrum And Genotype Phenotype Correlation](AGL-Mutation-Spectrum-And-Genotype-Phenotype-Correlation) (+4 papers), [Cardiac And Muscle Involvement In GSD-III](Cardiac-And-Muscle-Involvement-In-GSDIII) (+6 papers, incl. Boyette 2010 showing cardiac mass is progressive with age in IIIa specifically), [Hepatic Adenoma And HCC Risk In GSD-III](Hepatic-Adenoma-And-HCC-Risk-In-GSDIII) (+3 papers, incl. Meerman 1997's IIIb-with-HCC case complicating the "IIIb is milder" framing, and Smith 2019 showing liver fibrosis persists despite normalizing liver enzymes)
- Created 3 new `type: synthesis` pages for themes with no prior page: [Dietary And Nutritional Management Of GSD-III](Dietary-And-Nutritional-Management-Of-GSDIII) (7 papers), [Diagnostic Approaches For GSD-III](Diagnostic-Approaches-For-GSDIII) (4 papers), [Animal Models And Experimental Therapies For GSD-III](Animal-Models-And-Experimental-Therapies-For-GSDIII) (5 papers)
- Created [Hindmarsh 1995](Hindmarsh-1995-Polycystic-Ovaries-Hepatic-GSD) as a standalone source-summary page (PCOS/hyperinsulinism in hepatic GSD) — the only paper on this theme so far, per [Corpus Curation Pipeline](Corpus-Curation-Pipeline)'s citation-scaling policy (documented in this same batch) for when a paper doesn't fit an existing or new synthesis
- Flagged 3 corpus records (Nelson 1984 on maize, Lange 1980 on GSD type Ib, Cocjin 1994 on GSD type IV) as recall-imprecision cases on [Corpus Curation Pipeline](Corpus-Curation-Pipeline) — matched by keyword search but not substantively about GSD-III, so deliberately not given GSD-III source-summary pages
- Updated [GSD-III](GSD-III) with a "Findings from the literature" list covering all 7 synthesis pages plus standalone findings, and a new "General reviews" section citing 4 broad GSD reviews (Ozen 2007, Gumus 2023, Wolfsdorf 1999, Angelini 2015) that ground the page's opening description
- ~651 abstracted records remain to be processed in further batches of this same ingest

## [2026-09-09] ingest | Scaled batch 2/~17: 40 more corpus papers
- by: MahajabinMostafa11 via claude-code
- Extended all synthesis pages heavily: [AGL Mutation Spectrum And Genotype Phenotype Correlation](AGL-Mutation-Spectrum-And-Genotype-Phenotype-Correlation) (+8 papers, incl. Hashimoto 1998 showing GSD-IIIb can occur without any exon 3 mutation — a genuine complication of Bao 1996, not a refutation — and Gokcay/Cheng 2009's independent clinical+biochemical convergence on the R1147G mutation's isolated-glucosidase-deficiency effect), [Cardiac And Muscle Involvement In GSD-III](Cardiac-And-Muscle-Involvement-In-GSDIII) (+9 papers, incl. Austin 2010 revising "neuropathy is rare" to "neuropathy is age-dependent, including in IIIb"), [AGL Gene And Protein Structure](AGL-Gene-And-Protein-Structure) (+4 papers, new "Protein turnover and autophagy" subsection linking Brown 1978, Cheng 2007, Cheng 2009, and Madelaine 2019), [Hepatic Adenoma And HCC Risk In GSD-III](Hepatic-Adenoma-And-HCC-Risk-In-GSDIII) (+2), [Dietary And Nutritional Management Of GSD-III](Dietary-And-Nutritional-Management-Of-GSDIII) (+2, lipids and fructose as distinct levers), [Animal Models And Experimental Therapies For GSD-III](Animal-Models-And-Experimental-Therapies-For-GSDIII) (+3, incl. Moggio 2014's mouse model diverging from Chen 2014's on cirrhosis/adenoma presence — flagged as unresolved, not smoothed over), [Diagnostic Approaches For GSD-III](Diagnostic-Approaches-For-GSDIII) (+3)
- Created [Systemic And Endocrine Complications Of GSD-III](Systemic-And-Endocrine-Complications-Of-GSDIII) (7 papers: reproductive endocrinology, bone density, renal function, diabetes) and folded the existing standalone [Hindmarsh 1995](Hindmarsh-1995-Polycystic-Ovaries-Hepatic-GSD) page into it once a corroborating paper (Lee & Leonard 1995) surfaced — the first real instance of [Corpus Curation Pipeline](Corpus-Curation-Pipeline)'s "standalone page is provisional" policy in action
- Flagged 1 more recall-imprecision case (Terribile et al. 2013, a soil-science paper matched on the "GSD" = "grain-size distribution" acronym collision) and a new, distinct corpus-quality category: **abstract/title mismatch** — Kuroda 1997's stored abstract is clearly unrelated reference-list text, not that paper's actual abstract, so no finding is cited from it
- Updated [GSD-III](GSD-III) (added the new synthesis page to "Findings from the literature," added Berling 2021 to "General reviews" as a GSD-III-specific review distinct from the broader all-GSD-types reviews already listed) and `Publications-GSD-Corpus.md` (updated processed-record count to 93/704, added the new synthesis page)
- ~611 abstracted records remain

## [2026-09-09] ingest | Scaled batch 3/~17: 40 more corpus papers
- by: MahajabinMostafa11 via claude-code
- No new synthesis page needed this batch — all 40 papers folded into the 7 existing synthesis pages, extending [Cardiac And Muscle Involvement In GSD-III](Cardiac-And-Muscle-Involvement-In-GSDIII) (+6 papers) to a genuinely well-replicated finding: four independent methodologies (echocardiography, EMG/motor testing, muscle ultrasound) now confirm GSD-IIIa's muscle/cardiac involvement progresses with age
- [Hepatic Adenoma And HCC Risk In GSD-III](Hepatic-Adenoma-And-HCC-Risk-In-GSDIII) (+2) gained a genuine revision, not just an addition: Oterdoom 2015 documents HCC **without underlying cirrhosis**, complicating this wiki's earlier "cirrhosis drives HCC risk" framing — surveillance should not wait for cirrhosis to appear
- [AGL Mutation Spectrum And Genotype Phenotype Correlation](AGL-Mutation-Spectrum-And-Genotype-Phenotype-Correlation) (+7) gained Tang 2002's haplotype proof that the intron-32 mutation is *recurrent* (arose independently more than once) rather than a single founder, an Inuit founder-mutation population (Polychronakos 2015, ~1:2500 prevalence), and the first case of GSD-III via uniparental isodisomy (Liu 2019) rather than standard biparental inheritance
- [Dietary And Nutritional Management Of GSD-III](Dietary-And-Nutritional-Management-Of-GSDIII) (+4), [Diagnostic Approaches For GSD-III](Diagnostic-Approaches-For-GSDIII) (+7), [Animal Models And Experimental Therapies For GSD-III](Animal-Models-And-Experimental-Therapies-For-GSDIII) (+4, incl. a new rat model and a 6th distinct experimental-therapy strategy), [AGL Gene And Protein Structure](AGL-Gene-And-Protein-Structure) (+3), and [Systemic And Endocrine Complications Of GSD-III](Systemic-And-Endocrine-Complications-Of-GSDIII) (+5, incl. Ramachandran 2012's substantial pregnancy-outcomes series) each extended further
- Flagged 2 more recall-imprecision cases on [Corpus Curation Pipeline](Corpus-Curation-Pipeline) (Sasse 1977, fructose-induced glycogen accumulation in normal mouse liver — not the AGL-deficiency disease; Miao et al. 2022, a cucumber GWAS with "gSD" gene-locus labels) and one near-empty-abstract case (Kurita 1995, cited by title only, no fabricated detail)
- Updated `Publications-GSD-Corpus.md` (processed-record count now 133/704) and `index_GSD-III.md` (synthesis page paper counts)
- ~571 abstracted records remain
