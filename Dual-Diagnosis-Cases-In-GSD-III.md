---
type: concept
title: "Dual-Diagnosis Cases In GSD-III"
description: "Documented cases of GSD-III co-occurring with a second, genetically independent condition -- both coincidental comorbidities and genuine double heterozygosity."
up: "[[AGL-Genotype-Phenotype-Correlation]]"
concept: "[[GSD-III]]"
tags: [AGL, dual-diagnosis, comorbidity]
evidence: D
lifecycle: stable
sources: ["raw sources/publications_gsd.json"]
updated: 2026-09-11
---

# Dual-Diagnosis Cases In GSD-III

Several documented cases combine GSD-III with a second, genetically independent condition — some coincidental comorbidities, one a genuine double heterozygosity for two distinct glycogen storage diseases.

## Coincidental comorbidities

- **Boesel, Wright & Tsao 1994** (*Journal of Child Neurology*): a hypotonic infant with **complete deficiency of both acid maltase (the GSD-II enzyme, `MONDO:0009290`) and debrancher enzyme (the GSD-III enzyme) simultaneously**, dying in early infancy — a dual-*enzyme-deficiency* case, distinct from the dual-*diagnosis* cases below since both enzyme systems are biochemically deficient in one patient rather than two separate diseases merely co-occurring.
- **Oguro, Kurokawa & Kaji 2002** (*Journal of Medical Genetics*): Costello syndrome (`MONDO:0009026`) co-occurring with GSD-III — this record's abstract is truncated before detailing whether the two conditions are mechanistically related or coincidental.
- **Vahabi, Nilipour & Hosseini 2024**: a 5-year-old presenting with edema/ascites/jaundice initially suggesting celiac disease (`MONDO:0005130`) on histology, but liver biopsy and genetic testing confirmed co-occurring GSD-III; a gluten-free diet resolved the ascites and improved hepatic function.

## Genuine double heterozygosity for two GSDs

**Quackenbush, Garibaldi & Buryk 2018** (*Journal of Pediatric Endocrinology & Metabolism*): two children with **double heterozygosity for GSD types Ia and III** (`MONDO:0002413`, parent GSD-I term — MONDO has no separate term for the Ia subtype specifically, one novel mutation in each patient), presenting atypically late (ages 3.5 and 5) with short stature rather than classic infantile hypoglycemia — both resolved with nocturnal cornstarch. Here both conditions are genuinely glycogen storage diseases rather than an unrelated comorbidity, unlike the Oguro 2002 case above.

MONDO IDs on this page verified via `scripts/kg/lookup-ontology-term.py lookup --prefix mondo --query "<term>" --exact` (GSD-II bound via a fuzzy fallback since "Pompe disease" itself returns no exact MONDO match — the parent term is the closest verified fit), never hand-typed.

## See also

- [GSD-III Differential Diagnosis Pitfalls](GSD-III-Differential-Diagnosis-Pitfalls)
- [Uniparental Isodisomy In GSD-III](Uniparental-Isodisomy-In-GSD-III)
- [AGL Genotype-Phenotype Correlation](AGL-Genotype-Phenotype-Correlation)
- [GSD-III](GSD-III)
