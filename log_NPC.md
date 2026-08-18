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

## [2026-08-18] ingest | Molecular-Mechanism, Treatment, Diagnosis, Clinical-Presentation
- by: Mahajabin Mostafa via claude-code
- User asked for more depth given the 2,460-record corpus; scoped to 4 exhaustive-survey topic pages via AskUserQuestion: Molecular-Mechanism, Treatment-and-Therapeutics, Diagnosis-and-Biomarkers, Clinical-Presentation — all `type: concept`, `up: Home_NPC`, `source: Publications-Corpus`
- Mined the corpus per topic by keyword/title/abstract regex across ~8 subtopics each, grounding every claim in a specific record (title/journal/year/DOI, cited by count where notable)
- Correctness fix mid-ingest: found this corpus's `authors` field does not reliably preserve true byline order (spot-checked several well-known papers — the recognized lead author was listed second/third, or the same name appeared first across unrelated records). Removed every "X et al." attribution across the wiki, including retroactively on `Type-C1.md`/`Type-C2.md`, and cite by title/journal/year/DOI only going forward; documented the caveat on `Publications-Corpus.md`
- Refactored `Type-C1.md`/`Type-C2.md`: the duplicated NPC1–NPC2 structural/sterol-relay explanation now lives once on `Molecular-Mechanism.md`, linked via a new `concept:` typed edge from each subtype page (resolving the duplication flagged in the prior lint pass)
- Updated `Home_NPC.md` (new Topics category), `index_NPC.md` (new Topics section), and `Publications-Corpus.md` (references all 6 grounded pages)
- Verified: `scripts/wiki-reciprocity.py` reports 0 violations across 7 content pages; a full dead-link scan (masking code fences/spans, same as the extractor) found none; rebuilt the KG — every edge target in `graph-full.ttl` resolves to a real page, MONDO IRIs and OKF timestamps still resolve correctly, `concept:`/`conceptOf` materializes as expected

## [2026-08-18] ingest | Animal-and-Cellular-Models, Genetics-and-Mutation-Spectrum
- by: Mahajabin Mostafa via claude-code
- User pushed back that "corpus doesn't have a lot of useful information"; clarified via AskUserQuestion that both the corpus's own quality signals and the wiki's citation depth were the concern
- Added `scripts/corpus-quality.py`: classifies the 2,460 records into a "solid" (≥200-char abstract + named journal + citation-or-2022+ recency signal) vs. "thin" subset without ever modifying `raw sources/` (immutable per SCHEMA). Result: 1,862/2,460 (75.7%) solid; documented the breakdown and methodology on `Publications-Corpus.md`, explicit that "thin" is not a quality judgment, just a citability bar
- Mined the solid subset for two previously-underused veins (253 and 58 solid matches respectively) and wrote `Animal-and-Cellular-Models.md` (mouse/cat/yeast/zebrafish/*Drosophila*/iPSC systems) and `Genetics-and-Mutation-Spectrum.md` (complementation groups established pre-cloning, I1061T as the dominant NPC1 allele and its ERAD mechanism, NPC2's much smaller mutation literature, and the "Type D" Nova Scotia founder-mutation case that turned out to be an NPC1 allele, not a third gene)
- Trimmed `Type-C1.md`'s duplicated animal-model paragraph and added mutation-spectrum pointers on both `Type-C1.md`/`Type-C2.md`, linking out to the two new pages instead of re-explaining
- Updated `Home_NPC.md`, `index_NPC.md`, `Publications-Corpus.md` (now references 8 grounded pages) for the two new pages
- Verified: reciprocity check caught one real violation (Animal-and-Cellular-Models → Type-C2 one-way) — fixed by adding the back-link; then 0 violations across 9 content pages; dead-link scan clean; rebuilt the KG — 11 pages, every edge target resolves, MONDO IRIs and timestamps intact
