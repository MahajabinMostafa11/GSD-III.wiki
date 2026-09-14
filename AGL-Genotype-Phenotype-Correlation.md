---
type: concept
title: "AGL Genotype-Phenotype Correlation"
description: "Subtype (which tissues retain residual enzyme activity) reliably predicts myopathy/cardiomyopathy risk; fine-grained genotype beyond that split mostly does not."
up: "[[GSD-III]]"
concept: "[[GSD-III]]"
supports: ["[[GSD-III-Cardiomyopathy-Prevalence-And-Progression]]", "[[AGL-Gene-Structure-And-Cloning]]"]
tags: [AGL, genotype-phenotype, mutation-spectrum]
evidence: C
hub: true
lifecycle: stable
sources: ["raw sources/publications_gsd.json"]
updated: 2026-09-11
---

# AGL Genotype-Phenotype Correlation

Whether a GSD-III patient's specific AGL genotype predicts their clinical course depends on the resolution at which you ask the question. Subtype reliably predicts risk; finer-grained genotype mostly does not, except for a few specific, well-characterized mutations.

## Where the evidence converges: subtype predicts phenotype

- **Brown, Debarsy & Chen 1990** (*Journal of Pediatrics*, [doi:10.1016/s0022-3476(05)81652-x](https://doi.org/10.1016/s0022-3476(05)81652-x), PMID 2295969): immunoblot across 41 patients — 31 GSD-IIIa, 4 GSD-IIIb, 3 GSD-IIID, 3 unknown — the largest protein-level subtyping cohort in this corpus, also demonstrating prenatal diagnosis by the same method.
- **[Wolf 1992](Wolf-1992-GSDIII-Biochemical-Myopathy-Cardiomyopathy)**: GSD-IIIb (liver-only, n=3) had no myopathy/cardiomyopathy; GSD-IIIa/IIId (both tissues, n=10) all had progressive myopathy, 6/10 progressive cardiomyopathy.
- **Hershkovitz & Mishori-Dery 1995** (*Journal of Inherited Metabolic Disease*): citing Hers et al. 1989, the field's standard subtype-prevalence breakdown — 78% GSD-IIIa, 15% GSD-IIIb, 7% GSD-IIId.
- **[Bao 1996](Bao-1996-AGL-Exon3-Mutations-GSDIIIb)**: exon-3 mutations map specifically to GSD-IIIb (see [Mutation Exon3 17delAG Q6X](Mutation-Exon3-17delAG-Q6X)).
- **[Lerner 1997](Lerner-1997-AGL-4455delT-North-African-Jewish)**: a distinct founder mutation (4,455delT) maps to GSD-IIIa, with variable muscular severity even among identical-genotype carriers.
- **Austin, Boyette & Kishnani 2010** (*Genetics in Medicine*): full sequencing of 34 patients confirmed the two IIIb-specific exon-3 mutations were found in every GSD-IIIb patient tested in this larger sample — reinforcing Bao's finding, while showing most patients otherwise carry *private* (non-recurrent) mutations requiring full sequencing.

**So**: which tissues retain enzyme activity reliably predicts myopathy/cardiomyopathy risk, and exon-3 mutations map onto the tissue-sparing subtype in the samples studied.

## Where the evidence diverges: fine-grained genotype does not cleanly predict severity

- **Yang, Stewart & Yang 1991** (*Neuromuscular Disorders*): a 54-year-old woman with a mild clinical course had complete absence of debrancher protein and undetectable enzyme activity — the authors explicitly state the mild phenotype "could not be explained by residual debrancher enzyme activity."
- **Hashimoto, Endo & Murase 1998**: a homozygous GSD-IIIb patient with no exon-3 mutation at all (see [Mutation IVS32 Splice Variant](Mutation-IVS32-Splice-Variant)) — complicates, but does not refute, the exon-3-specificity finding.
- **Glaser, Muller-Hocker & Schoser 2009**: the same [W1327X](Mutation-W1327X) founder mutation that produces survivable phenotypes in Turkey and Tunisia produced a severe, fatal phenotype in a German-Ukrainian family — a direct complication to any assumption that a given founder mutation carries consistent severity across populations.
- **[Hubert 2016](Hubert-2016-GSDIII-Natural-History)**, the largest cohort by far (175 patients), found **no significant correlation between (non-)missense AGL genotype and hepatic, cardiac, or muscular complications** in adult patients. This does not contradict the subtype-level findings above — Hubert's cohort still reports subtype-consistent complication rates (58% cardiac involvement, 34% muscle pain) — but it is a direct, larger-scale qualifier on any expectation that finer-grained mutation type predicts individual outcome.

## Where fine-grained genotype does predict mechanism

- **Murase, Kanda & Takahashi 1999**: the first missense mutation ever identified, [G1448R](Mutation-G1448R), at the glycogen-binding site.
- Independent clinical and biochemical convergence on two specific mutations: [R1147G](Mutation-R1147G) (isolated glucosidase deficiency, Gokcay 2009 + Cheng 2009) and [L620P](Mutation-L620P) (isolated transferase deficiency, Fateen 2009 + Cheng 2009) — strong evidence such prediction is possible for specific, well-characterized mutations, just not yet generalizable to broad genotype classes.
- **Lafhal, Elmazi & Assiri 2025** (*Molecular Biology Reports*): the first genetically confirmed Moroccan case, a novel nonsense mutation in the glycogen-binding domain; the homozygous patient died before age three despite dietary management — a genotype-severity hypothesis at the level of a structural domain, more granular than the subtype-level or single-residue correlations above.

## Conclusion (honestly scoped)

Subtype remains the most reliable predictor. Exon-3 mutations are the *most common* cause of GSD-IIIb in the largest samples, but not the *only* cause. Fine-grained genotype beyond the subtype split is still not shown to predict complication severity in the largest cohort studied. The clearest cases of successful fine-grained prediction are R1147G and L620P — each independently confirmed both clinically and biochemically — showing such prediction is possible for specific mutations, just not yet generalizable to broad classes. Several specific mutations (the intron-32 splice variant, R408X, W1327X, R285X, c.1735+1G>T) have each recurred independently across two or more unrelated populations — recurrence, not single-founder spread, appears to be the norm for this gene's more common alleles (see [AGL Recurrent Mutations](AGL-Recurrent-Mutations)). Glaser 2009's W1327X family is a genuine complication even to the "same mutation, similar outcome across populations" pattern otherwise documented for recurrent alleles.

This page is marked `hub: true`: all 17 named-mutation entity pages carry `up:` pointing here, and this page is not expected to individually enumerate each one back — see [Index](index_GSD-III#named-mutations-entity-pages) for the full list.

## See also

- [AGL Recurrent Mutations](AGL-Recurrent-Mutations)
- [AGL Mutation Surveys By Region](AGL-Mutation-Surveys-By-Region)
- [Uniparental Isodisomy In GSD-III](Uniparental-Isodisomy-In-GSD-III)
- [Research Groups And Cohorts](Research-Groups-And-Cohorts)
- [Hubert 2016](Hubert-2016-GSDIII-Natural-History)
- [Wolf 1992](Wolf-1992-GSDIII-Biochemical-Myopathy-Cardiomyopathy)
- [Bao 1996](Bao-1996-AGL-Exon3-Mutations-GSDIIIb)
- [Lerner 1997](Lerner-1997-AGL-4455delT-North-African-Jewish)
- [GSD-III](GSD-III)
- [Brown 1990](Brown-1990-Immunoblot-Analyses-Debranching-Enzyme-Different)
- [Yang 1991](Yang-1991-Adult-Mild-But-Complete-Absence)
