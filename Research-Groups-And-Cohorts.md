---
type: entity
title: "Research Groups & Cohorts — GSD-III Literature"
description: "The recurring institutions, author groups, and population/founder-mutation cohorts that produced this corpus's GSD-III literature, identified from the corpus's own affiliation and authorship data."
up: "[[Publications-GSD-Corpus]]"
concept: "[[GSD-III]]"
tags: [research-groups, institutions, cohorts, population-genetics]
lifecycle: active
sources: ["raw sources/publications_gsd.json"]
updated: 2026-09-11
---

# Research Groups & Cohorts — GSD-III Literature

Who actually produces GSD-III research, and which patient populations recur across it — identified from the corpus's real Web of Science affiliation data and cross-referenced against the synthesis pages' population-genetics findings, not guessed from author names alone.

## Methodology

Web of Science-indexed records (312 of 811) carry a `raw_data.web_of_science.wos_json` affiliation block with each author's institution. A script pass counted preferred organization names per record and cross-referenced them against each record's first six authors. **Coverage caveat**: the 499 records indexed only by PubMed or Google Scholar carry no comparable affiliation field, so the institutional counts below undercount any group whose papers weren't Web-of-Science-indexed — cross-check the "Population / founder-mutation cohorts" section below for groups (e.g. the wider Tunisian and Chinese literature) visible in synthesis-page evidence but underrepresented in the WoS-only table.

## Institutional research groups (by WoS-indexed paper count)

| Group | Papers (WoS) | Years active | Key authors | What they work on |
|---|---|---|---|---|
| **Duke University** | 41 | 1980–2022 | Chen YT, Kishnani P, Shen J, Coleman R, Liu, Austin S | The longest-running program in this corpus: Y.T. Chen's original protein-biochemistry/genetics group (see [Wolf 1992](Wolf-1992-GSDIII-Biochemical-Myopathy-Cardiomyopathy)), succeeded by Priya Kishnani's clinical/natural-history/gene-therapy program (see [Weinstein 2008](Weinstein-2008-Liver-Transplantation-GSD)) |
| **APHP Paris hospital network** (Bicêtre / Antoine-Béclère) | 27 | 1991–2026 | Laforêt P, Labrune P, Petit F, Hogrel JY | French national reference center for glycogen storage diseases — muscle/cardiac natural history, cornstarch and dietary trials |
| **Groningen–Naples network** | 17 | 1997–2025 | Derks T, Smit GPA, Rossi A, Melis D, Parenti G | Dutch–Italian collaboration — natural history, ketogenic/Modifast dietary management |
| **Toranomon Hospital, Japan** | 14 | 1998–2015 | Murase T, Okubo M, Shin YS, Aoyama Y, Horinishi A | Japanese AGL mutation-spectrum discovery group |
| **UCL London** | 12 | 1994–2016 | Lee P, Leonard J, Hindmarsh P | Pediatric metabolic medicine, endocrine/reproductive complications (see [Hindmarsh 1995](Hindmarsh-1995-Polycystic-Ovaries-Hepatic-GSD)) |
| **Florida** (Weinstein/Zori) | 8 | 2008–2024 | Weinstein D, Zori R | Dietary management and transplant; collaborates with the Groningen group (shared authors Smit/Sentner) |
| **Ben-Gurion University / Soroka**, Israel | 7 | 1983–2014 | Moses S, Hershkovitz E, Bashan N | North African Jewish population genetics — see the founder-mutation cohort below |
| **Cairo University**, Egypt | 6 | 2004–2025 | El-Karaksy H, Mogahed E, Kotb M | Egyptian pediatric hepatology |
| **Tunis** (Institut Pasteur Tunis / Université Tunis-El-Manar) | 5 (WoS-indexed; more via PubMed-only records) | 2012–2019 | Abdelhak S, Azzouz H, Ben Dridi MF, Ben Chehida A | Two distinct regional AGL founder mutations — see below |

## Population / founder-mutation cohorts

Drawn from [AGL Mutation Spectrum And Genotype Phenotype Correlation](AGL-Mutation-Spectrum-And-Genotype-Phenotype-Correlation)'s founder-population section — several of these overlap the institutional groups above, several don't (the underlying patient population and the research group studying it aren't always the same thing).

- **Faroese** — R408X founder mutation, prevalence ~1:3100–3600, homozygous in every studied case on the same haplotype ([Simonsen 2001](AGL-Mutation-Spectrum-And-Genotype-Phenotype-Correlation), Cohn 1975, Joensen 2006)
- **North African Jewish** — 4455delT founder mutation ([Lerner 1997](Lerner-1997-AGL-4455delT-North-African-Jewish), Zeharia 2014) — the patient population behind the Ben-Gurion/Soroka group above
- **Inuit (Nunavik)** — c.4456delT founder mutation, prevalence ~1:2500 — among the highest reported worldwide, ahead of the Faroese estimate (Rodd 2005, Polychronakos 2015)
- **Turkish** — not one founder but at least two regional allele sets: p.W1327X concentrated in Eastern Turkey (Gokcay 2009) vs. a distinct Western Turkey mutation set (Ucar 2015); exon 31 is the most frequently mutated exon nationally (Artan 2012)
- **Tunisian** — at least two distinct regional founder mutations: W1327X (Ben Dridi 2012/2016, 9/26 and 16/26 patients respectively, concentrated in the Mahdia region) and c.3216_3217delGA (Bouguila 2012) — the same W1327X mutation Gokcay 2009 found as a Turkish founder allele, recurring independently in Tunisia
- **Chinese** — no single founder; the c.1735+1G>T splice variant recurs independently across at least five unrelated Chinese cohorts (Lu 2016, Song 2017, Zhang 2018, Xie 2021), consistent with recurrent mutation rather than one ancestral spread event

## Reading this alongside the synthesis pages

This page answers "who studied this and in what population" as a cross-cutting lens; the 8 synthesis pages answer "what did they find" thematically. A given paper (e.g. [Lerner 1997](Lerner-1997-AGL-4455delT-North-African-Jewish)) is cited on both — here for the population it studied, there for the mutation-spectrum finding it contributes.

## See also

- [Publications GSD Corpus](Publications-GSD-Corpus)
- [AGL Mutation Spectrum And Genotype Phenotype Correlation](AGL-Mutation-Spectrum-And-Genotype-Phenotype-Correlation) — the source of the founder-mutation findings summarized above
- [GSD-III](GSD-III)
- [Home](Home_GSD-III)
