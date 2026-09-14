---
type: concept
title: "GSD-III Differential Diagnosis Pitfalls"
description: "Documented misdiagnosis cases in both directions between GSD-III and other conditions, underscoring that genetic testing -- not clinical impression -- resolves subtype."
up: "[[GSD-III]]"
concept: "[[GSD-III]]"
tags: [diagnosis, differential-diagnosis, misdiagnosis]
evidence: C
hub: true
lifecycle: stable
sources: ["raw sources/publications_gsd.json"]
updated: 2026-09-11
---

# GSD-III Differential Diagnosis Pitfalls

Several documented cases show GSD-III confused with other conditions in both directions — reinforcing that broad genetic sequencing, not clinical impression, is what actually resolves which condition a patient has.

## Documented mix-ups

- **Singer, Dimauro & Rowland 1984**: two adult-onset debrancher-deficiency patients initially diagnosed with [Charcot-Marie-Tooth disease](Charcot-Marie-Tooth-Disease) and motor neuron disease respectively before muscle biopsy corrected the diagnosis — the authors concluded "the diagnosis is impossible to make without performing a muscle biopsy" in adult-onset-weakness presentations. The paper's "motor neuron disease" label is generic (not a named subtype like ALS); MONDO has no exact term for the generic label itself, only specific subtypes (e.g. `MONDO:0004976`, amyotrophic lateral sclerosis), so no entity page is asserted for that half of the case.
- **Smith, Kahler & Frush 2001**: two patients with confirmed [Niemann-Pick disease type B](Niemann-Pick-Disease-Type-B) had been previously diagnosed with a glycogen storage disease based on excessive glycogen appearance on liver biopsy alone — a caution that biopsy appearance alone, without biochemical confirmation, can misdiagnose an unrelated lysosomal storage disease as a GSD.
- **[Fahiminiya 2014](Fahiminiya-2014-WES-Qatar-GSD9C-Misdiagnosis)**: whole-exome sequencing reclassified a case initially suspected as GSD-III as GSD9C instead (see [GSD-IX](GSD-IX) for the subtype caveat) — this wiki's clearest demonstration that broad genetic sequencing resolves which GSD type a patient actually has.
- **Zeybek, Aydin & Zubarioglu 2014**: two patients referred with suspected [Fabry disease](Fabry-Disease) were ultimately diagnosed with GSD-III and ornithine transcarbamylase deficiency respectively.
- **Ranganath & Jagadisan 2017**: a child presenting with short stature, transaminase elevation, and liver fibrosis initially suggested GSD-III, but a pathogenic PYGL mutation confirmed **[GSD-VI](GSD-VI)** instead — the reverse direction of Djordjevic 2018's mix-up below.
- **Djordjevic et al. 2018**: primarily a [GSD-I](GSD-I) genetics paper (Serbian population) (the paper does not specify which GSD-I subtype), but among 38 patients with clinical suspicion of GSD-I, NGS reclassified 5 into other diagnoses including GSD-III.
- **Keyhanian et al. 2024**: GSD-III was considered (and initially treated for) before genetic testing confirmed [GSD-IX](GSD-IX).

## A comorbidity, not a misdiagnosis

**Vahabi, Nilipour & Hosseini 2024** (see [Dual-Diagnosis Cases In GSD-III](Dual-Diagnosis-Cases-In-GSD-III)): a case where [celiac disease](Celiac-Disease) dominated the presenting picture and delayed recognition of co-occurring GSD-III — a comorbidity that complicates diagnosis without being a true misdiagnosis.

Each comparator disease above links to its own entity page carrying a verified MONDO binding in frontmatter (looked up via `scripts/kg/lookup-ontology-term.py lookup --prefix mondo --query "<term>" --exact`, or a stated fuzzy fallback), never hand-typed.

## See also

- [The GSD-III Facial-Phenotype Dispute](GSD-III-Facial-Phenotype-Dispute)
- [GSD-III Functional And Enzymatic Testing](GSD-III-Functional-And-Enzymatic-Testing)
- [GSD-III Imaging And Spectroscopy](GSD-III-Imaging-And-Spectroscopy)
- [Renal Function In GSD-III](Renal-Function-In-GSD-III)
- [GSD-III Genetic And Prenatal Testing](GSD-III-Genetic-And-Prenatal-Testing)
- [Fahiminiya 2014](Fahiminiya-2014-WES-Qatar-GSD9C-Misdiagnosis)
- [Dual-Diagnosis Cases In GSD-III](Dual-Diagnosis-Cases-In-GSD-III)
- [Corpus Curation Pipeline](Corpus-Curation-Pipeline)
- [Charcot-Marie-Tooth Disease](Charcot-Marie-Tooth-Disease)
- [Niemann-Pick Disease Type B](Niemann-Pick-Disease-Type-B)
- [Fabry Disease](Fabry-Disease)
- [GSD-VI](GSD-VI)
- [GSD-I](GSD-I)
- [GSD-IX](GSD-IX)
- [Celiac Disease](Celiac-Disease)
- [GSD-III](GSD-III)
- [Singer 1984](Singer-1984-Varieties-Neuromuscular-Debrancher-Deficiency)
