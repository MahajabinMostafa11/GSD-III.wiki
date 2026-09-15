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
updated: 2026-09-15
---

# AGL Genotype-Phenotype Correlation

Whether a GSD-III patient's specific AGL genotype predicts their clinical course depends on the resolution at which you ask the question. Subtype reliably predicts risk; finer-grained genotype mostly does not, except for a few specific, well-characterized mutations.

## Where the evidence converges: subtype predicts phenotype

- **Brown, Debarsy & Chen 1990** (*Journal of Pediatrics*, [doi:10.1016/s0022-3476(05)81652-x](https://doi.org/10.1016/s0022-3476(05)81652-x), PMID 2295969): immunoblot across 41 patients — 31 GSD-IIIa, 4 GSD-IIIb, 3 GSD-IIID, 3 unknown — the largest protein-level subtyping cohort in this corpus, also demonstrating prenatal diagnosis by the same method.
- **[Wolf 1992](Wolf-1992-GSDIII-Biochemical-Myopathy-Cardiomyopathy)**: GSD-IIIb (liver-only, n=3) had no myopathy/cardiomyopathy; GSD-IIIa/IIId (both tissues, n=10) all had progressive myopathy, 6/10 progressive cardiomyopathy. **Boyette, Austin & Foster 2010**'s larger echo cohort (33 patients) corroborates this at scale: 12/23 IIIa patients had elevated LV mass vs. only 1/10 IIIb, and 9/10 IIIa patients with repeat echoes showed *increasing* LV mass over time (see [GSD-III Cardiomyopathy Prevalence And Progression](GSD-III-Cardiomyopathy-Prevalence-And-Progression) for the full cardiac literature).
- **[Hershkovitz & Mishori-Dery 1995](Hershkovitz-1995-RFLPs-Linkage-Families)** (*Journal of Inherited Metabolic Disease*): citing Hers et al. 1989, the field's standard subtype-prevalence breakdown — 78% GSD-IIIa, 15% GSD-IIIb, 7% GSD-IIId. This paper's own founding survey of the North African Jewish Israeli population (unusually high GSD-III prevalence, ~1:5,400) found every patient of that ancestry uniformly GSD-IIIa (both hypoglycemia and myopathy present) — the subtype-uniformity observation that motivated the molecular hunt resolved two years later by Lerner 1997, below.
- **[Bao 1996](Bao-1996-AGL-Exon3-Mutations-GSDIIIb)**: exon-3 mutations map specifically to GSD-IIIb (see [Mutation Exon3 17delAG Q6X](Mutation-Exon3-17delAG-Q6X)) — found in 9 of 12 GSD-IIIb patients tested (17delAG in 8, Q6X in 1) and in none of 31 GSD-IIIa patients, 2 GSD-IIId patients, or 28 normal controls. The rule is not exhaustive on the *second* allele of each compound-heterozygote, though: the partner mutations (R864X, R1228X, W680X) were not IIIb-specific — R864X and R1228X also turned up in GSD-IIIa patients, at 10.3% and 5.2% of Caucasian alleles respectively — so it is specifically the exon-3, codon-6 allele that predicts IIIb, not "any AGL nonsense mutation."
- **[Lerner 1997](Lerner-1997-AGL-4455delT-North-African-Jewish)**: a distinct founder mutation (4,455delT, truncating the last 30 amino acids of the 1,532-aa protein) maps to GSD-IIIa, with variable muscular severity even among identical-genotype carriers. It was found homozygous in every North African Jewish GSD-III patient examined and in none of 18 patients of other ethnic backgrounds — carrier prevalence in that population is 1:35, against an overall GSD-III incidence of roughly 1:100,000 births in the US.
- **[Austin, Boyette & Kishnani 2010](Austin-2010-AGL-Mutation-Analysis-25-Novel)** (*Genetics in Medicine*): full sequencing of 34 patients found 38 distinct AGL mutations (25 novel, 13 previously reported); the two IIIb-specific exon-3 mutations were found in every GSD-IIIb patient tested in this larger sample — reinforcing Bao's finding, while showing most patients otherwise carry *private* (non-recurrent) mutations requiring full sequencing.

**So**: which tissues retain enzyme activity reliably predicts myopathy/cardiomyopathy risk, and exon-3 mutations map onto the tissue-sparing subtype in the samples studied.

## Where the evidence diverges: fine-grained genotype does not cleanly predict severity

- **Yang, Stewart & Yang 1991** (*Neuromuscular Disorders*): a 54-year-old woman with a mild clinical course had complete absence of debrancher protein and undetectable enzyme activity — the authors explicitly state the mild phenotype "could not be explained by residual debrancher enzyme activity."
- **[Hashimoto, Endo & Murase 1998](Hashimoto-1998-Point-Mutation-Acceptor-Splice-Site)**: a homozygous GSD-IIIb patient with no exon-3 mutation at all (see [Mutation IVS32 Splice Variant](Mutation-IVS32-Splice-Variant)) — complicates, but does not refute, the exon-3-specificity finding.
- **Glaser, Muller-Hocker & Schoser 2009**: the same [W1327X](Mutation-W1327X) founder mutation that produces survivable phenotypes in Turkey and Tunisia produced a severe, fatal phenotype in a German-Ukrainian family — a direct complication to any assumption that a given founder mutation carries consistent severity across populations.
- **[Hubert 2016](Hubert-2016-GSDIII-Natural-History)**, the largest cohort by far (175 patients from 147 families), found **no significant correlation between (non-)missense AGL genotype and hepatic, cardiac, or muscular complications** in adult patients. This does not contradict the subtype-level findings above — Hubert's cohort still reports subtype-consistent complication rates (58% cardiac involvement, 34% muscle pain) — but it is a direct, larger-scale qualifier on any expectation that finer-grained mutation type predicts individual outcome. Underscoring how private this gene's mutation spectrum remains even at this scale: 58 distinct AGL mutations were identified across the 76 families genotyped, non-missense types overrepresented, 21 of them novel.
- **Chong-Nguyen, Fayssoil & Laforet 2018** (37 patients, two French centers): nonsense mutations were associated with more left-ventricular hypertrophy in *univariate* analysis, but that association **did not hold up in multivariate analysis** — a concrete example of an apparent genotype-severity signal that looked real on first pass and did not survive proper adjustment, reinforcing Hubert's larger-scale null finding rather than complicating it.

## Where fine-grained genotype does predict mechanism

- **[Murase, Kanda & Takahashi 1999](Murase-1999-First-Causative-Missense-Mutation-G1448R)**: the first missense mutation ever identified, [G1448R](Mutation-G1448R), at the glycogen-binding site — homozygous in the patient and absent from controls, distinguished from a second, co-occurring glycine-to-arginine change (G1115R) that the authors ruled out as a benign polymorphism because it also turned up in healthy controls. That benign-vs-pathogenic discrimination is a methodological template this literature relies on repeatedly when evaluating novel private variants.
- Independent clinical and biochemical convergence on two specific mutations: [R1147G](Mutation-R1147G) (isolated glucosidase deficiency, discovered by [Gokcay et al. 2009](Gokcay-2009-Turkish-Cohort-R1147G-Isolated-Glucosidase-Deficiency) in a systematic 23-patient Turkish cohort, not an isolated anecdote, and independently confirmed biochemically by Cheng 2009) and [L620P](Mutation-L620P) (isolated transferase deficiency, found by [Fateen 2009](Fateen-2009-Egyptian-AGL-Mutations-L620P-IIId) in the rare GSD-IIId subtype — only the second mutation ever reported to cause IIId — and independently confirmed biochemically by Cheng 2009) — strong evidence such prediction is possible for specific, well-characterized mutations, just not yet generalizable to broad genotype classes. [Cheng 2009](Cheng-2009-Distinct-Missense-Mutations-Diverse-Cellular-Functions) additionally shows *why* isolated deficiencies are enough to cause full-blown disease: inactivating either the transferase or the glucosidase activity alone is sufficient to cause GSD-III, while carbohydrate-binding-domain mutations (G1448R, Y1445ins) are more severe still, abolishing both activities plus carbohydrate binding and specifically triggering proteasomal degradation of the protein.
- The catalytic-residue mapping underlying all of the above (Nakayama et al. 2001, on [AGL Protein Structure And Catalytic Mechanism](AGL-Protein-Structure-And-Catalytic-Mechanism)) identified separate residues for each activity (Asp-535/Glu-564/Asp-670 for transferase, Asp-1086/Asp-1147 for glucosidase) — the structural reason L620P and R1147G can each selectively knock out one activity in the first place. The 2025 human cryo-EM structure (Chen, Chen & Guan) extends this into a broader mechanistic taxonomy: GSD-III mutations act through at least three distinct routes — reduced catalytic activity, disrupted glycogen-binding, or loss of overall structural integrity — rather than one uniform mode of failure. A genuine complication for interpreting *older* mutation-classification papers in this corpus: Uno et al. 2024 found the traditional disproportionation assay long used to classify GSD-III mutations by activity is itself an "abnormal" side activity unrepresentative of AGL's true physiological substrate specificity — a caution this page does not resolve, since it postdates (and was not applied to reclassify) the older studies cited above.
- **[Lafhal, Elmazi & Assiri 2025](Lafhal-2025-Novel-Nonsense-Mutation-Morocco)** (*Molecular Biology Reports*): the first genetically confirmed Moroccan case, a novel nonsense mutation in the glycogen-binding domain; the homozygous patient died before age three despite dietary management — a genotype-severity hypothesis at the level of a structural domain, more granular than the subtype-level or single-residue correlations above.

## Conclusion (honestly scoped)

Subtype remains the most reliable predictor. Exon-3 mutations are the *most common* cause of GSD-IIIb in the largest samples, but not the *only* cause. Fine-grained genotype beyond the subtype split is still not shown to predict complication severity in the largest cohort studied. The clearest cases of successful fine-grained prediction are R1147G and L620P — each independently confirmed both clinically and biochemically — showing such prediction is possible for specific mutations, just not yet generalizable to broad classes. Several specific mutations (the intron-32 splice variant, R408X, W1327X, R285X, c.1735+1G>T) have each recurred independently across two or more unrelated populations — recurrence, not single-founder spread, appears to be the norm for this gene's more common alleles (see [AGL Recurrent Mutations](AGL-Recurrent-Mutations)). Glaser 2009's W1327X family is a genuine complication even to the "same mutation, similar outcome across populations" pattern otherwise documented for recurrent alleles.

This page is marked `hub: true`: all 17 named-mutation entity pages carry `up:` pointing here, and this page is not expected to individually enumerate each one back — see [Index](index_GSD-III#named-mutations-entity-pages) for the full list.

## See also

- [Feng 2024 — Non-Missense vs. Missense Genotype Groups, 26 Cases](Feng-2024-26-Cases-Genetic-Clinical-Characteristics)
- [Nonaka 2001 — Exon 11 Skipping Mutation, Fatal GSD-IIId](Nonaka-2001-Exon-11-Skipping-Mutation-GSDIIId-Fatal)
- [Parini 2003 — Five Novel AGL Mutations in GSD-III Patients](Parini-2003-Five-Novel-AGL-Mutations)
- [Yamanaka 1992 — Muscle Involvement in 19 Japanese Patients](Yamanaka-1992-Muscle-Involvement-19-Japanese-Patients)
- [Al-Jbali 2011 — Consanguineous SNP Annotation (AGL/COL6A2)](Al-Jbali-2011-Consanguineous-SNP-Annotation-AGL-COL6A2)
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
- [GSD-III Cardiomyopathy Prevalence And Progression](GSD-III-Cardiomyopathy-Prevalence-And-Progression)
- [AGL Protein Structure And Catalytic Mechanism](AGL-Protein-Structure-And-Catalytic-Mechanism)
- [Takemura 1983](Takemura-1983-Adult-Onset-Type-III-Glycogenosis-Case)
- [Cornelio 1985](Cornelio-1985-Myopathies-Due-To-Enzyme-Deficiencies-Review)
- [Winterer 1985](Winterer-1985-Myopathy-Debrancher-Enzyme-Deficiency)
