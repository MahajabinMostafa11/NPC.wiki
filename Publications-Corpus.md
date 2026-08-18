---
type: source-summary
up: "[[Home_NPC]]"
tags: [corpus, literature-review, bibliometrics]
created: "2026-08-17"
timestamp: "2026-08-18T01:51:21Z"
---

# Publications Corpus

Summary of `raw sources/publications_npc.json`, the literature corpus this wiki's NPC pages are grounded in.

## Contents

- **2,460 publication records**, each with title, authors, abstract, journal, DOI, PubMed/Web of Science/Google Scholar ids, citation count (`times_cited`), keywords, document types, a `diseases` tag list, and a `claude_enrichment` block (LLM-assessed venue type, publication type, peer-review evidence).
- **Coverage**: publication years 1972–2026 (2,459 of 2,460 records carry a year).
- **Disease tagging**: all records carry `diseases: [{"name": "Niemann-Pick Type C", "code": "NPC"}]`; two records are additionally cross-tagged `CACNA1A` or `Nonketotic Hyperglycinemia` (differential-diagnosis overlap, not off-topic inclusions). The `diseases` field does not itself distinguish the NPC1 vs. NPC2 genetic subtype — that distinction was derived by text-matching `NPC1`/`type C1` and `NPC2`/`type C2` against each record's title, abstract, and keywords: 711 records mention only NPC1, 46 mention only NPC2, 430 mention both, and 1,273 discuss NPC generically without naming a specific gene.
- **Top venues by record count**: Journal of Biological Chemistry (75), Journal of Lipid Research (71), Molecular Genetics and Metabolism (67), International Journal of Molecular Sciences (62), Journal of Inherited Metabolic Disease (56), PLOS ONE (52), Orphanet Journal of Rare Diseases (52).
- **`corpus_excluded`**: `false` for all 2,460 records in this file — nothing has been filtered out at the source-file level.
- **Provenance**: merged from three bibliographic databases (`sources`: PubMed 2,305 records, Web of Science 1,957, Google Scholar 662) with light deduplication tracked in `overlap_category` (1,367 matched in both WoS+PubMed, 525 fully matched across sources, the rest single-source). This is a normal shape for a rare-disease literature merge, not a sign of corruption.

## Solid vs. thin records

Not every record is equally citable. `scripts/corpus-quality.py` classifies each record as **solid** — safe to ground a specific wiki claim on — when it has a real abstract (≥200 chars), a named journal, and either at least 1 citation or a 2022+ publication date (young papers legitimately haven't accumulated citations yet). Running it against the corpus:

```
Total records:  2460
Solid records:  1862 (75.7%)
Thin records:   598
  no_citation_or_recency_signal: 452
  no_journal: 122
  short_or_missing_abstract: 118
```

**This is not a claim that the 598 thin records are bad science** — a valid 1990s case report can easily show 0 recorded citations and still be true. It's a pragmatic bar for what this wiki cites without a human double-checking the primary source first. All findings across [Type-C1](Type-C1), [Type-C2](Type-C2), [Molecular-Mechanism](Molecular-Mechanism), [Treatment-and-Therapeutics](Treatment-and-Therapeutics), [Diagnosis-and-Biomarkers](Diagnosis-and-Biomarkers), [Clinical-Presentation](Clinical-Presentation), [Animal-and-Cellular-Models](Animal-and-Cellular-Models), and [Genetics-and-Mutation-Spectrum](Genetics-and-Mutation-Spectrum) are drawn from the solid subset. Regenerate it with `python3 scripts/corpus-quality.py --stats --output scripts/kg/build/publications_npc.solid.json` (raw sources/ itself is never modified — see SCHEMA's Source of Truth rule).

## How this corpus grounds the wiki

Eight pages synthesize claims from this corpus, each citing specific records by title/year/journal/DOI rather than a general impression of the field: [Type-C1](Type-C1) and [Type-C2](Type-C2) (gene identification, subtype-distinguishing clinical reports), [Molecular-Mechanism](Molecular-Mechanism) (trafficking/structural biology), [Animal-and-Cellular-Models](Animal-and-Cellular-Models) (mouse/cat/yeast/zebrafish/*Drosophila*/iPSC systems), [Genetics-and-Mutation-Spectrum](Genetics-and-Mutation-Spectrum) (complementation groups, mutation catalogues), [Treatment-and-Therapeutics](Treatment-and-Therapeutics) (trials and approvals), [Diagnosis-and-Biomarkers](Diagnosis-and-Biomarkers) (diagnostic tests and screening), and [Clinical-Presentation](Clinical-Presentation) (symptomatology and natural history).

A note on author attribution: this corpus's `authors` field does not reliably preserve true byline order (spot-checks against well-known papers found the recognized lead author listed second or third, or a shared name appearing first across unrelated records — likely a grant/consortium metadata artifact upstream of this file). Wiki pages grounded in this corpus therefore cite by title/journal/year/DOI only and do not assert "X et al." author attributions.

See also: [Home](Home_NPC), [Type-C1](Type-C1), [Type-C2](Type-C2), [Molecular-Mechanism](Molecular-Mechanism), [Animal-and-Cellular-Models](Animal-and-Cellular-Models), [Genetics-and-Mutation-Spectrum](Genetics-and-Mutation-Spectrum), [Treatment-and-Therapeutics](Treatment-and-Therapeutics), [Diagnosis-and-Biomarkers](Diagnosis-and-Biomarkers), [Clinical-Presentation](Clinical-Presentation)
