---
type: source-summary
title: "Fahiminiya 2014 — WES in Consanguineous Qatari Families Reclassifies a GSD-III Diagnosis"
description: "Whole-exome sequencing reclassifies a suspected GSD-III diagnosis as GSD9C in a consanguineous Qatari family."
up: "[[Publications-GSD-Corpus]]"
source: "https://doi.org/10.1111/cge.12280"
ingestion_depth: abstract
concept: "[[GSD-III]]"
supports: "[[Corpus-Curation-Pipeline]]"
tags: [differential-diagnosis, whole-exome-sequencing, misdiagnosis, consanguinity]
evidence: C
lifecycle: stable
sources: ["https://doi.org/10.1111/cge.12280"]
updated: 2026-09-09
---

# Fahiminiya 2014 — WES in Consanguineous Qatari Families Reclassifies a GSD-III Diagnosis

Fahiminiya, Schwartzentruber, et al., "Whole exome sequencing unravels disease-causing genes in consanguineous families in Qatar" (*Clinical Genetics*, 2014, [doi:10.1111/cge.12280](https://doi.org/10.1111/cge.12280), PMID 24102521, 94 citations) is not primarily a GSD-III paper — it is a broad whole-exome-sequencing (WES) diagnostic study across 17 consanguineous Qatari families with diverse disorders — but one of its four solved cases is directly relevant to this corpus.

## Contribution

Applying WES as a molecular diagnostic tool across 17 consanguineous families, the study resolved the causal mutation in 4 of them, including one case that had been **clinically diagnosed as GSD-III but was reclassified by WES**.

## Key finding relevant to GSD-III

> "a novel nonsense homozygous (c.1034C>G) in PHKG2 causing glycogen storage disease type 9C (GSD9C) in a male with initial diagnosis of GSD3"

This is a documented instance of a patient carrying an initial clinical **GSD-III diagnosis being overturned by genetic testing** in favor of GSD9C (a phosphorylase kinase deficiency, not an AGL/debranching-enzyme defect) — the parent ontology term is `MONDO:0700291` ("glycogen storage disease IX", verified via `scripts/kg/lookup-ontology-term.py lookup --prefix mondo --query "glycogen storage disease IX" --exact`); like GSD-III's own IIIa/IIIb/IIIc/IIId split, MONDO has no separate term for the GSD9C subtype specifically, only the parent GSD-IX term. The paper reports this kind of correction happened in roughly 25% of their solved cases across all disorders studied, not GSD specifically.

## Where this intersects with the project

This paper is the concrete, citable precedent behind the caution already documented on [Corpus Curation Pipeline](Corpus-Curation-Pipeline) ([*supports*](Edge-Types#supports)): the corpus's `needs_review` flag exists precisely because clinical (pre-genetic) diagnoses of GSD-III are not always confirmed by genotyping, and a paper describing a GSD3-to-GSD9C reclassification is exactly the kind of source-level evidence that should route a corpus record into review rather than being trusted at face value. This paper's own record in the corpus is *not* being marked `needs_review` or `corpus_excluded` here — its abstract and title are correctly about a disease-classification methodology (WES) and reference GSD3/GSD9C as one solved case among many, not a false claim that the paper itself is about confirmed GSD-III pathology.

## Quote

> "Applying WES as a diagnostic tool led to the unambiguous identification of disease-causing mutations in phenotypically complex disorders or correction of the initial clinical diagnosis in similar to 25% of our cases."

## Link to the source

DOI: [10.1111/cge.12280](https://doi.org/10.1111/cge.12280) · PMID: 24102521.

## See also

- [GSD-III Differential Diagnosis Pitfalls](GSD-III-Differential-Diagnosis-Pitfalls)
- [Publications GSD Corpus](Publications-GSD-Corpus)
- [GSD-III](GSD-III)
- [Corpus Curation Pipeline](Corpus-Curation-Pipeline) — where this paper's misdiagnosis example is cited as a rationale for the `needs_review` flag
- [GSD-III Genetic And Prenatal Testing](GSD-III-Genetic-And-Prenatal-Testing) — cites Djordjevic 2018 as a smaller-scale echo of this paper's point that sequencing, not clinical impression, resolves GSD subtype
