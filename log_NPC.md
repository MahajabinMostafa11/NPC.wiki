---
type: index
up: "[[Home_NPC]]"
created: "2026-08-17"
timestamp: "2026-08-18T01:02:14Z"
---

# Log — NPC

Chronological record of wiki activity.

## [2026-08-17] create | Wiki initialized
- by: Mahajabin Mostafa via claude-code
- Created wiki structure with namespaced navigation files
- Ready for first ingest

## [2026-08-17] update | MONDO grounding + OKF timestamps
- by: Mahajabin Mostafa via claude-code
- Verified MONDO:0009757 (NPC1, OMIM:257220) and MONDO:0011873 (NPC2, OMIM:607625) against the Monarch API before writing either id
- Added `scripts/kg/local-context.jsonld` (MONDO IRI prefix, `mondo:` as an `@id`-typed edge, `timestamp:` as the OKF-conformant `dcterms:date`/`xsd:dateTime` field) and wired it into `scripts/kg/build-graph.py`'s context-fetch step
- Added `--mondo` flag to `wiki/init-wiki.sh` and `scripts/adopt.sh`; new create-mode Home/index/log/SCHEMA pages now stamp `created:`/`timestamp:` automatically
- Set `Home_NPC.md`'s `mondo:` as a list (two genetically distinct causes of one clinical presentation); documented list-vs-single cardinality in SCHEMA

## [2026-08-17] ingest | Type-C1/Type-C2 subtype pages from publications_npc.json
- by: Mahajabin Mostafa via claude-code
- Read `raw sources/publications_npc.json` (2,460 records); classified by NPC1/NPC2 gene mentions in title+abstract+keywords (711 NPC1-only, 46 NPC2-only, 430 both, 1,273 generic)
- Created `Publications-Corpus.md` (source-summary), `Type-C1.md` and `Type-C2.md` (entity pages, single `mondo:` each per SCHEMA), grounded in the corpus's highest-cited subtype-specific records
- Updated `Home_NPC.md` body (overview + Categories) and `index_NPC.md` catalog
