---
type: entity
title: "GSD-III"
description: "Glycogen Storage Disease Type III (Cori/Forbes disease), an AGL debranching-enzyme deficiency with liver, cardiac, and muscle involvement."
up: "[[Home_GSD-III]]"
ontology_id: MONDO:0009291
ontology_label: glycogen storage disease III
tags: [disease, metabolic-disorder, glycogen-storage-disease]
hub: true
lifecycle: stable
sources: ["raw sources/publications_gsd.json"]
updated: 2026-09-15
---

# GSD-III

Glycogen Storage Disease Type III (GSD-III), also known as Cori disease or Forbes disease, is an autosomal recessive deficiency of the glycogen debranching enzyme (AGL) spanning clinical subtypes IIIa, IIIb, IIIc, and IIId, with liver, cardiac, and skeletal muscle involvement.

## Ontology binding

`MONDO:0009291` ("glycogen storage disease III"), verified via `scripts/kg/lookup-ontology-term.py lookup --prefix mondo --query "glycogen storage disease III" --exact`. No `ontology_xrefs` recorded — the lookup script's OLS adapter does not surface cross-references, so none are fabricated here.

**Subtype caution**: IIIa/IIIb/IIIc/IIId do not have their own MONDO terms. An exact lookup for `"glycogen storage disease IIIa"` returned no result, and a fuzzy fallback returned only an unrelated canine term (`MONDO:1010717`, "glycogen storage disease, AGL-related, dog"). Exact lookups for the synonyms `"Cori disease"` and `"Forbes disease"` also returned nothing. Subtypes are distinguished clinically and by which tissues (liver-only in IIIb vs. liver+muscle in IIIa) are affected, not by separate ontology identifiers — the parent `MONDO:0009291` binding covers all subtypes.

## In this wiki

The disease's literature base is tracked as the [Publications GSD Corpus](Publications-GSD-Corpus), a bibliographic corpus of 811 records assembled via the process described in [Corpus Curation Pipeline](Corpus-Curation-Pipeline). (The `concept` edge between the two pages is asserted on the corpus page, which is the literature page discussing this disease concept — see [Edge-Types](Edge-Types#concept) for the domain/range convention.)

This page is marked `hub: true`: every paper page in the corpus carries a `concept` edge pointing here, and this page is not expected to enumerate each one individually in return (that would duplicate the [Publications GSD Corpus](Publications-GSD-Corpus) paper listing and the Index). See the Index or the corpus page for the full paper catalog; this page links only to a representative set of topic pages and the corpus/pipeline pages directly.

## Findings from the literature

The corpus has been read and synthesized into recurring-finding pages, each drawing on multiple independent papers rather than any single one:

- [AGL Gene Structure And Cloning](AGL-Gene-Structure-And-Cloning) — the gene's genomic organization, tissue-specific isoforms, and protein structure
- [AGL Genotype-Phenotype Correlation](AGL-Genotype-Phenotype-Correlation) — which genotype features do (and don't) predict clinical course
- [GSD-III Cardiomyopathy Prevalence And Progression](GSD-III-Cardiomyopathy-Prevalence-And-Progression) — cardiomyopathy/myopathy risk by subtype, and how it progresses with age
- [GSD-III Hepatic Adenoma And HCC Risk](GSD-III-Hepatic-Adenoma-And-HCC-Risk) — liver cancer risk, and how the evidence for it grew with follow-up time
- [High-Protein And Ketogenic Diets For GSD-III](High-Protein-And-Ketogenic-Diets-For-GSD-III) — how treatment guidance shifted from carbohydrate-centric feeding toward higher-protein and ketogenic approaches
- [GSD-III Genetic And Prenatal Testing](GSD-III-Genetic-And-Prenatal-Testing) — the shift from tissue biopsy toward blood-sample and genetic testing
- [Gene Therapy For GSD-III](Gene-Therapy-For-GSD-III) — mouse and canine models and the experimental (non-dietary) therapies tested in them
- [Reproductive Endocrinology In GSD-III](Reproductive-Endocrinology-In-GSD-III) — reproductive endocrinology, bone density, renal function, and diabetes
- [Research Groups And Cohorts](Research-Groups-And-Cohorts) — which institutions and patient populations this literature actually comes from

[Fahiminiya 2014](Fahiminiya-2014-WES-Qatar-GSD9C-Misdiagnosis) (a documented GSD3-to-GSD9C misdiagnosis) remains a standalone finding, relevant to corpus quality rather than clinical synthesis.

## General reviews of GSD-III (in the context of all glycogen storage diseases)

Several broad reviews of the glycogen storage disease family ground this page's basic description in real citations rather than uncited domain knowledge: [Ozen 2007](Ozen-2007-Glycogen-Storage-Diseases-New-Perspectives) (*World Journal of Gastroenterology*, PMID 17552001) and its 2023 update by Gumus & Ozen (same journal, PMID 37476587) both give the GSD-IIIa (liver+muscle) vs. IIIb (liver-only) split and an overall GSD incidence of 1 per 20,000–43,000 live births; [Wolfsdorf & Holm 1999](Wolfsdorf-1999-Diseases-Phenotypic-Genetic-Biochemical-Characteristics) (*Endocrinology and Metabolism Clinics of North America*, PMID 10609121) is the source for the "hypoglycaemia risk diminishes with age, liver shrinks at puberty, but cirrhosis/myopathy/cardiomyopathy can still develop in adulthood" framing, and states explicitly that **whether dietary therapy actually prevents these persisting GSD-III complications remains an open, unresolved question** — not merely an implicit gap, contrasted against GSD-I, where nephropathy and hepatic-adenoma malignant potential are stated to persist despite diet, and against the phosphorylase-deficiency GSDs, characterized as milder with good biochemical normalization by puberty; [Angelini 2015](Angelini-2015-Metabolic-Myopathies-Spectrum-Review) (*BBA — Molecular Basis of Disease*, PMID 24997454) situates GSD-III (as Cori disease) among the broader spectrum of metabolic myopathies, alongside GSD-V, CPT-II deficiency, and ETF-dehydrogenase deficiency, though its own primary focus is Pompe disease and it reports no new GSD-III-specific data; [Berling, Ronzitti & Wahbi 2021](Berling-2021-Narrative-Review-Neuromuscular-Cardiac-Therapeutic) (*Journal of Inherited Metabolic Disease*, PMID 33368379) is a more recent, GSD-III-specific narrative review focused on neuromuscular, cardiac, and therapeutic aspects (rather than the broader all-GSD-types framing of the other four) — it frames adult GSD-III specifically as a differential-diagnosis consideration for left ventricular hypertrophy/hypertrophic cardiomyopathy, exercise intolerance, and cirrhosis/liver failure, and highlights gene therapy aimed at enzyme replacement as the leading upcoming long-term therapeutic strategy; [John, Roviati & Anastasopoulou 2026](John-2026-StatPearls-GSD-Classification) (*StatPearls*, PMID 29083788) is a general clinical-reference classification of all GSD subtypes by affected organ system, cited here only for its GSD-III classification context. None of these six has its own wiki page — see [Corpus Curation Pipeline](Corpus-Curation-Pipeline) for why.

A seventh reference, **[Schreuder, Rossi & Grünert (GeneReviews)](Schreuder-GeneReviews-GSD-III-Clinical-Management)**, is different in kind from the six above: rather than covering all GSD types briefly, it is a comprehensive clinical-management reference specific to GSD-III alone (diagnosis, dietary/perioperative/pregnancy management, surveillance schedule, genetic counseling) — cited in more depth on [GSD-III Hepatic Adenoma And HCC Risk](GSD-III-Hepatic-Adenoma-And-HCC-Risk) for its independent corroboration that liver transplantation may worsen myopathy.

## See also

- [Publications GSD Corpus](Publications-GSD-Corpus) — the literature corpus for this disease
- [Corpus Curation Pipeline](Corpus-Curation-Pipeline) — how that corpus was assembled and quality-checked
- [AGL Gene Structure And Cloning](AGL-Gene-Structure-And-Cloning)
- [AGL Genotype-Phenotype Correlation](AGL-Genotype-Phenotype-Correlation)
- [GSD-III Cardiomyopathy Prevalence And Progression](GSD-III-Cardiomyopathy-Prevalence-And-Progression)
- [GSD-III Hepatic Adenoma And HCC Risk](GSD-III-Hepatic-Adenoma-And-HCC-Risk)
- [High-Protein And Ketogenic Diets For GSD-III](High-Protein-And-Ketogenic-Diets-For-GSD-III)
- [GSD-III Genetic And Prenatal Testing](GSD-III-Genetic-And-Prenatal-Testing)
- [Gene Therapy For GSD-III](Gene-Therapy-For-GSD-III)
- [Reproductive Endocrinology In GSD-III](Reproductive-Endocrinology-In-GSD-III)
- [Research Groups And Cohorts](Research-Groups-And-Cohorts)
- [Fahiminiya 2014](Fahiminiya-2014-WES-Qatar-GSD9C-Misdiagnosis)
