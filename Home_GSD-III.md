---
type: index
title: "GSD-III Wiki Home"
description: "Human-facing entry point and navigation for the GSD-III project wiki."
lifecycle: active
updated: 2026-09-11
---

# GSD-III

An LLM-maintained knowledge base on Glycogen Storage Disease Type III (Cori/Forbes disease, `MONDO:0009291`), built from a triangulated 811-record literature corpus.

## Navigation

- **[Index](index_GSD-III)** — full catalog of every page
- **[Log](log_GSD-III)** — chronological record of wiki updates
- **[SCHEMA](SCHEMA_GSD-III)** — page conventions, if you're editing rather than reading

## Where do I go for what?

| I want to know... | Go to |
|---|---|
| What GSD-III *is* — subtypes, ontology ID, one-paragraph definition | [GSD-III](GSD-III) |
| **Why** patients get sick — gene, protein, mutation-to-phenotype logic | Mechanism, below |
| How it's diagnosed | [Diagnostic Approaches For GSD-III](Diagnostic-Approaches-For-GSDIII) |
| What complications to expect, and when | Clinical Complications, below |
| How it's treated, and what's in trials | Treatment & Experimental Therapy, below |
| Who did this research, and in what patient population | [Research Groups And Cohorts](Research-Groups-And-Cohorts) |
| Where a specific claim/number comes from | Click through to the synthesis page's inline citation (author, year, DOI/PMID) — this wiki does not give every paper its own page (see [Corpus Curation Pipeline](Corpus-Curation-Pipeline#citation-scaling-for-large-batches) for why), so citations are the paper-level trail, not a separate page per paper |
| How the underlying literature corpus was built/quality-checked | Corpus & Methodology, below |

## Categories

### Overview
- [GSD-III](GSD-III) — the disease entity page: subtypes, ontology binding (`MONDO:0009291`), and a one-paragraph clinical definition

### Mechanism
What's actually broken at the gene/protein/mutation level, and what genotype does (and doesn't) predict about clinical course.
- [AGL Gene And Protein Structure](AGL-Gene-And-Protein-Structure) — gene/cDNA/protein structure, tissue-specific expression, protein turnover
- [AGL Mutation Spectrum And Genotype Phenotype Correlation](AGL-Mutation-Spectrum-And-Genotype-Phenotype-Correlation) — genotype-phenotype correlation, recurrent/founder mutations, population surveys

### Diagnosis
- [Diagnostic Approaches For GSD-III](Diagnostic-Approaches-For-GSDIII) — the shift from tissue biopsy toward blood/genetic testing and urinary biomarkers

### Clinical Complications
What happens to patients over time, by organ system.
- [Cardiac And Muscle Involvement In GSD-III](Cardiac-And-Muscle-Involvement-In-GSDIII) — cardiomyopathy/myopathy by subtype
- [Hepatic Adenoma And HCC Risk In GSD-III](Hepatic-Adenoma-And-HCC-Risk-In-GSDIII) — liver cancer risk and its evolution with follow-up time
- [Systemic And Endocrine Complications Of GSD-III](Systemic-And-Endocrine-Complications-Of-GSDIII) — reproductive endocrinology, bone density, renal, growth, diabetes

### Treatment & Experimental Therapy
- [Dietary And Nutritional Management Of GSD-III](Dietary-And-Nutritional-Management-Of-GSDIII) — carbohydrate-centric vs. higher-protein/ketogenic approaches, incl. the cluster's randomized trials
- [Animal Models And Experimental Therapies For GSD-III](Animal-Models-And-Experimental-Therapies-For-GSDIII) — mouse/canine/hiPSC models and non-dietary experimental therapies (gene therapy, enzyme replacement)

### Research Groups & Cohorts
- [Research Groups And Cohorts](Research-Groups-And-Cohorts) — the institutions, author groups, and founder-mutation population cohorts this literature actually comes from (Duke, APHP Paris, Groningen-Naples, Toranomon, Tunis, and others — identified from the corpus's own affiliation data, not guessed)

### Corpus & Methodology
- [Publications GSD Corpus](Publications-GSD-Corpus) — the 811-record bibliographic corpus (composition, source triangulation, coverage stats)
- [Corpus Curation Pipeline](Corpus-Curation-Pipeline) — triangulation methodology, quality-control flags, and the corpus-quality cases (recall imprecision, misdiagnosis, duplicates) this wiki decided not to treat as evidence

### Reference
- [SCHEMA](SCHEMA_GSD-III) — wiki conventions, frontmatter, and maintenance operations
- [Edge-Types](Edge-Types) — the typed-edge vocabulary for frontmatter and inline annotations

## Getting Started

Ask your LLM to ingest key project documents:

> "Read the README and any key docs, then build out the wiki with concept pages, entity pages, and cross-references."

See [SCHEMA](SCHEMA_GSD-III) for wiki conventions and maintenance workflows.
