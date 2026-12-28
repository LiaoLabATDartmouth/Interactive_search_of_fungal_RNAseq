# Fungal RNA-seq field guide

[Open the browser](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261228-76) · [Download the field dictionary and badge counts](SeqOut_fields.csv)

Updated December 28, 2026. The same rules are searchable in **Explanations**. The dictionary lists all 47 columns in display order with their CSV headings. The P, A and I counts overlap. A value may draw on both a paper and an archive and also require inference.

## Evidence and scope

The browser selects the most specific evidence that can be tied to the run and its experiment. A study label alone cannot resolve conflicting sample information. The card shows the original value when a display value differs. Missing values use a dash. A method or other assessment that cannot be determined is shown as unknown or unverified.

Across 156,912 runs the species column has a value for 154,282 and the strain column has a value for 102,895. A strain may include the depositor’s isolate or genotype designation. We keep capitalization as reported and match names without regard to case. A missing strain does not establish the number of strains present.

The Species filter and Scientific name – Species agree across all 156,912 runs. This includes 2,630 runs with no species assignment. The archived lineage stays visible even when the submitted taxon covers only part of a mixture or uses a different name.

NCBI provides a strain rank for 10,615 runs. In 8,959 runs the identifiers match, allowing for capitalization, spacing, taxonomic qualifiers or a synonym on the same NCBI node. Another 1,479 runs use different or more specific labels. We show both names and leave equivalence open. For 177 runs the sample has no usable strain label despite a strain rank in the submitted lineage. Another 92,457 runs have a sample ID without a formal strain rank. These counts describe runs, and more than one run can use the same strain.

The run cards preserve source excerpts for 8,120 earlier disagreements, including differences between linked runs. Eight additional runs show conflicting statements about the sequencing provider. In 332 of the earlier cards, some other references lack recoverable original wording. Those links are listed separately. The presence of a quotation does not settle the conflict.

## Location coverage

Counts include all 156,912 runs, including duplicate copies and supplementary ENA records. Use the badges to separate an inferred site from a reported one.

| Field | Reported without inference | Inferred | Unknown |
|---|---:|---:|---:|
| Isolate origin | 33 | 597 | 156,282 |
| Experiment location | 559 | 75,461 | 80,892 |
| Sequencing facility | 5,646 | 13,931 | 137,335 |

Of the inferred experiment locations, 75,170 are country estimates based on author affiliations. They carry **P + I**. The paper credited experimental contributors in 14,360 cases. The remaining 60,810 estimates use correspondence information. For 7,900 runs, equally relevant affiliations spanned several countries and the location remains unknown. A facility assigned from the methods for a group of samples also carries **I**.

## Sample

**Run accession**

Each row represents a sequencing run. We use its public accession to match the same run across archives. A sample can have several runs.

**Scientific name – Species**

The Species filter uses exactly the names in this column. We use NCBI names where possible and keep earlier names in the run card. We check which fungi were sampled before including a second species. The name of a host or another organism in the study is insufficient. A dash means the species is uncertain.

**Scientific name – Strain**

We keep strain and isolate IDs reported for this sample, including clinical isolates and IDs assigned by researchers. Each name is checked against the NCBI strain rank when available. We preserve different names and explain them in the card. I marks an interpretation, such as identifying a strain from a sample title. A missing rank does not disqualify an ID.

**Isolate origin**

Where the fungus was first isolated or collected. We look for a matching strain or sample in the archive, paper or supplement. A sample address alone is insufficient. We use I if the link to the isolate is inferred.

**Sample composition · Composition evidence**

Composition counts fungal species and strains in the RNA sample. A named strain supports a single strain unless the evidence describes pooling. Several strains in a study alone do not establish a mixture. Composition evidence shows which sources contributed. We retain disagreements in the card.

**Fungal sample source**

We use the material at RNA extraction. Growth in the laboratory counts as culture, even for an isolate that originally came from a host. We distinguish host tissue from fungal cells recovered directly from a host. Spores or tissue alone do not establish a culture step.

**Experiment location**

Where researchers grew, treated or harvested the material for RNA. We prefer a specific site in the archive, then a site in the paper. If neither gives one, we can estimate the country from the affiliations of authors credited with the experiment, then from a corresponding author. Estimates carry P and I. Multiple plausible countries leave the site unknown.

## RNA & library

**Cellular resolution**

We use descriptions of cells, nuclei and libraries to distinguish individual fungal cells, individual host cells and bulk material. Ordinary RNA extraction from pooled material supports bulk. Conventional RNA-seq with no indication of individual cell measurements can support inferred bulk. Sparse or contradictory descriptions remain unknown.

**Assay type**

We use the experiment strategy and a more specific assay when supported by the protocol. Strand-specific RNA-seq belongs to RNA-seq here. The general label does not imply that every RNA was captured.

**Strandedness**

We use an explicit description of whether the library preserves strand direction. A conclusion based on a kit or protocol is an inference. Paired-end layout alone does not establish strandedness.

**RNA enrichment**

We look for an explicit RNA selection or removal step. Starting from total RNA does not establish that it was sequenced without enrichment. If the method is ambiguous or incompatible across sources, we leave it unknown.

**cDNA priming**

We identify the primer used to start cDNA synthesis. An RNA capture step or a generic cDNA label cannot establish which primer was used. Protocol-based interpretations carry I.

**Library source · Library selection · Library protocol**

Library source describes the starting material. Library selection preserves the archive category for the preparation step, which can include amplification or priming. Library protocol gives the available preparation text for that experiment.

## Sequencing

**Read layout**

We use the archived experiment design and check the file and read summaries when available. A zero for complete pairs in one archive does not by itself establish single-end sequencing.

**Platform · Instrument model**

We match the instrument to its platform and standardize spelling and model families. We use only the platform if the model cannot be determined. A paper that used several instruments must identify the relevant experiment to resolve a difference.

**Sequencing facility**

The facility or provider that sequenced the library. We use the experiment design, library protocol or matching RNA sequencing methods. A group assignment carries I. Multiple providers without a run match leave the facility unknown. A submitter or instrument name alone is insufficient.

**Read count · Base count**

We prefer a usable positive total from the matching run. Read counts may refer to individual reads or records containing a pair. We compare like units before reporting a conflict. Base count totals sequenced bases. The card retains separate SRA statistics.

## Taxonomy

**NCBI taxon ID · NCBI lineage**

These fields preserve the taxon and lineage in the archive. A submitted taxon can be less specific than the sample record or describe only one fungus in a mixture. Use Species to filter by the reviewed sample names. NCBI strain searches the formal rank only.

## Titles & descriptions

**Study title · Study description · Sample title · Sample description · Experiment title**

We match each title and description to the corresponding study, sample or experiment accession. An empty field can be filled from that same archive record. We keep study-wide details separate from individual sample measurements.

## Accessions & study

**Study accession · Sample accession · Experiment accession**

These IDs link the run to its study, sample and sequencing experiment. We use the records for that run and keep alternative IDs in the card. If a supplementary table disagrees with the archive, we retain the archive link and show the competing evidence.

**Main study ID · Study aliases · Study source · Run archive**

Main study ID groups linked study records. Study aliases list other names for that study. Study source names the archive supplying the study record. Run archive lists repositories with a record for the run in this snapshot. A run can appear in several.

**Submitting center · Study country code**

The submitting center supplied the archive record. The study country code concerns the study contact or organization. Neither identifies where the biological work or sequencing took place. An estimated code carries I.

**First public · Last updated**

These dates come from the archive. First public is the release date of the run. Last updated is the most recent recorded change to its metadata in the snapshot.

## Publications

**Linked papers · Authors · Journal · PubMed ID · DOI**

We match a study to publications by accession or explicit reference. Authors come from the linked byline. Journal, PubMed ID and DOI identify the associated article when available. A citation link alone does not establish a laboratory method.

## Duplicates

**Duplicate detected · Duplicate run IDs**

Yes means at least one other run meets a duplicate criterion. An explicit archive cross-reference, identical complete sequencing files by checksum and size, or matching NCBI run and read fingerprints with matching counts earns A. We use A + I when only the read fingerprint and matching layout, read lengths and sequence counts support reuse. No carries A and means no match met these criteria. Possible matches remain in the run card. Duplicate run IDs lists the other group members. Its I badge flags inferred links.

The filter counts every matching accession, including hidden copies. Both the representative and each copy count as Yes. The default view still keeps one representative per eligible group. We retain possible matches separately in the card.

| Evidence for Duplicate detected | Result | Badge |
|---|---|---|
| An archive links two accessions to the same sequencing data | Yes | A |
| The complete sequencing file sets have matching checksums and sizes | Yes | A |
| NCBI run and read fingerprints match, along with sequencing counts | Yes | A |
| Only the read fingerprint, layout, read lengths and detailed sequence counts support reuse | Yes | A + I |
| None of those criteria is met | No | A |

A direct match is sufficient for Yes with A. Ten runs have both a direct and an inferred match. The Duplicate run IDs badge applies to the full list, so it can carry I when Duplicate detected carries only A. Open the card to identify which links rely on inference.

## Records and downloads

The table CSV contains 47 fields. Duplicate detected is always Yes or No. The detailed CSV retains the group representative, match evidence, notes, possible matches, and sources for all three locations. Four additional columns give the duplicate detection badges, the reason, inferred links and archive sources. The earlier labels remain in the [historical duplicate audit](Duplicate_audit.zip).
