---
type: entity
title: "Research Groups & Cohorts — GSD-III Literature"
description: "Index of the institution and founder-mutation-cohort entity pages identifying who produces GSD-III research and in what populations."
up: "[[Publications-GSD-Corpus]]"
concept: "[[GSD-III]]"
tags: [research-groups, institutions, cohorts, population-genetics]
lifecycle: active
sources: ["raw sources/publications_gsd.json"]
updated: 2026-09-11
---

# Research Groups & Cohorts — GSD-III Literature

Who actually produces GSD-III research, and which patient populations recur across it — identified from the corpus's real Web of Science affiliation data, not guessed from author names alone. This page indexes the individual institution and cohort entity pages; each carries its own detail.

## Methodology

Web of Science-indexed records (312 of 811) carry a `raw_data.web_of_science.wos_json` affiliation block with each author's institution. A script pass counted preferred organization names per record and cross-referenced them against each record's first six authors. **Coverage caveat**: the 499 records indexed only by PubMed or Google Scholar carry no comparable affiliation field, so the institutional counts undercount any group whose papers weren't Web-of-Science-indexed — cross-check the cohort pages below for groups (e.g. the wider Tunisian and Chinese literature) visible in mutation/cohort evidence but underrepresented in the WoS-only institution counts.

## Institutional research groups (by WoS-indexed paper count)

- [Duke University](Research-Group-Duke-University) — 41 papers, 1980–2022 — Chen, Kishnani, Shen, Coleman
- [APHP Paris](Research-Group-APHP-Paris) — 27 papers, 1991–2026 — Laforêt, Labrune, Petit, Hogrel
- [Groningen-Naples Network](Research-Group-Groningen-Naples) — 17 papers, 1997–2025 — Derks, Smit, Rossi, Parenti, Melis
- [Toranomon Hospital, Japan](Research-Group-Toranomon-Japan) — 14 papers, 1998–2015 — Murase, Okubo, Shin, Aoyama, Horinishi
- [UCL London](Research-Group-UCL-London) — 12 papers, 1994–2016 — Lee, Leonard, Hindmarsh
- [Florida](Research-Group-Florida) — 8 papers, 2008–2024 — Weinstein, Zori
- [Ben-Gurion University / Soroka](Research-Group-Ben-Gurion-Soroka) — 7 papers, 1983–2014 — Moses, Hershkovitz, Bashan
- [Cairo University](Research-Group-Cairo-University) — 6 papers, 2004–2025 — El-Karaksy, Mogahed, Kotb
- [Tunis](Research-Group-Tunis) — 5 WoS-indexed (more via PubMed-only records), 2012–2019 — Abdelhak, Azzouz, Ben Dridi, Ben Chehida

## Population / founder-mutation cohorts

- [Faroe Islands](Founder-Mutation-Cohort-Faroe-Islands) — R408X founder mutation, prevalence ~1:3100–3600
- [North African Jewish](Founder-Mutation-Cohort-North-African-Jewish) — 4455delT founder mutation
- [Inuit (Nunavik)](Founder-Mutation-Cohort-Inuit-Nunavik) — c.4456delT founder mutation, prevalence ~1:2500, among the highest reported worldwide
- [Turkey](Founder-Mutation-Cohort-Turkey) — two regionally distinct allele sets (Eastern W1327X vs. Western)
- [Tunisia](Founder-Mutation-Cohort-Tunisia) — two distinct regional founder mutations (W1327X, c.3216_3217delGA)

No dedicated Chinese cohort page exists: unlike the populations above, the Chinese literature shows no single founder mutation — the c.1735+1G>T splice variant recurs independently across at least five unrelated cohorts instead (see [Mutation c1735plus1GT](Mutation-c1735plus1GT)).

## Reading this alongside the entity/concept pages

This page and its children answer "who studied this and in what population." The mutation entity pages (e.g. [Mutation W1327X](Mutation-W1327X)) answer "what is it, molecularly." The concept pages (e.g. [AGL Genotype-Phenotype Correlation](AGL-Genotype-Phenotype-Correlation)) answer "what did they find." A given paper is typically cited from more than one of these, each for the angle relevant to that page.

## See also
- [Kotb 2004 — First Report of Subclinical Polyneuropathy Detectable by EMG in Liver Glycogenoses](Kotb-2004-Liver-Glycogenoses-Are-They-Possible)
- [AGL Mutation Surveys By Region](AGL-Mutation-Surveys-By-Region)
- [AGL Recurrent Mutations](AGL-Recurrent-Mutations)
- [Publications GSD Corpus](Publications-GSD-Corpus)
- [AGL Genotype-Phenotype Correlation](AGL-Genotype-Phenotype-Correlation)
- [GSD-III](GSD-III)
- [Home](Home_GSD-III)
