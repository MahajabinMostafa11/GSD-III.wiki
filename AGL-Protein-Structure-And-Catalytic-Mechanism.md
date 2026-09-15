---
type: concept
title: "AGL Protein Structure And Catalytic Mechanism"
description: "AGL's two catalytic activities (transferase, glucosidase) map to different sites on the same polypeptide; recent cryo-EM work explains how disease mutations disrupt them."
up: "[[GSD-III]]"
concept: "[[GSD-III]]"
supports: ["[[AGL-Genotype-Phenotype-Correlation]]"]
tags: [AGL, protein-structure, catalytic-mechanism]
evidence: C
hub: true
lifecycle: stable
sources: ["raw sources/publications_gsd.json"]
updated: 2026-09-14
---

# AGL Protein Structure And Catalytic Mechanism

AGL performs two sequential reactions — 4-alpha-glucanotransferase and glucosidase activity — at structurally independent sites on the same polypeptide, a foundational fact that later explains why specific disease mutations can selectively impair one activity while sparing the other.

## The catalytic-site mapping

**Nakayama, Tabata & Yamamoto 2001** (*Journal of Biological Chemistry*), using site-directed mutagenesis on yeast GDE, identified the specific catalytic residues for each activity — Asp-535, Glu-564, and Asp-670 for transferase activity; Asp-1086 and Asp-1147 for glucosidase activity. This is the foundational discovery underlying every later disease-mutation-to-enzyme-activity correlation in this corpus: [R1147G](Mutation-R1147G)'s isolated glucosidase deficiency and [L620P](Mutation-L620P)'s isolated transferase deficiency make mechanistic sense precisely because this paper first mapped which residues belong to which activity.

## Substrate-specificity refinements

A single Osaka research group (Yamamoto, Ikeda, Uno) progressively refined the model of how GDE's activities process its substrate:

- **Yamamoto, Watanabe & Makino 2009** (*Journal of Biochemistry*) established the fluorogenic-dextrin methodology this lineage builds on.
- **Ikeda, Makino & Matsubara 2023** (*Glycoconjugate Journal*) found the *prevailing* model of how GDE's two activities sequentially process the phosphorylase-limit branch is incomplete — a genuine revision to the field's basic biochemical model, not merely a new measurement tool.
- **[Uno, Matsubara & Makino 2024](Uno-2024-Essential-Dextrin-Donor-Substrate-Structure)** (*Journal of Biochemistry*, [doi:10.1093/jb/mvae030](https://doi.org/10.1093/jb/mvae030), PMID 38498909) precisely defined the donor-substrate structure required for GDE's transferase activity — maximal toward donor structures containing the G4-(G4)G recognition motif — and found the disproportionation activity traditionally used to classify GSD-III-causing mutations is actually an "abnormal" side activity unrepresentative of the enzyme's true physiological substrate specificity: with activity toward the optimal donor structure set as unity, activity toward the simple maltooligosaccharides used in the traditional assay was less than 0.001, a roughly **thousand-fold** difference — a direct methodological caution for interpreting historical mutation-classification studies that used the traditional assay.

## Structural biology: from fungal crystal to human cryo-EM

- **[Feng, Yin & Zhai 2016](Feng-2016-AGL-Crystal-Structure)** (*Nature Communications*, [doi:10.1038/ncomms11229](https://doi.org/10.1038/ncomms11229), PMID 27088557) solved the crystal structure of GDE using a fungal ortholog (the human enzyme resisted crystallization), identifying distinct catalytic domains and using structure-guided mutagenesis to interpret disease mutations at the atomic level. The structure also revealed additional glycogen-contact sites beyond the two active sites themselves — a distinct structural feature the authors' biochemical experiments indicate mediates the enzyme's recruitment to glycogen and regulates its activity, separate from catalysis per se.
- **[Chen, Chen & Guan 2025](Chen-2025-Human-GDE-Cryo-EM-Structure)** (*Nature Communications*, [doi:10.1038/s41467-025-61077-6](https://doi.org/10.1038/s41467-025-61077-6), PMID 40593796) solved the first cryo-EM structure of the actual human enzyme (3.23 Å). Correlating structure with the activity of disease variants, the authors found GSD-III mutations act through multiple distinct mechanisms: reduced catalytic activity, disrupted glycogen-binding regions, and loss of overall structural integrity — a mechanistic taxonomy of *how* mutations cause disease, superseding the fungal-ortholog inferences with direct human-protein data.

## Non-canonical, non-metabolic roles

- **[Weinhaus & Guin 2017](Weinhaus-2017-AGL-Bladder-Cancer-Screen)** (*Biomedical Reports*) found AGL loss drives aggressive bladder cancer growth independent of its glycogen-metabolism function — a "moonlighting" role discovered in a somatic-cancer context, unrelated to GSD-III patients' own risk. Metabolomic/transcriptomic follow-up implicated increased glucose metabolism, SHMT2-driven glycine synthesis, and HAS2-driven hyaluronic acid synthesis as candidate contributors to the aggressive phenotype, though the detailed mechanism remains under investigation.
- **[Moggio et al. 2019](Moggio-2019-Agl-Knockout-Bladder-Carcinogenesis)** (*Carcinogenesis*), from the same group behind this wiki's mouse models, confirmed this in vivo: both germline and urothelium-specific conditional Agl-knockout mice (the latter isolating the effect to urothelial AGL loss specifically) exposed to a bladder carcinogen developed cancer at higher rates than controls, with a 19-gene "Agl loss" expression signature validated in independent human datasets. This remains a separate research question from GSD-III patients' own cancer risk, which this corpus does not directly address.

## Where this intersects with the project

The catalytic-site mapping here is the mechanistic basis for [Mutation R1147G](Mutation-R1147G) and [Mutation L620P](Mutation-L620P)'s selective enzyme-activity effects, discussed on [AGL Genotype-Phenotype Correlation](AGL-Genotype-Phenotype-Correlation).

## See also

- [AGL Protein Turnover And Autophagy](AGL-Protein-Turnover-And-Autophagy)
- [AGL Gene Structure And Cloning](AGL-Gene-Structure-And-Cloning)
- [Mutation R1147G](Mutation-R1147G)
- [Mutation L620P](Mutation-L620P)
- [AGL Genotype-Phenotype Correlation](AGL-Genotype-Phenotype-Correlation)
- [GSD-III](GSD-III)
