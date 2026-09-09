---
type: entity
up: "[[Home_GSD-III]]"
ontology_id: MONDO:0009291
ontology_label: glycogen storage disease III
tags: [disease, metabolic-disorder, glycogen-storage-disease]
---

# GSD-III

Glycogen Storage Disease Type III (GSD-III), also known as Cori disease or Forbes disease, is an autosomal recessive deficiency of the glycogen debranching enzyme (AGL) spanning clinical subtypes IIIa, IIIb, IIIc, and IIId, with liver, cardiac, and skeletal muscle involvement.

## Ontology binding

`MONDO:0009291` ("glycogen storage disease III"), verified via `scripts/kg/lookup-ontology-term.py lookup --prefix mondo --query "glycogen storage disease III" --exact`. No `ontology_xrefs` recorded — the lookup script's OLS adapter does not surface cross-references, so none are fabricated here.

**Subtype caution**: IIIa/IIIb/IIIc/IIId do not have their own MONDO terms. An exact lookup for `"glycogen storage disease IIIa"` returned no result, and a fuzzy fallback returned only an unrelated canine term (`MONDO:1010717`, "glycogen storage disease, AGL-related, dog"). Exact lookups for the synonyms `"Cori disease"` and `"Forbes disease"` also returned nothing. Subtypes are distinguished clinically and by which tissues (liver-only in IIIb vs. liver+muscle in IIIa) are affected, not by separate ontology identifiers — the parent `MONDO:0009291` binding covers all subtypes.

## In this wiki

The disease's literature base is tracked as the [Publications GSD Corpus](Publications-GSD-Corpus) ([*concept*](Edge-Types#concept)), a bibliographic corpus of 811 records assembled via the process described in [Corpus Curation Pipeline](Corpus-Curation-Pipeline).

## See also

- [Publications GSD Corpus](Publications-GSD-Corpus) — the literature corpus for this disease
- [Corpus Curation Pipeline](Corpus-Curation-Pipeline) — how that corpus was assembled and quality-checked
