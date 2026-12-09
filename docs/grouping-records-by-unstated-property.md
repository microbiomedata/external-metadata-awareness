# Grouping records that share a property no field states consistently

This is the general method behind the wastewater work in https://github.com/microbiomedata/external-metadata-awareness/issues/570 (September to December 2026). It applies to any property that sources describe inconsistently, such as wastewater, hot springs or host-associated samples, in NCBI BioSample, GOLD (the JGI Genomes OnLine Database), MGnify and similar sources. Where a point comes from a wastewater finding, the finding and its source are given. Counts and rules for the NCBI side are in [wastewater-biosamples.md](wastewater-biosamples.md).

## 1. Write the definition before searching

- Say what counts as in the group, what counts as adjacent, and which subtypes are wanted. For wastewater the subtypes are influent, effluent, sludge, digester and sewer.
- Find who already works on the property and use their lists as checks. For wastewater, Chris Mungall's https://github.com/bioepic-data/site-kb listed wastewater BioProjects, which became the recall check in section 5.
- Check each source's data terms. GOLD includes non-public samples, so lists that include GOLD rows are kept outside this repository and only counts are shared.

## 2. Search in tiers, and record which tier found each record

1. Fields that name the property: an NCBI BioSample package, an MGnify biome, a GOLD ecosystem path, or a purpose-built attribute such as the NCBI BioSample attribute `ww_sample_matrix`. These are precise but cover little: filtering on the NCBI package would miss 39.3% of wastewater samples ([wastewater-biosamples.md](wastewater-biosamples.md), section "Counts").
2. Words in free-text fields. The wastewater rules read eight BioSample fields, including the three environmental triad fields, isolation source and title, and allow for spacing and hyphens (`wast[e]?[ -]?water`).
3. Sample names. Some submitters record the subtype only there ("JNW-IN_Virome" for influent). Measure how often a token agrees with the fields before trusting it: https://github.com/microbiomedata/external-metadata-awareness/issues/580
4. Semantic search or a large language model, to find candidates the word rules miss. Confirm each candidate by reading it.

## 3. Keep an adjacent group

Records that match only weaker words (sludge, digester, effluent) go in an adjacent group rather than in or out. Moving a subgroup in is a decision to record with its date. For wastewater, "activated sludge" was moved into the core terms on 2026-10-01, after the recall check, as described in [wastewater-biosamples.md](wastewater-biosamples.md), section "Definition".

## 4. Guard the rules against known traps

- Negations: "undigested" matched the digester rule until https://github.com/microbiomedata/external-metadata-awareness/pull/591 fixed it.
- Two words together are not a reliable rule: "anaerobic" plus "sludge" also matches upflow anaerobic sludge blanket (UASB) reactors and anaerobic tanks, not only digesters.
- Broad words: "effluent" also matched palm oil mill, hospital and ileostomy effluent, so an effluent flag is better used to exclude records from an influent set than as membership ([wastewater-biosamples.md](wastewater-biosamples.md), section "Inflow and outflow").
- A source's own classification can be wrong. 848 of the 4,256 samples MGnify files under its wastewater biome have no wastewater, sludge or effluent wording in the eight NCBI fields scanned. Of 20 read at random, 17 were duck farm water, streams, manure digesters and similar material, and 3 came from a wastewater treatment plant that NCBI names only in `geo_loc_name`, which the scan missed (observed 2026-10-01, recorded in https://github.com/microbiomedata/external-metadata-awareness/pull/573). GOLD files 79 samples named as EBPR (enhanced biological phosphorus removal) bioreactor samples under the lake time-series study https://gold.jgi.doe.gov/studies?id=Gs0136121 (the 59 public ones checked on their GOLD project pages on 2026-10-19).

## 5. Measure recall and precision separately

- Recall against a list someone else built. All 491 BioSamples in site-kb's five wastewater BioProjects were candidates, but under the original terms only 389 counted as wastewater. The other 102 said only "activated sludge", and that result is why activated sludge joined the core terms ([wastewater-biosamples.md](wastewater-biosamples.md), section "Recall check", 2026-09-30). So 491 of 491 after the change is not an independent test of the revised rules. Report the baseline result, and keep a list the rules were not tuned on for the next evaluation. A list built with the same rules can't test recall at all, because it agrees with them by construction.
- Precision by reading samples, spread across BioProjects so one large project can't carry the result. 25 random wastewater samples outside any wastewater package were inspected by eye under the original terms: 23 were wastewater or treatment-plant samples, and the other 2 matched on fields that were not reviewed, so they are unresolved. The record does not say whether the reader was a person ([wastewater-biosamples.md](wastewater-biosamples.md), section "Limits").
- Say who or what did the reading. The 300 samples in [wastewater-subtype-handchecked-2026-10-13.tsv](wastewater-subtype-handchecked-2026-10-13.tsv) were labeled by two Claude models against [wastewater-subtype-labeling-guide.md](wastewater-subtype-labeling-guide.md), not yet by a person, and are held out to evaluate the subtype classifier from https://github.com/microbiomedata/external-metadata-awareness/pull/583

## 6. Use semantic search for candidates, not to measure recall

Observed in one run of JGI's GOLD semantic search on 2026-11-03, with five wastewater phrases:
- Every phrase returned exactly 200 ranked samples, the app's limit at that time, so a sample that was never returned says nothing about recall.
- A generic word can outweigh the specific one: 175 of the 200 results for "sewer pipe biofilm" were outside GOLD's wastewater ecosystem paths, mostly creek, river, indoor water channel and bioreactor biofilms.
- "anaerobic digester sludge" returned 157 public samples outside GOLD's wastewater ecosystem paths. The 144 whose names mention wastewater, sewage, a treatment plant or activated sludge were added to the GOLD wastewater list on 2026-12-08, and the other 13 were kept apart as unchecked.

## 7. Keep a membership log

Keep one table with one row per record, group or subtype, system, method and run, so the question "who put this record in the group, how, and when" has one answer. A record can then carry several subtypes, and a later run adds rows instead of overwriting earlier decisions. Use SSSOM column names where they fit (https://mapping-commons.github.io/sssom/) and terms from the Semantic Mapping Vocabulary, SEMAPV (https://mapping-commons.github.io/semantic-mapping-vocabulary/), for the method:

| column | meaning |
|---|---|
| subject_id | the record, as a compact URI (`biosample:SAMN...`, `gold:Gb...`) |
| subject_source | the database the record is in |
| object_id, object_label | the group or subtype |
| decision | included (in the group), adjacent (weaker evidence only), candidate (found by a search, not yet reviewed) or unchecked (reviewed, still undecided) |
| classified_by | the system, rule set, person or tool that made the call |
| mapping_justification | `semapv:LexicalMatching` for word rules, `semapv:EmbeddingBasedBlocking` for semantic search that only proposes candidates (the later membership decision gets its own row), `semapv:ManualMappingCuration` for a person's pick, `semapv:UnspecifiedMatching` for a source's own field whose assignment method isn't known |
| method_detail, matched_fields | the rule, phrase or field that matched |
| run_id, run_date, source_file | which run, when, and the file or collection it came from |
| comment | caveats |

A wastewater log in this form was built on 2026-12-08 for NCBI, MGnify, GOLD and site-kb. Its NCBI rows give the same counts as [wastewater-biosamples.md](wastewater-biosamples.md) (503,365 wastewater and 75,708 adjacent). It is kept outside this repository because its GOLD rows include non-public samples.

## Where this method is recorded

- This document.
- A private working copy kept for reuse in other projects.
- The wastewater membership log and the GOLD list additions, kept locally because they include GOLD rows.
