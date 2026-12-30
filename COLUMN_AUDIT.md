# Fungal RNA-seq field guide

[Open the browser](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261229-87) · [Download the field dictionary and badge counts](SeqOut_fields.csv)

Updated December 29, 2026. The same rules are searchable in **Explanations**. The dictionary lists all 41 columns in display order with their CSV headings. The P, A and I counts overlap. A value may draw on both a paper and an archive and also require inference.

## Evidence and scope

| Badge | Meaning |
|---|---|
| **P** | Supported by paper |
| **A** | Supported by data archive |
| **I** | Inferred |

The browser selects the most specific evidence that can be tied to the run and its experiment. A study label alone cannot resolve conflicting sample information. The card shows the original value when a display value differs. Missing values use a dash. A method or other assessment that cannot be determined is shown as unknown or unverified.

## RNA-seq review

We checked **156,912 runs** against their experiment records, including runs from studies that combined DNA and RNA assays. We compared the archived assay and starting material with the sample and library descriptions, protocols, and available paper and supplement evidence. A study title alone cannot establish what a particular run measured.

| Decision | Runs | Evidence |
|---|---:|---|
| Included | 154,606 | The records support fungal RNA sequencing. |
| Included by inference | 1,515 | The evidence supports RNA profiling despite an incomplete or conflicting label. Open **Assay type** in the run card for the reason and source. |
| Excluded as likely outside scope | 192 | 93 likely DNA assays, 41 virus-focused libraries without a supported fungal transcript profile, 33 targeted assays or standards, 24 host-only controls and one nonfungal record. |
| Withheld pending evidence | 599 | The records could not establish the assay, fungal contribution or short-read format with enough confidence. |

The catalog includes bulk and single-cell experiments, mixed samples with fungal RNA evidence, and profiles of defined RNA fractions such as small RNA. An RNA-seq label does not guarantee whole-transcriptome coverage. We assessed metadata and existing evidence. We did not reanalyze the sequencing reads.

The retained runs include 153,241 annotated as RNA-seq, 1,548 as miRNA-seq, 1,288 as ncRNA-seq, 36 as small RNA-seq and 8 as tRNA-seq. The detailed CSV includes the reason for inferred inclusion under **RNA-seq inclusion evidence**.

## Coverage

The browser lists a species for 153,833 runs and a strain for 106,221. The Species filter uses the same names as the species column. A missing strain label does not establish the number of strains in the sample.

| Field | Reported without inference | Inferred | Unknown |
|---|---:|---:|---:|
| Experiment location | 559 | 81,201 | 74,361 |
| Sequencing facility | 5,646 | 21,642 | 128,833 |

We label a location estimated from author affiliations **P + I**. An archive submitter or author affiliation alone cannot establish the sequencing facility. All counts include additional ENA records and duplicate copies.

The study accession links to a BioProject for 156,029 runs. The remaining 92 use a sequencing study ID. The run card preserves alternate identifiers.

- Six runs from experiment SRX2134159 have conflicting project assignments. We retained the existing [ENA project](https://www.ebi.ac.uk/ena/browser/view/PRJNA341812) and flagged the [different SRA assignment](https://www.ncbi.nlm.nih.gov/sra/SRR4158212) in each card. The correct assignment remains uncertain.

## Accessions & study

**Run accession**

Each row represents a sequencing run. We use its public accession to match the same run across archives. A sample can have several runs. The archives that list a run can differ from those that list its study. Look under Run accession in the card for the run links.

**Study accession**

We show the BioProject ID (PRJ…) linked to this run. If we cannot verify a BioProject, we show the archive study ID. Open the run card for the other identifiers and their sources. Search by either ID. The study count uses the distinct accessions shown in this column.

**Sample accession · Experiment accession**

The sample accession identifies the material submitted to the archive. The experiment accession identifies the sequencing experiment. If a supplementary table disagrees with the archive, we keep the archive link and show both sources.

**First public · Last updated**

These dates come from the archive. First public is the release date of the run. Last updated is the most recent recorded change to its metadata in the snapshot.

## Taxonomy

**Scientific name – Species**

The Species filter uses exactly the names in this column. We use NCBI names where possible and keep earlier names in the run card. We check which fungi were sampled before including a second species. The name of a host or another organism in the study is insufficient. A dash means the species is uncertain.

**Scientific name – Strain**

We use strain IDs recorded for the sample, including names assigned by the authors. For missing IDs, we compare the sample and experiment to the paper and its tables. A cross ID identifies a hybrid. I marks a match inferred from an experimental group or a sample code. A reference genome or a parent strain alone cannot identify the strain in a run. We check any NCBI strain rank separately. The strain filter groups matching spellings within each species, ignoring capitalization. In mixed samples, the species list describes the whole run.

Across all runs, 266 strain labels occur under two or more distinct species names. The default view contains 259 of those labels under multiple species. This comparison uses runs with a named strain and one identified species. The counts describe shared labels. They do not establish that two isolates are biologically identical.

**Mutation type**

What genetic change was reported for this strain? We check the sample and experiment labels, then linked paper tables and strain descriptions. WT means wild type. WT with only I is an assumption when we find no mutation information. It does not verify the genotype. We keep a possible mutation, an unresolved conflict or a mixture of strains as Unknown.

The catalog checks archive fields, strain labels and indexed material from primary papers, including supplements. These checks are automated. A strain name alone cannot establish every genetic change. The label describes a change that the records support. A paper may list background markers separately from an experimental change. A paper or archive badge next to I identifies the source for the inference.

| Mutation evidence across all runs | Runs |
|---|---:|
| WT supported by a record or a paper, including interpretation of strain labels | 24,496 |
| WT assumed because the checked sources give no mutation information | 86,767 |
| A reported change, unspecified mutant or background markers | 27,263 |
| Unknown, including mixed and ambiguous cases | 17,595 |

**NCBI taxon ID · NCBI lineage**

These fields preserve the taxon and lineage in the archive. A submitted taxon can be less specific than the sample record or describe only one fungus in a mixture. Use Species to filter by the reviewed sample names. NCBI strain searches the formal rank only.

## Sample

**Sample composition**

How many fungal species and strains contributed RNA? A strain ID supports one strain unless there is evidence of pooling. P and A show whether a paper, an archive record or both support the assessment. Open the run for the evidence. Unknown means the sources do not establish how many fungal species contributed RNA.

**Fungal sample source**

What material was used for RNA extraction? Host sample containing fungi means the researchers extracted RNA from host material that included fungi. Fungi recovered from host material means they separated the fungi before extraction. We use Culture if the researchers grew them again before harvest.

**Culture medium**

Which medium did researchers use for the sample culture? We use the sample’s growth record or a matching RNA method. I marks an inference from a label or a shared method. Where several media appear, we look for the one linked to the RNA sample. The card explains any uncertainty about the growth stage. Unknown also covers samples with no documented culture step.

We assigned a medium to 33,807 of the 99,849 runs labeled Culture. Another 617 runs have a medium in a sample record, but the final RNA source is uncertain or is listed as spores or fungal tissue. We kept those distinctions in the sample cards. We did not use media from a host or an unrelated maintenance step. This field reports names and broad medium categories, without preparation details.

**Experiment location**

Where researchers grew, treated or harvested the material for RNA. We prefer an explicit site in the archive, then the paper. If the site is missing, we may estimate the country from the authors who did the work, a corresponding author, or a country shared by all listed authors. P and I flag these estimates. A submitter’s address alone cannot establish the site.

## RNA & library

**Assay type**

We use the experiment strategy and a more specific assay when supported by the protocol. Strand-specific RNA-seq belongs to RNA-seq here. We compare each run with its experiment, library and sample records. We leave out runs with evidence against fungal RNA profiling or too little evidence to resolve a conflict. This check uses metadata. It cannot establish which transcripts are present in the reads. The general label does not imply that every RNA was captured.

**Cellular resolution**

We use descriptions of cells, nuclei and libraries to distinguish individual fungal cells, individual host cells and bulk material. Ordinary RNA extraction from pooled material supports bulk. Conventional RNA-seq with no indication of individual cell measurements can support inferred bulk. Sparse or contradictory descriptions remain unknown.

**Strandedness**

We use an explicit description of whether the library preserves strand direction. A conclusion based on a kit or protocol is an inference. Paired-end layout alone does not establish strandedness.

**RNA enrichment**

We look for an explicit RNA selection or removal step. Starting from total RNA does not establish that it was sequenced without enrichment. If the method is ambiguous or incompatible across sources, we leave it unknown.

**cDNA priming**

Which primer started the first DNA copy of the RNA? We use a reported primer or a supported protocol inference marked I. Using oligo(dT) to capture RNA or random primers for PCR does not establish how the first DNA copy was made.

**Library amplification**

How was the DNA amplified? We show a method only when the archive names one in Library selection. A cDNA label alone does not specify amplification. Unknown means no method was identified in that field. You can see the original label in the run card.

The archive identifies an amplification method for 29,694 of 156,121 runs. It reports RT-PCR for 17,727, PCR for 9,071, random-primer PCR for 2,556, RACE for 339 and multiple displacement amplification for one. The remaining 126,427 runs are marked Unknown. This count reflects the archive field alone.

**Library protocol**

The library protocol describes how researchers prepared this library. It can explain the RNA selection, primers and amplification behind the shorter labels.

## Sequencing

**Read layout**

We use the archived experiment design and check the file and read summaries when available. A zero for complete pairs in one archive does not by itself establish single-end sequencing.

| View | Paired-end | Single-end | Unknown |
|---|---:|---:|---:|
| Default | 101,873 | 49,887 | 0 |
| All runs | 105,612 | 50,509 | 0 |

These counts describe the reported layout. A paired-end label alone cannot verify that both reads are available for every pair.

**Read type**

Read type describes the sequencing technology. We infer it from the platform and instrument recorded for this run. A study can use both technologies. We check the experiment linked to the run and leave the type unknown if the deposited data cannot be classified. Read layout tells you whether the library was sequenced from one end or both.

| View | Short-read | Long-read | Unknown |
|---|---:|---:|---:|
| Default | 151,759 | 0 | 1 |
| All runs | 156,120 | 0 | 1 |

**A + I** indicates an inference from archive evidence. The [SRR23032351 record](https://www.ncbi.nlm.nih.gov/sra/SRR23032351) lists a short-read instrument, but the file name and length summary leave the deposited read type uncertain. The run card and detailed CSV explain the decision. We preserve the original instrument, layout and counts.

**Platform · Instrument model**

We match the instrument to its platform and standardize spelling and model families. We use only the platform if the model cannot be determined. A paper that used several instruments must identify the relevant experiment to resolve a difference.

**Sequencing facility**

The facility that sequenced the RNA library. We check the experiment record, methods, supplements and acknowledgments. I marks a facility assigned through a matching group of libraries. We leave it unknown if the evidence cannot distinguish between providers or applies only to genome sequencing.

**Read count · Base count**

We prefer a usable positive total from the matching run. Read counts may refer to individual reads or records containing a pair. We compare like units before reporting a conflict. Base count totals sequenced bases. The card retains separate SRA statistics.

## Titles & descriptions

**Study title · Study description · Sample title · Sample description · Experiment title**

We match each title and description to the corresponding study, sample or experiment accession. An empty field can be filled from that same archive record. We keep study-wide details separate from individual sample measurements.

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

A direct match is sufficient for Yes with A. Some groups have both direct and inferred matches. The Duplicate run IDs badge applies to the full list, so it can carry I when Duplicate detected carries only A. Open the card to identify which links rely on inference.

## Records and downloads

The table CSV contains 41 fields. For Mutation type, Culture medium and Read type, the detailed CSV includes the value, badges, a note and linked sources. Filter Mutation type badges to exclude I alone when you want to omit WT assumptions. Duplicate detected is always Yes or No. The detailed CSV keeps the archived Sample strain separately from Scientific name – Strain. It includes strain badges and additional notes and links for the new paper matches. The detailed CSV preserves the original study grouping, record source and aliases. See the [NCBI definitions of BioProject and SRA study accessions](https://www.ncbi.nlm.nih.gov/sra/docs/sra-cloud-based-metadata-table/). Composition notes preserve the reasoning behind the badges. The detailed CSV retains the group representative, match evidence, notes, possible matches, and sources for both location fields. Four additional columns give the duplicate detection badges, the reason, inferred links and archive sources. The earlier labels remain in the [historical duplicate audit](Duplicate_audit.zip).
