# Grouping records that share a property no field states consistently

This is the general method behind the wastewater work in https://github.com/microbiomedata/external-metadata-awareness/issues/570 (September to December 2026). It applies to any property that sources describe inconsistently, such as wastewater, hot springs or host-associated samples, across NCBI BioSample, GOLD, MGnify, ENA, NMDC and IMG. Each point says which wastewater finding it came from.

## 1. Write the definition before searching

- Say what counts as in the group, what counts as adjacent, and which subtypes are wanted. For wastewater the subtypes are influent, effluent, sludge, digester and sewer.
- Find who already works on the property and read their lists. For wastewater, Chris Mungall's https://github.com/cmungall/site-kb already listed wastewater treatment plants and BioProjects.
- Check each source's data terms. Lists that include non-public samples, such as GOLD rows, are kept outside this repository, and only counts are shared.

## 2. Search in tiers, and record which tier found each record

1. Fields that name the property: an NCBI BioSample package, an MGnify biome, a GOLD ecosystem path, or a purpose-built field such as `ww_sample_matrix`. These are precise but cover little: 36.5% of NCBI samples with wastewater wording were in no wastewater package (measured 2026-09-29).
2. Words in free-text fields. The wastewater rules read eight BioSample fields, including the three environmental triad fields, isolation source and title, and allow for spacing and hyphens (`wast[e]?[ -]?water`). See [wastewater-biosamples.md](wastewater-biosamples.md).
3. Sample names. Some submitters record the subtype only there ("JNW-IN_Virome" for influent). Measure how often a token agrees with the fields before trusting it: https://github.com/microbiomedata/external-metadata-awareness/issues/580
4. Semantic search or an LLM, to find candidates the word rules miss. Confirm each candidate by reading it.

## 3. Keep an adjacent group

Records that match only weaker words (sludge, digester, effluent) go in an adjacent group rather than in or out. Moving a subgroup in, as activated sludge was, is a recorded decision with a date.

## 4. Guard the rules against known traps

- Negations: "undigested" matched the digester rule until https://github.com/microbiomedata/external-metadata-awareness/pull/591 fixed it.
- Co-occurring words that are not a rule: "anaerobic" plus "sludge" also matches UASB reactors and anaerobic tanks, not only digesters.
- Broad words: "effluent" also matched palm oil mill, hospital and ileostomy effluent, so an effluent flag is better used to exclude records from an influent set than as membership.
- A source's own classification can be wrong. MGnify files duck farm water, streams and manure digesters under its wastewater biome: 848 of its 4,256 wastewater samples have no wastewater wording in NCBI (measured 2026-10-01). GOLD files 79 wastewater bioreactor samples under a lake time-series study (the 59 public ones checked on GOLD's project pages on 2026-10-19, the other 20 in GOLD's database on 2026-11-03).

## 5. Measure recall and precision separately

- Recall against a list someone else built: every BioSample in site-kb's wastewater BioProjects was found (checked 2026-09-30, and again 2026-12-08). A list built from the same rules proves nothing.
- Precision by reading samples, spread across BioProjects so one large project can't carry the result. The hand-checked set in [wastewater-subtype-handchecked-2026-10-13.tsv](wastewater-subtype-handchecked-2026-10-13.tsv) (https://github.com/microbiomedata/external-metadata-awareness/pull/583) also trains the baseline subtype classifier.

## 6. Use semantic search for candidates, not to measure recall

- The JGI semantic-search app returns at most 200 results per phrase, so a sample that is never returned says nothing about recall.
- A generic word can outweigh the specific one. "sewer pipe biofilm" returned mostly biofilms that were not from sewers.
- In a GOLD run on 2026-11-03, "anaerobic digester sludge" found 157 public digester samples outside GOLD's wastewater ecosystem paths. 144 of them name wastewater, sewage, a treatment plant or activated sludge and were added. The other 13 were kept apart as unchecked.

## 7. Keep a membership log

Keep one table with one row per record, per system, per method, so the question "who put this record in the group, how, and when" has one answer. Use SSSOM column names where they fit (https://mapping-commons.github.io/sssom/) and SEMAPV terms for the method (https://w3id.org/semapv/vocab/):

| column | meaning |
|---|---|
| subject_id | the record, as a CURIE (`biosample:SAMN...`, `gold:Gb...`) |
| subject_source | the database the record is in |
| object_id, object_label | the group or subtype |
| decision | included, adjacent, candidate or unchecked |
| classified_by | the system, rule set, person or tool that made the call |
| mapping_justification | `semapv:LexicalMatching` for word rules, `semapv:EmbeddingBasedMatching` for semantic search, `semapv:ManualMappingCuration` for a person's pick, `semapv:UnspecifiedMatching` for a source's own field whose assignment method isn't known |
| method_detail, matched_fields | the rule, phrase or field that matched |
| run_date, source_file | when, and the file or collection it came from |
| comment | caveats |

A wastewater log in this form was built on 2026-12-08 from existing outputs for NCBI, MGnify, GOLD and site-kb. Its NCBI counts equal those printed by `mongo-js/report_wastewater_biosamples.js` the same day (503,365 included and 75,708 adjacent). It is kept outside this repository because its GOLD rows include non-public samples.

## Where this method is recorded

- This document.
- A Claude Code skill with the same content, kept in a private configuration repository, so AI-assisted sessions can apply it to other properties.
- The wastewater membership log and the GOLD additions, kept locally and not shared, because they include GOLD rows.
