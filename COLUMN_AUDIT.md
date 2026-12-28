# Fungal RNA-seq field guide

[Open the browser](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261228-82) · [Download the field dictionary and badge counts](SeqOut_fields.csv)

Updated December 28, 2026. The same rules are searchable in **Explanations**. The dictionary lists all 39 columns in display order with their CSV headings. The P, A and I counts overlap. A value may draw on both a paper and an archive and also require inference.

## Evidence and scope

| Badge | Meaning |
|---|---|
| **P** | Supported by paper |
| **A** | Supported by data archive |
| **I** | Inferred |

The browser selects the most specific evidence that can be tied to the run and its experiment. A study label alone cannot resolve conflicting sample information. The card shows the original value when a display value differs. Missing values use a dash. A method or other assessment that cannot be determined is shown as unknown or unverified.

Across 156,912 runs the species column has a value for 154,282 and the strain column has a value for 106,567. A strain may include the depositor’s isolate or genotype designation. We keep capitalization as reported and match names without regard to case. A missing strain does not establish the number of strains present.

The Species filter and Scientific name – Species agree across all 156,912 runs. This includes 2,630 runs with no species assignment. The archived lineage stays visible even when the submitted taxon covers only part of a mixture or uses a different name.

NCBI provides a strain rank for 10,615 runs. In 8,959 runs the identifiers match, allowing for capitalization, spacing, taxonomic qualifiers or a synonym on the same NCBI node. Another 1,479 runs use different or more specific labels. We show both names and leave equivalence open. For 177 runs the sample has no usable strain label despite a strain rank in the submitted lineage. Another 96,129 runs have a sample ID without a formal strain rank. These counts describe runs, and more than one run can use the same strain.

The run cards preserve source excerpts for 8,120 earlier disagreements, including differences between linked runs. Eight additional runs show conflicting statements about the sequencing provider. In 332 of the earlier cards, some other references lack recoverable original wording. Those links are listed separately. The presence of a quotation does not settle the conflict.

The paper and supplement search added 2,626 strain values. For 991 runs, a sample identifier or strain label matched a published record directly. For another 1,635 runs, we inferred the ID from the experimental group, a matched code or a reference added to that sample. These assignments carry **I**. The remaining 50,345 runs have no strain assignment.

## Location coverage

Counts include all 156,912 runs, including duplicate copies and supplementary ENA records. Use the badges to separate an inferred site from a reported one.

| Field | Reported without inference | Inferred | Unknown |
|---|---:|---:|---:|
| Experiment location | 559 | 81,525 | 74,828 |
| Sequencing facility | 5,646 | 21,674 | 129,592 |

We estimated the experiment country from author affiliations for 81,234 runs. We used the affiliations of researchers credited with experimental work for 14,360 runs, correspondence information for 61,764 runs and a country shared by all listed authors for 5,110 runs. These estimates carry **P + I**. In 6,946 runs, the relevant affiliations still pointed to multiple countries. A sequencing facility attributed to a run through a group of matching libraries also carries **I**.

## Reading related fields

All counts below include the 156,912 runs in this snapshot, including hidden copies. The P and A badges on Sample composition reproduce the source categories for every run. Open a run to read the notes.

- For 434 runs, Library source says Transcriptome and Cellular resolution identifies single-cell RNA sequencing. Another 251 runs measured individual host cells.
- Among 76,384 runs labeled cDNA in Library selection, 4,961 used random primers and 4,238 used oligo(dT). The primer remains unknown for 66,551.
- The run card links to the repositories listing that individual accession. A submission ID can identify a transaction, and GEO or EBI can identify a repository. We do not use these values to assign the sequencing provider.
- Of 156,912 runs, 156,820 have a linked BioProject. We retained the SRA study accession for the other 92. The display changed for 16,048 runs. We verified 687 links using the DDBJ experiment and study records and 13 using the [GEO series that links both IDs](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE38984).
- Six runs from experiment SRX2134159 have conflicting project assignments. We retained the existing [ENA project](https://www.ebi.ac.uk/ena/browser/view/PRJNA341812) and flagged the [different SRA assignment](https://www.ncbi.nlm.nih.gov/sra/SRR4158212) in each card. The correct assignment remains uncertain.

## Taxonomy

**Run accession**

Each row represents a sequencing run. We use its public accession to match the same run across archives. A sample can have several runs. The archives that list a run can differ from those that list its study. Look under Run accession in the card for the run links.

**Scientific name – Species**

The Species filter uses exactly the names in this column. We use NCBI names where possible and keep earlier names in the run card. We check which fungi were sampled before including a second species. The name of a host or another organism in the study is insufficient. A dash means the species is uncertain.

**Scientific name – Strain**

We use strain IDs recorded for the sample, including names assigned by the authors. For missing IDs, we compare the sample and experiment to the paper and its tables. A cross ID identifies a hybrid. I marks a match inferred from an experimental group or a sample code. A reference genome or a parent strain alone cannot identify the strain in a run. We check any NCBI strain rank separately.

**NCBI taxon ID · NCBI lineage**

These fields preserve the taxon and lineage in the archive. A submitted taxon can be less specific than the sample record or describe only one fungus in a mixture. Use Species to filter by the reviewed sample names. NCBI strain searches the formal rank only.

## Sample

**Sample composition**

How many fungal species and strains contributed RNA? A strain ID supports one strain unless there is evidence of pooling. P and A show whether a paper, an archive record or both support the assessment. Open the run for the evidence. Unknown means the sources do not establish how many fungal species contributed RNA.

**Fungal sample source**

What material was used for RNA extraction? Host sample containing fungi means the researchers extracted RNA from host material that included fungi. Fungi recovered from host material means they separated the fungi before extraction. We use Culture if the researchers grew them again before harvest.

**Experiment location**

Where researchers grew, treated or harvested the material for RNA. We prefer an explicit site in the archive, then the paper. If the site is missing, we may estimate the country from the authors who did the work, a corresponding author, or a country shared by all listed authors. P and I flag these estimates. A submitter’s address alone cannot establish the site.

## RNA & library

**Assay type**

We use the experiment strategy and a more specific assay when supported by the protocol. Strand-specific RNA-seq belongs to RNA-seq here. The general label does not imply that every RNA was captured.

**Cellular resolution**

We use descriptions of cells, nuclei and libraries to distinguish individual fungal cells, individual host cells and bulk material. Ordinary RNA extraction from pooled material supports bulk. Conventional RNA-seq with no indication of individual cell measurements can support inferred bulk. Sparse or contradictory descriptions remain unknown.

**Library source**

What material did the archive list for this library? Transcriptome is a broad source label. It can describe bulk or single-cell RNA. Check Cellular resolution to see whether the researchers measured cells together or individually.

**Strandedness**

We use an explicit description of whether the library preserves strand direction. A conclusion based on a kit or protocol is an inference. Paired-end layout alone does not establish strandedness.

**RNA enrichment**

We look for an explicit RNA selection or removal step. Starting from total RNA does not establish that it was sequenced without enrichment. If the method is ambiguous or incompatible across sources, we leave it unknown.

**Library selection**

Which preparation step did the archive report? Library selection may describe RNA capture, cDNA synthesis or amplification. The label cDNA alone gives no primer information. An oligo(dT) capture step can be followed by random priming.

**cDNA priming**

Which primer started the conversion of RNA to cDNA? We use the documented primer or a supported protocol inference marked I. Selecting RNA with oligo(dT) alone does not establish which primer was used.

**Library protocol**

The library protocol describes how researchers prepared this library. It can explain the RNA selection, primers and amplification behind the shorter labels.

## Sequencing

**Read layout**

We use the archived experiment design and check the file and read summaries when available. A zero for complete pairs in one archive does not by itself establish single-end sequencing.

**Platform · Instrument model**

We match the instrument to its platform and standardize spelling and model families. We use only the platform if the model cannot be determined. A paper that used several instruments must identify the relevant experiment to resolve a difference.

**Sequencing facility**

The facility that sequenced the RNA library. We check the experiment record, methods, supplements and acknowledgments. I marks a facility assigned through a matching group of libraries. We leave it unknown if the evidence cannot distinguish between providers or applies only to genome sequencing.

**Read count · Base count**

We prefer a usable positive total from the matching run. Read counts may refer to individual reads or records containing a pair. We compare like units before reporting a conflict. Base count totals sequenced bases. The card retains separate SRA statistics.

## Titles & descriptions

**Study title · Study description · Sample title · Sample description · Experiment title**

We match each title and description to the corresponding study, sample or experiment accession. An empty field can be filled from that same archive record. We keep study-wide details separate from individual sample measurements.

## Accessions & study

**Study accession**

We show the BioProject ID (PRJ…) linked to this run. If we cannot verify a BioProject, we show the archive study ID. Open the run card for the other identifiers and their sources. Search by either ID. The study count uses the distinct accessions shown in this column.

**Sample accession · Experiment accession**

The sample accession identifies the material submitted to the archive. The experiment accession identifies the sequencing experiment. If a supplementary table disagrees with the archive, we keep the archive link and show both sources.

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

The table CSV contains 39 fields. Duplicate detected is always Yes or No. The detailed CSV keeps the archived Sample strain separately from Scientific name – Strain. It includes strain badges and additional notes and links for the new paper matches. The detailed CSV preserves the original study grouping, record source and aliases. See the [NCBI definitions of BioProject and SRA study accessions](https://www.ncbi.nlm.nih.gov/sra/docs/sra-cloud-based-metadata-table/). Composition notes preserve the reasoning behind the badges. The detailed CSV retains the group representative, match evidence, notes, possible matches, and sources for both location fields. Four additional columns give the duplicate detection badges, the reason, inferred links and archive sources. The earlier labels remain in the [historical duplicate audit](Duplicate_audit.zip).
