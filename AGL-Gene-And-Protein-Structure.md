---
type: synthesis
up: "[[Publications-GSD-Corpus]]"
concept: "[[GSD-III]]"
tags: [AGL, molecular-biology, synthesis]
---

# AGL Gene And Protein Structure

Three papers in this wiki's pilot batch jointly establish AGL's molecular identity, from cDNA to full genomic organization, and its tissue-specific expression mechanism.

## The converging picture

- **[Enghild 1992](Enghild-1992-AGL-cDNA-Cloning)** cloned the human muscle AGL cDNA: a 4,545 bp coding region, a 172,614 Da predicted protein (matching the ~165,000 Da purified protein), and 88% sequence identity to porcine debrancher.
- **[Dawson 1996](Dawson-1996-AGL-Gene-Structure)** then characterized the full genomic gene: 85 kb, 35 exons, 7.0 kb mRNA, with **6 isoforms** and **2 distinct promoters** — one active in liver, muscle, and ovary cell lines (the widely-expressed isoform 1), one active only in muscle (the muscle-specific isoforms).
- **[Bao 1996](Bao-1996-AGL-Exon3-Mutations-GSDIIIb)** independently found that exon-3 mutations specifically associate with the GSD-IIIb subtype (liver-only enzyme loss, muscle activity retained) — consistent with Dawson's finding of tissue-specific promoters/isoforms, since a mutation affecting one isoform-generating region of the gene could plausibly spare the muscle-specific transcripts.

Taken together: AGL is a single gene producing multiple tissue-targeted isoforms via two promoters, and this structural fact is the most plausible molecular explanation for why some AGL mutations (IIIb) spare muscle while others (IIIa) do not — though note that none of these three papers directly test that causal link in the same patients; the fit is convergent, not proven end-to-end within this pilot batch.

## What is not yet established (open, not glossed over)

No paper in this pilot batch demonstrates, in the same cohort, that a specific exon-3 mutation actually disrupts the muscle-specific promoter/isoform Dawson describes. The structural (Dawson) and genotype (Bao) findings are complementary and consistent, not causally verified together.

## Additional evidence from the wider corpus

Beyond the three pilot papers, four more corpus papers extend this picture (cited by author/year/DOI since none has its own wiki page — see [Corpus Curation Pipeline](Corpus-Curation-Pipeline) for this wiki's citation-scaling approach):

- **Illingworth 1961** (*American Journal of Clinical Nutrition*, PMID none recorded): the earliest paper in this wiki's corpus, reporting the original enzymatic characterization across 89 glycogenosis cases — type III specifically identified as a debranching-enzyme (amylo-1,6-glucosidase) deficiency, distinct from type I (glucose-6-phosphatase) and type V (muscle phosphorylase).
- **He, Brown & Ding 1987** (*American Journal of Human Genetics*, PMID 2961257): purified debranching enzyme from porcine muscle (238-fold purification, 160 kDa band) and raised an antiserum against it; the antiserum detected no cross-reactive material in liver or muscle from GSD-III patients (vs. clear detection in GSD-I/II/IX patients), establishing — before cDNA cloning existed — that GSD-III is caused by absence of the debrancher protein itself, not merely reduced activity of a present protein.
- **Dawson, Bao & Yang 1997** (*Gene*, [doi:10.1016/s0378-1119(97)00291-6](https://doi.org/10.1016/s0378-1119(97)00291-6), PMID 9332391): the liver-cDNA companion to [Dawson 1996](Dawson-1996-AGL-Gene-Structure)'s genomic paper — isolated liver AGL mRNA (isoform 1, the same predominant isoform expressed in muscle) and confirmed liver/kidney/lymphoblastoid cells express isoform 1 only, while muscle and heart additionally express muscle-specific isoforms 2–4 — direct molecular confirmation of the tissue-specific-isoform structure Dawson 1996 proposed from genomic organization alone.
- **Feng, Yin & Zhai 2016** (*Nature Communications*, [doi:10.1038/ncomms11229](https://doi.org/10.1038/ncomms11229), PMID 27088557): solved the crystal structure of glycogen debranching enzyme (using a fungal ortholog) in complex with oligosaccharides, identifying distinct catalytic domains for GDE's two sequential reactions and using structure-guided mutagenesis to interpret disease-causing mutations at the atomic level — the only atomic-resolution structural paper in this wiki's corpus, dated two decades after the cDNA/genomic-era papers above.

## Protein turnover and autophagy (a related sub-cluster, not folded into "structure" proper)

Four papers in this corpus concern how AGL protein and glycogen itself are degraded, rather than the gene/protein's static structure — related to this page's subject but kept distinct since they evidence turnover/regulation, not structure:

- **Brown, Waindle & Brown 1978** (*Journal of Biological Chemistry*, PMID 353046): cultured GSD-III skin fibroblasts still slowly degrade glycogen via a lysosomal alpha-glucosidase pathway distinct from the deficient debranching route — at roughly 1% of that enzyme's maximum in-vitro rate — suggesting autophagic/lysosomal clearance as a minor residual pathway.
- **[Cheng 2007](Cheng-2007-AGL-Ubiquitination-Cori-Lafora)**: the G1448R AGL variant is unstable and heavily ubiquitinated; the Lafora-disease E3 ligase Malin promotes AGL ubiquitination, mechanistically linking Cori and Lafora disease.
- **Cheng, Saltiel & Omichi 2009** (*Human Molecular Genetics*, [doi:10.1093/hmg/ddp128](https://doi.org/10.1093/hmg/ddp128), PMID 19299494), cited in more depth on [AGL Mutation Spectrum And Genotype Phenotype Correlation](AGL-Mutation-Spectrum-And-Genotype-Phenotype-Correlation): studying the *same* G1448R variant as Cheng 2007 plus three other missense mutations, found carbohydrate-binding-domain mutations (G1448R, Y1445ins) are the most severe, abolishing all enzymatic activity and enhancing proteasomal degradation — a direct follow-up connecting a specific mutation to both the enzymatic and turnover findings.
- **Madelaine, Cagin & Lefeuvre 2019** (*Acta Neuropathologica Communications*, [doi:10.1186/s40478-019-0815-2](https://doi.org/10.1186/s40478-019-0815-2), PMID 31661040): a 30-biopsy international study found a **stereotyped vacuolar myopathy** in GSD-III muscle with signs of enhanced autophagy (decreased SQSTM1/p62, increased lipidated LC3-II), replicated in the GSD-III mouse model — the most direct evidence yet that autophagy is not just a minor residual pathway (as Brown 1978 characterized it) but an actively dysregulated process in diseased muscle, decades after Brown's original observation.

This turnover/autophagy sub-cluster spans 1978–2019 and, read together, suggests glycogen clearance in AGL-deficient tissue increasingly relies on (and stresses) the autophagy-lysosome system as the debranching route is lost — though no single paper here directly connects Brown 1978's biochemical rate measurement to Madelaine 2019's morphological autophagy markers in the same tissue. **Farah, Yen & Koeberl 2020** (*Molecular Genetics and Metabolism*, [doi:10.1016/j.ymgme.2019.11.005](https://doi.org/10.1016/j.ymgme.2019.11.005), PMID 31787497), a review connecting autophagy to glycogen storage disorders broadly (naming Cori disease specifically among them), corroborates that this autophagy connection is recognized as a cross-cutting theme in the field, not an isolated observation specific to Madelaine 2019.

Two more historical case reports round out the earliest characterization era: **Brombacher & Huijing 1964** (*Acta Medica Scandinavica*, [doi:10.1111/j.0954-6820.1964.tb00934.x](https://doi.org/10.1111/j.0954-6820.1964.tb00934.x), PMID 14208919) described one of the earliest well-characterized adult GSD-III cases (alongside a GSD-I case for comparison), and **Tokatli, Ozand & Amiri 1967** (*Journal of Pediatrics*, [doi:10.1016/s0022-3476(67)80077-5](https://doi.org/10.1016/s0022-3476(67)80077-5), PMID 4291476) reported an unusual case combining *both* a liver glucose-6-phosphatase defect and a muscle debranching-enzyme (amylo-1,6-glucosidase) deficiency in the same patient — a combined-defect presentation this wiki has not seen replicated elsewhere in the corpus, and which does not fit cleanly into the standard GSD-I/GSD-III classification.

## Further historical and structural characterization

- **Field & Williams 1968** (*Journal of Pediatrics*, [doi:10.1016/s0022-3476(68)80311-7](https://doi.org/10.1016/s0022-3476(68)80311-7), PMID 5236009): an early genetic study of one GSD-III family found tissue-variable enzyme expression even in the heterozygous (carrier) state across three generations, consistent with simple Mendelian recessive inheritance — an early confirmation of the inheritance pattern later molecular work assumed throughout this cluster.
- **Kumlien, Lundblad & Nilsson 1989** (*Archives of Biochemistry and Biophysics*, [doi:10.1016/0003-9861(89)90152-5](https://doi.org/10.1016/0003-9861(89)90152-5), PMID 2919890): fully characterized the structure of three urinary "limit dextrin" oligosaccharides from GSD-II and GSD-III patients (α1-4 and α1-6 linkages, up to a heptasaccharide) — a direct chemical description of the pathological substrate ("limit dextrin") that all the enzyme-deficiency papers in this wiki reference by name but rarely characterize structurally.
- **Elpeleg 1999** (*Journal of Pediatric Endocrinology and Metabolism*, [doi:10.1515/jpem.1999.12.3.363](https://doi.org/10.1515/jpem.1999.12.3.363), PMID 10821216), a broad review of glycogen-metabolism-disorder molecular pathology, credits cDNA isolation and genomic mapping (the approach [Enghild 1992](Enghild-1992-AGL-cDNA-Cloning) and [Dawson 1996](Dawson-1996-AGL-Gene-Structure) took) with enabling both outcome prediction and genetic counseling for these families — a contemporary assessment of why the structural work on this page mattered clinically, not just academically.
- **Mishra & Kakhlon 2024** (*Biomolecules*, [doi:10.3390/biom14091096](https://doi.org/10.3390/biom14091096), PMID 39334863), a review of mitochondrial dysfunction across glycogen storage disorders, states that GSD-III's glycogen accumulation disrupts mitochondrial dynamics and biogenesis via effects on muscle fiber integrity — connecting this page's autophagy/turnover sub-cluster (Brown 1978, Cheng 2007/2009, Madelaine 2019) to a broader mitochondrial-dysfunction framing also touched on by [Hannibal 2020](Systemic-And-Endocrine-Complications-Of-GSDIII) on [Systemic And Endocrine Complications Of GSD-III](Systemic-And-Endocrine-Complications-Of-GSDIII), though Hannibal 2020 itself found mitochondrial content/morphology comparable to controls in cultured fibroblasts — a scope difference (cultured cells vs. intact muscle tissue) this wiki notes rather than resolves.

## A cross-species comparison, one more historical case, and AGL's function beyond glycogen metabolism

- **Chowdhary, Mata & Giulotto 2007** (*Gene*, [doi:10.1016/j.gene.2007.07.034](https://doi.org/10.1016/j.gene.2007.07.034), PMID 17905541): characterized the equine (horse) AGL gene — 69 kb, 35 exons (matching the human gene's exon count from [Dawson 1996](Dawson-1996-AGL-Gene-Structure)), with 5 tissue-dependent splicing variants encoding 2 protein isoforms, and a new alternative-splicing variant not previously described in humans. Explicitly framed around understanding Cori-Forbes disease, this cross-species comparison shows the tissue-specific alternative-splicing mechanism this page documents in humans is evolutionarily conserved, not a human-specific quirk.
- **Chibisov, Popova & Rosenfeld 1976** (*Clinica Chimica Acta*, [doi:10.1016/0009-8981(76)90250-3](https://doi.org/10.1016/0009-8981(76)90250-3), PMID 1061645): an early 5-patient case series confirming complete absence of liver amylo-1,6-glucosidase activity as the defining biochemical lesion, with some patients also showing secondary declines in phosphorylase or glucose-6-phosphatase activity — an early observation that GSD-III's biochemical picture is not always a clean, isolated single-enzyme defect.
- **Weinhaus & Guin 2017** (*Biomedical Reports*, [doi:10.3892/br.2017.907](https://doi.org/10.3892/br.2017.907), PMID 28584628): found AGL loss drives aggressive bladder cancer growth **independent of its glycogen-metabolism enzymatic function** — a "moonlighting" role for the same gene that causes GSD-III when lost germline, discovered in a completely different disease context (somatic bladder cancer). This is a genuinely distinct research thread from every clinical GSD-III paper in this wiki — included here because it is relevant background on AGL's biology beyond the debranching reaction, not because it says anything about GSD-III patients' cancer risk.

## Where this intersects with the project

This is the molecular-mechanism substrate for [Cardiac And Muscle Involvement In GSD-III](Cardiac-And-Muscle-Involvement-In-GSDIII) (why IIIb spares muscle) and for [AGL Mutation Spectrum And Genotype Phenotype Correlation](AGL-Mutation-Spectrum-And-Genotype-Phenotype-Correlation) (why genotype maps, imperfectly, to subtype).

## See also

- [Enghild 1992](Enghild-1992-AGL-cDNA-Cloning)
- [Dawson 1996](Dawson-1996-AGL-Gene-Structure)
- [Bao 1996](Bao-1996-AGL-Exon3-Mutations-GSDIIIb)
- [Cheng 2007](Cheng-2007-AGL-Ubiquitination-Cori-Lafora) — related, protein-regulation level
- [GSD-III](GSD-III)
- [Publications GSD Corpus](Publications-GSD-Corpus)
