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
updated: 2026-09-14
---

# GSD-III Differential Diagnosis Pitfalls

Several documented cases show GSD-III confused with other conditions in both directions — reinforcing that broad genetic sequencing, not clinical impression, is what actually resolves which condition a patient has.

## Documented mix-ups

- **Singer, Dimauro & Rowland 1984**: two adult-onset debrancher-deficiency patients initially diagnosed with [Charcot-Marie-Tooth disease](Charcot-Marie-Tooth-Disease) and motor neuron disease respectively before muscle biopsy corrected the diagnosis — the authors concluded "the diagnosis is impossible to make without performing a muscle biopsy" in adult-onset-weakness presentations. The paper's "motor neuron disease" label is generic (not a named subtype like ALS); MONDO has no exact term for the generic label itself, only specific subtypes (e.g. `MONDO:0004976`, amyotrophic lateral sclerosis), so no entity page is asserted for that half of the case. A third patient in the same report — a woman with stunted growth, delayed motor milestones, and lifelong nonprogressive weakness — shows the flip side of the same diagnostic problem: the identical enzyme defect that mimicked neuromuscular disease in the two men produced an entirely different, non-progressive childhood picture in her, underscoring how heterogeneous debrancher deficiency's presentation is even before a comparator disease enters the picture.
- **Smith, Kahler & Frush 2001**: two patients with confirmed [Niemann-Pick disease type B](Niemann-Pick-Disease-Type-B) had been previously diagnosed with a glycogen storage disease based on excessive glycogen appearance on liver biopsy alone — a caution that biopsy appearance alone, without biochemical confirmation, can misdiagnose an unrelated lysosomal storage disease as a GSD.
- **[Fahiminiya 2014](Fahiminiya-2014-WES-Qatar-GSD9C-Misdiagnosis)**: whole-exome sequencing reclassified a case initially suspected as GSD-III as GSD9C instead (see [GSD-IX](GSD-IX) for the subtype caveat) — this wiki's clearest demonstration that broad genetic sequencing resolves which GSD type a patient actually has.
- **Zeybek, Aydin & Zubarioglu 2014**: two patients referred with suspected [Fabry disease](Fabry-Disease) were ultimately diagnosed with GSD-III and ornithine transcarbamylase deficiency respectively.
- **[Ranganath & Jagadisan 2017](Ranganath-2017-GSD-VI-PYGL-Misdiagnosis)**: a 2.5-year-old girl presenting with short stature, transaminase elevation, and liver fibrosis (without cirrhosis) initially suggested GSD-III, but a pathogenic PYGL mutation confirmed **[GSD-VI](GSD-VI)** instead — the reverse direction of Djordjevic 2018's mix-up below. The authors' explicit message: GSD-VI should be included in the differential whenever GSD-III is clinically suspected, not treated as a rarer afterthought.
- **[Djordjevic et al. 2018](Djordjevic-2018-Serbian-GSD-I-Cohort-Reclassification)**: primarily a [GSD-I](GSD-I) genetics paper (Serbian population) — the paper in fact specifies subtype in detail, confirming 28 of 38 clinically-suspected patients as GSD Ib and 5 as GSD Ia by sequencing (an unexpectedly high Ib incidence for the region) — but among the same 38 patients, NGS reclassified the remaining 5 into five *different* non-GSD-I diagnoses: GSD-III, GSD-VI, GSD-IX, cholesteryl-ester storage disease, and Shwachman-Diamond syndrome. That spread — one clinical starting point (suspected GSD-I) fanning out into five distinct confirmed diagnoses, GSD-III being only one — is itself a differential-diagnosis-pitfalls data point beyond the single GSD-III mix-up the hub previously highlighted.
- **[Keyhanian et al. 2024](Keyhanian-2024-GSD-IX-Misdiagnosed-As-Hepatic-GSD)**: GSD-III was considered (and initially treated for) before genetic testing confirmed [GSD-IX](GSD-IX). The misdiagnosis carried a real treatment consequence, not just a labeling one: because GSD-I and GSD-III are the most common hepatic GSDs, the 4.5-year-old girl was managed empirically with the standard GSD-I/III approach (frequent feedings, complex carbohydrates, cornstarch, lactose restriction) before unfavorable growth velocity and hepatomegaly prompted genetic testing, which found a novel PHKB mutation (c.C412T, p.Q138X). Once GSD-IX was confirmed, treatment switched to a high-protein (>2 g/kg/day), low-fat diet — the distinct regimen GSD-IX requires — meaning the GSD-III-shaped misdiagnosis here didn't just delay the correct label, it delayed the correct diet.

## A comorbidity, not a misdiagnosis

**[Vahabi, Nilipour & Hosseini 2024](Vahabi-2023-Celiac-Disease-GSD-III-Comorbidity)** (see [Dual-Diagnosis Cases In GSD-III](Dual-Diagnosis-Cases-In-GSD-III)): a case where [celiac disease](Celiac-Disease) dominated the presenting picture and delayed recognition of co-occurring GSD-III — a comorbidity that complicates diagnosis without being a true misdiagnosis.

Each comparator disease above links to its own entity page carrying a verified MONDO binding in frontmatter (looked up via `scripts/kg/lookup-ontology-term.py lookup --prefix mondo --query "<term>" --exact`, or a stated fuzzy fallback), never hand-typed.

## See also

- [Zeybek 2015 — Suspected Fabry Disease, Confirmed GSD-III](Zeybek-2015-Fabry-Suspected-GSDIII-Confirmed-Diagnostic-Ambiguity)
- [Kappes-Horn 2006 — Polyglycosan Body Myopathy Differential](Kappes-Horn-2006-Polyglycosan-Body-Myopathy-Differential-Diagnosis)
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
- [Revenkova 1975](Revenkova-1975-Infantile-Glycogenosis-Case)
