---
type: entity
up: "[[Home_GSD-III]]"
ontology_id: MONDO:0009291
ontology_label: glycogen storage disease III
tags: [disease, metabolic-disorder, glycogen-storage-disease]
hub: true
---

# GSD-III

Glycogen Storage Disease Type III (GSD-III), also known as Cori disease or Forbes disease, is an autosomal recessive deficiency of the glycogen debranching enzyme (AGL) spanning clinical subtypes IIIa, IIIb, IIIc, and IIId, with liver, cardiac, and skeletal muscle involvement.

## Ontology binding

`MONDO:0009291` ("glycogen storage disease III"), verified via `scripts/kg/lookup-ontology-term.py lookup --prefix mondo --query "glycogen storage disease III" --exact`. No `ontology_xrefs` recorded — the lookup script's OLS adapter does not surface cross-references, so none are fabricated here.

**Subtype caution**: IIIa/IIIb/IIIc/IIId do not have their own MONDO terms. An exact lookup for `"glycogen storage disease IIIa"` returned no result, and a fuzzy fallback returned only an unrelated canine term (`MONDO:1010717`, "glycogen storage disease, AGL-related, dog"). Exact lookups for the synonyms `"Cori disease"` and `"Forbes disease"` also returned nothing. Subtypes are distinguished clinically and by which tissues (liver-only in IIIb vs. liver+muscle in IIIa) are affected, not by separate ontology identifiers — the parent `MONDO:0009291` binding covers all subtypes.

## In this wiki

The disease's literature base is tracked as the [Publications GSD Corpus](Publications-GSD-Corpus), a bibliographic corpus of 811 records assembled via the process described in [Corpus Curation Pipeline](Corpus-Curation-Pipeline). (The `concept` edge between the two pages is asserted on the corpus page, which is the literature page discussing this disease concept — see [Edge-Types](Edge-Types#concept) for the domain/range convention.)

This page is marked `hub: true`: every paper page in the corpus carries a `concept` edge pointing here, and this page is not expected to enumerate each one individually in return (that would duplicate the [Publications GSD Corpus](Publications-GSD-Corpus) paper listing and the Index). See the Index or the corpus page for the full paper catalog; this page links only to the synthesis pages and the corpus/pipeline pages directly.

## Findings from the literature (pilot batch)

A pilot batch of 13 corpus papers has been read in full and synthesized into four recurring-finding pages, each drawing on multiple independent papers rather than any single one:

- [AGL Gene And Protein Structure](AGL-Gene-And-Protein-Structure) — the gene's genomic organization and tissue-specific isoforms
- [AGL Mutation Spectrum And Genotype Phenotype Correlation](AGL-Mutation-Spectrum-And-Genotype-Phenotype-Correlation) — which genotype features do (and don't) predict clinical course
- [Cardiac And Muscle Involvement In GSD-III](Cardiac-And-Muscle-Involvement-In-GSDIII) — cardiomyopathy/myopathy risk by subtype
- [Hepatic Adenoma And HCC Risk In GSD-III](Hepatic-Adenoma-And-HCC-Risk-In-GSDIII) — liver cancer risk, and how the evidence for it grew with follow-up time

## See also

- [Publications GSD Corpus](Publications-GSD-Corpus) — the literature corpus for this disease
- [Corpus Curation Pipeline](Corpus-Curation-Pipeline) — how that corpus was assembled and quality-checked
- [AGL Gene And Protein Structure](AGL-Gene-And-Protein-Structure)
- [AGL Mutation Spectrum And Genotype Phenotype Correlation](AGL-Mutation-Spectrum-And-Genotype-Phenotype-Correlation)
- [Cardiac And Muscle Involvement In GSD-III](Cardiac-And-Muscle-Involvement-In-GSDIII)
- [Hepatic Adenoma And HCC Risk In GSD-III](Hepatic-Adenoma-And-HCC-Risk-In-GSDIII)
