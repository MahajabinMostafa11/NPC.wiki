---
type: source-summary
up: "[[Home_NPC]]"
tags: [corpus, literature-review, bibliometrics]
created: "2026-08-17"
timestamp: "2026-08-18T01:02:14Z"
---

# Publications Corpus

Summary of `raw sources/publications_npc.json`, the literature corpus this wiki's NPC pages are grounded in.

## Contents

- **2,460 publication records**, each with title, authors, abstract, journal, DOI, PubMed/Web of Science/Google Scholar ids, citation count (`times_cited`), keywords, document types, a `diseases` tag list, and a `claude_enrichment` block (LLM-assessed venue type, publication type, peer-review evidence).
- **Coverage**: publication years 1972–2026 (2,459 of 2,460 records carry a year).
- **Disease tagging**: all records carry `diseases: [{"name": "Niemann-Pick Type C", "code": "NPC"}]`; two records are additionally cross-tagged `CACNA1A` or `Nonketotic Hyperglycinemia` (differential-diagnosis overlap, not off-topic inclusions). The `diseases` field does not itself distinguish the NPC1 vs. NPC2 genetic subtype — that distinction was derived by text-matching `NPC1`/`type C1` and `NPC2`/`type C2` against each record's title, abstract, and keywords: 711 records mention only NPC1, 46 mention only NPC2, 430 mention both, and 1,273 discuss NPC generically without naming a specific gene.
- **Top venues by record count**: Journal of Biological Chemistry (75), Journal of Lipid Research (71), Molecular Genetics and Metabolism (67), International Journal of Molecular Sciences (62), Journal of Inherited Metabolic Disease (56), PLOS ONE (52), Orphanet Journal of Rare Diseases (52).
- **`corpus_excluded`**: `false` for all 2,460 records in this file — nothing has been filtered out at the source-file level.

## How this corpus grounds the wiki

[Type-C1](Type-C1) and [Type-C2](Type-C2) synthesize claims from the highest-cited, subtype-specific records in this corpus (gene identification papers, structural/mechanistic studies, and subtype-distinguishing clinical reports). Every factual claim on those pages traces to a specific record's title/year/journal/DOI here, not to a general impression of the field.

See also: [Home](Home_NPC), [Type-C1](Type-C1), [Type-C2](Type-C2)
