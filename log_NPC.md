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

## [2026-08-18] lint | Index gap + phantom-edge fix
- by: Mahajabin Mostafa via claude-code
- Checked all 9 pages against the lint checklist: no orphans, no dead links visible to a reader, no stale claims, no missing/untyped frontmatter, 0 reciprocity violations (`scripts/wiki-reciprocity.py`, 3 non-special content pages)
- Fixed index gap: added `Edge-Types` to `index_NPC.md`'s Overview (existed, linked from SCHEMA, but wasn't catalogued)
- Root-caused SCHEMA_NPC.md's 6 `[[Parent-Page]]`/`[Theory X](Theory-X)`-style syntax examples: all live inside fenced code blocks or inline code spans, so GitHub never rendered them as clickable, but `scripts/kg/wiki-to-jsonld.py`'s link-extraction regexes don't respect code fences/spans and were minting real phantom `extends`/`mentions` edges to nonexistent pages (`Theory-X`, `Page`, `Page-Name`, `Parent-Page`) in the built graph. Fixed at the source: `strip_body()` now blanks fenced code blocks and inline code spans before link extraction, via a new `mask_code()` helper. Rebuilt the KG — those 4 phantom triples are gone (85 base triples vs. 89 before); `graph.jsonld`/`graph-full.ttl` regenerate clean, no SHACL regression, mini-wiki fixture build unchanged (33/36 triples). This is a `scripts/kg/` code fix in the parent repo, not a wiki-content edit — left uncommitted here for the user to commit separately.
