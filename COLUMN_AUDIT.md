# Fungal RNA-seq column audit

## December 27, 2026 · Version 70

[Open the browser](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-70) · [See all 38 SeqOut fields](./SeqOut_fields.csv)

The menu offers **30 SeqOut columns** and **16 Additional information columns**. The other eight SeqOut fields are searchable in run details. The 14 default columns are unchanged.

### What do the three names mean?

Open a run and expand **Run, library & sample names**. General search still finds these values. The column picker and table CSV omit them because their meanings depend on the study.

| Field | What the name refers to | Example |
|---|---|---|
| [Run alias](https://ena-docs.readthedocs.io/en/latest/submit/reads/programmatic.html) | A label for the sequencing run. It can be a file name. | [SRR10246852](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-70&run=SRR10246852) uses `S_uvarum_REP3_17086_CGTACG_read1.fastq.gz`. |
| [Library name](https://www.ncbi.nlm.nih.gov/sra/docs/submitportal/) | The label for the material prepared for sequencing. It can include the treatment or replicate number. | [CRR013603](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-70&run=CRR013603) uses `cd56-0h-rep2`. |
| [Sample alias](https://ena-docs.readthedocs.io/en/latest/submit/samples/programmatic.html) | The name used for the biological sample in this submission. It can help match the sample to a paper. | [ERR11275694](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-70&run=ERR11275694) uses `Alternaria burnsii NCIM 1409 Day 1 Rep 1`. |

Use **Run accession** to identify a sequencing run and **Sample accession** to find its biological sample. Names can repeat across studies. **Library selection** and **RNA enrichment** still describe how the library was prepared.

### How often do these names overlap?

We compared the three fields across all 156,912 runs, including redundant copies and the ENA supplement. The catalog has 140,940 run aliases, 114,722 library names and 156,847 sample aliases.

Of the 114,721 runs with both a library name and a sample alias, 49,487 have exactly the same text in both fields. Ignoring case, spaces and punctuation brings that count to 50,200. A shared label alone cannot establish that two runs contain the same sequencing data.

We compared the records before and after this change. All 38 SeqOut fields kept their original values, displayed values and review status. The table export omits only the three names. The detailed export is unchanged.

## December 27, 2026 · Version 69

[Open the browser](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-70) · [Download the 38-field summary](./SeqOut_fields.csv)

Version 69 offered 33 SeqOut and 16 Additional information columns. We removed Organism counts and compared displayed values with version 68.

### Location review

Choose **SeqOut → Location** and **Additional information → Location evidence**. Select **Add filters → Additional information → Location evidence** to choose which sources to include. Select both columns for CSV export if you need to separate reported countries from estimates.

We want to know where researchers grew, treated or harvested the material for RNA. We keep a location already recorded for the sample. An archive entry can refer to the original collection, so it may not establish the later experiment site. For a blank entry we check the sample description, protocol, paper and supplementary files. In studies with several sites we look for the sample ID or experimental group.

If the site remains unclear, we use the country of the researchers credited with the experimental work, followed by the corresponding author’s affiliation. We label these estimates **Inferred**. When several countries remain plausible at the same level, the location stays blank. The location in the paper’s byline may differ from the lab or field site.

**Study country code** refers to a study contact, organization or SeqOut estimate. For [ERR12950665](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-70&run=ERR12950665), [ENA](https://www.ebi.ac.uk/ena/browser/view/ERR12950665) records Czechia (CZ). SeqOut estimates the United Kingdom (GB) for the study. The [paper](https://pubmed.ncbi.nlm.nih.gov/39791427/) describes a later culture without naming the site. We preserved the archive entry and explain the uncertainty on the run card. See the [UN country code list](https://unstats.un.org/unsd/methodology/m49/overview/) for two-letter codes.

| Location review | Default view · 152,536 | All runs · 156,912 |
|---|---:|---:|
| Previously blank | 103,412 | 104,975 |
| Estimated from an archive description or protocol | 112 | 112 |
| Reported in a publication table | 12 | 12 |
| Inferred from the paper’s experimental group | 181 | 197 |
| Inferred from experimental contributors | 12,254 | 12,424 |
| Inferred from the corresponding author or publication contact | 53,896 | 54,537 |
| Total newly filled | 66,455 | 67,282 |
| Still blank | 36,957 | 37,693 |
| Locations shown | 115,579 | 119,219 |

We retained 51,937 previously recorded locations, including 5,083 marked unverified. A location already supported by an earlier paper review remains available. We filled only blank or placeholder entries. We did not use a study code, a sequencing center or a strain’s original home to fill a missing experiment location.

Of 104,975 previous blanks, 55,304 had no archive location and 49,630 had an unspecified location. The other 41 involved conflicting sample identifiers, pooled samples or a website in the location field. Of the 37,693 remaining blanks, 23,976 have no eligible publication for this review, 7,481 suggest multiple countries at the same evidence level, 6,195 lack a usable site or affiliation and 41 remain on hold for record issues. Retracted publications were excluded as evidence.

### What the comparison means

Before filling gaps, 44,654 runs had both fields populated. Where both allowed a comparison, 34,272 matched and 6,295 differed. Another 4,087 pairs lacked enough support for comparison. The comparison includes 133 location codes inferred from named Korean cities or regions. We left ambiguous locations without a code.

After filling blanks, 94,079 comparable pairs agree and 10,970 differ. Another 51,863 rows have a blank, an uncertain entry or a location without a comparable country code. Agreement alone cannot verify where a sample was grown. Differences between a study contact and a sample are not automatically errors. The study field uses uppercase two-letter codes, including 65 conversions from three-letter codes. Original values remain in run details.

### How to inspect a decision

- [ERR1607753](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-70&run=ERR1607753) has an exact sample ID in [Supplementary Table S1](https://pubmed.ncbi.nlm.nih.gov/33750297/). The row identifies the country and the field sample.
- [SRR12342701](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-70&run=SRR12342701) belongs to a [fruiting trial](https://pubmed.ncbi.nlm.nih.gov/33868600/). The authors describe 110 samples selected for RNA analysis from that trial.
- [SRR14095774](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-70&run=SRR14095774) belongs to the human sample group in a [study with several experimental settings](https://pubmed.ncbi.nlm.nih.gov/34724829/). The hospital assignment uses the initials in the sample name. We did not extend it to the other groups.

We screened linked records by computer, including 4,649 article files and 19,583 supplementary files, then checked selected methods and ambiguous cases in context. We also checked available abstracts, contributor statements, corresponding author tags and affiliation records. Where an article identifies a correspondence contact but does not map the contact to a name, we use a shared country only if all mapped author affiliations support it. A publisher contact in PubMed can serve as a likely corresponding author. These are estimates. Automated matching may miss a location or associate a contributor with the wrong stage. The counts describe the reviewed snapshot.

We checked all 5,962,656 retained SeqOut cells against version 68. The 36 fields outside Location and Study country code had identical values and review statuses. All 86 fields in the detailed export retained the same values. The public browser includes source links and short reasons. The papers, supplementary files and full evidence records remain private.

## Earlier comparison · Version 68

[Open the browser](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-68) · [Current SeqOut fields](SeqOut_fields.csv) · [Catalog guide](README.md)

Version 68 offered **34 SeqOut columns and 15 Additional information columns**. All 14 default columns are unchanged. Open a run to see the identifiers, species and sequencing counts behind a table entry. General search still covers those values.

### What changed

The comparison covered all 156,912 published runs, including the 152,536 in the default view. We compared the 20 previous Additional information fields with all 39 retained SeqOut fields, including the five sample fields available only in run details. We also compared all 190 pairs within Additional information. These counts refer to the version 67 baseline, before filling 96 missing read counts.

| Previous column | What the comparison found | Where to find the values |
|---|---|---|
| Other study IDs | Of 73,291 runs with linked study IDs, 68,242 repeated IDs already in the source fields, including Study aliases. The other 5,049 had at least one more ID. | Follow the link under Study accession in a run. Archive links separates the BioProject, archive study and GEO series. |
| Other sample IDs | Of 151,850 runs with linked sample IDs, 1,634 only repeated an alias. The other 150,216 had at least one more ID. | Follow the link under Sample accession. Archive links keeps BioSample and archive sample IDs separate. |
| SRA sequencing records | 150,435 runs had both a Read count and an SRA record count. They differed in 6,752 runs. One SRA record can contain both reads of a pair. | Follow the link under Read count to Instrument and counts. |
| Complete read pairs in SRA | The SRA pair total differed from Read count in 60,319 of those 150,435 runs. In 793 runs SRA marked only some records as complete pairs. | Instrument and counts shows both SRA totals, including reported zeros. An empty field means the count was unavailable. |
| Reported fungal species | The list was identical to Scientific name in 133,807 runs. It differed in 17,765 runs and was empty in 5,340. In 3,440 runs it listed more than one fungus. | Open Composition. A link under Scientific name takes you there when the list differs. In the detailed CSV the existing header is **Species counted**. |

The table and regular CSV keep a single column for each main value. **Explanations → Export detailed CSV** still includes all 86 supporting fields plus the run accession. Use the run accession to join the files. The detailed CSV separates linked IDs by archive and carries both SRA counts.

For example, [SRR24223557](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-68&run=SRR24223557) keeps the selected sample accession and the different identifier found in the source material. In [ERR329079](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-68&run=ERR329079), several linked sample IDs reflect a pool. Across the catalog, 72 runs had different sample identifiers with the same prefix and six had different study identifiers with the same prefix. All 78 have a warning in their run cards. Check the evidence before treating two IDs as interchangeable. [ENA’s guide to accessions](https://ena-docs.readthedocs.io/en/latest/submit/general-guide/accessions.html) describes the types of records these IDs identify.

Where several fungi appear, read the species evidence before inferring which organisms contributed RNA. For example, the species list in 18 runs in [PRJNA810376](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA810376) names two fungi studied together. The specific collection stage matters for the sample composition.

### Which fields stayed in the menu

| Columns kept | What they add |
|---|---|
| Run archive | 141,358 runs appear in more than one archive. Study source identifies the source of the study record. An accession identifies a particular record. |
| Sample strain | Of 100,010 populated strain labels, 94,692 were absent from the scientific name. The strain filter remains available. |
| NCBI lineage | The submitted taxon’s ranks support comparisons across groups. A TaxID is a single identifier. |
| Sample composition and Composition evidence | One describes the number of fungal species or strains. The other identifies which sources support that interpretation. Organism counts in SeqOut refer to a study. |
| Fungal sample source | The material used for RNA extraction can differ from a recorded host or the original source of an isolate. |
| Run cellular resolution and Strandedness | A broad library source can include several cellular resolutions. Strandedness provides a specific result for 40,907 runs with the general RNA-seq assay label. |
| RNA enrichment, cDNA priming and Library protocol | Library selection can name a broad method such as cDNA. These fields separate the RNA fraction, the primers and the submitted protocol. |
| Authors and Linked papers | Authors are searchable by name. There were 17,034 runs with a linked publication and neither a study PMID nor a DOI, and 8,177 with several linked publications. |
| Duplicate status and Duplicate run IDs | These identify repeated sequencing data and the other runs in the group. Sharing a sample accession or alias is insufficient to establish a duplicate. |

### How we handled missing counts

**Read count** keeps the value reported by the selected source. **Base count** describes the combined sequence length in bases. An equal number in two fields does not establish that the fields use the same unit. We found 1,303 runs with SRA sequencing records and an empty Read count.

- **96** had a directly reported ENA read count for the same run and experiment, with a matching base total. We filled Read count and aligned Depth source and Depth unit in the detailed export. [SRR34492698](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-68&run=SRR34492698) is one example.
- **1,184** had a count for each read position in SRA. The card labels the sum **Inferred** and links to the source. The reported Read count stays empty. See [DRR023731](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-68&run=DRR023731).
- **23** lacked sufficient information to establish a positive read total. We kept the source values and left Read count empty.

After the update, **150,622** runs have a reported Read count. Of these, 148,551 appear in the default view. The 6,290 remaining blanks include the inferred totals and runs without usable archive counts. For [ERR12865542](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-68&run=ERR12865542), the card keeps ENA’s 696,128,302 reads, SRA’s 348,064,151 records and SRA’s pairing summary of zero. A zero in the summary alone cannot tell you whether the archive has both files.

### Checks

We compared exact values and values normalized for spacing and case, then examined identifier sets, count units, source roles and missing entries. For IDs we checked the primary accessions, canonical study accession, study aliases and sample alias. We compared the published fields before and after the change for all 156,912 accessions. No existing nonempty Read count or primary accession changed. All linked identifiers remained in the detailed export. The only changes to its 86 supporting fields were the source and unit for the 96 ENA fills. This was a metadata comparison using the saved source records. It did not recount reads in FASTQ files.

---

## Historical review · December 25, 2026

The review below describes the December 25 layout. Its counts and column names apply to that release. The older comparison files remain available for reproducibility.

25 December 2026 · [Open the browser](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261226-62) · [Additional column map](Additional_columns_audit.csv) · [Current source field summary](SeqOut_fields.csv) · [All 8,722 field comparisons](Column_pairs.tsv)

The browser opens with 14 columns and 152,740 runs. Choose from 54 SeqOut fields and 19 **Additional information** columns. This audit explains how the 89 original additional fields map to the current browser. It includes the latest duplicate decisions and preserves all original SeqOut values.

| Decision | Original fields | Menu options now |
|---|---:|---:|
| Keep individually, including one clearer name | 15 | 15 |
| Combine related information | 30 | 4 |
| Show supporting material in run details and detailed exports | 41 | 0 |
| Show a warning in the run only if needed | 3 | 0 |
| **Total** | **89** | **19** |

## Choosing a view

- **Compare runs** with the two column menus and **Export CSV**. Select Run accession if you plan to join files.
- **Check a finding** by opening a run and expanding the section shown below. The record includes source links, intermediate checks and separate taxonomy ranks.
- **Export the supporting fields** using **Explanations → Export detailed CSV**. This exports the run accession and 86 additional fields, under their original headings, for the current search and filters. The column checkboxes do not limit this file. Join files by `run_accession`. A full export is large, so try one study first.

## Why these fields changed

| New column | What it combines | How to interpret it |
|---|---|---|
| NCBI lineage | 22 ranks and named clades | The submitted taxon’s lineage, with ranks labeled. All 22 filters stay available. Use Reported fungal species for members of a mixture. |
| Linked papers | Composition and library references, cross-checked against the existing citation index | Each citation appears once, in the same order as Authors. A link may apply to the study as a whole. Open the run to check which paper supports each claim. |
| Other study IDs | BioProject, archive study and GEO series | Distinct additional accessions for the study. |
| Other sample IDs | BioSample and archive sample | Distinct additional accessions for the sample. |

### When a run shows a warning

Open a run for any differences in reported base totals and unexplained differences between ENA reads and SRA spots. The browser accounts for the number of spots with mates, including partially paired runs. It also flags unusually long estimated reads or a description that mentions long reads for a short-read instrument. A missing count alone does not trigger a warning.

Across all 157,116 accessions, 818 runs have at least one warning. Three original fields supply these notices. They no longer appear as columns, search fields or filters.

### Linked papers

In the default view, 106,811 runs have a linked paper and 8,677 have more than one. The browser links runs to papers 115,519 times in total. Both the composition and library fields contain URLs for 94,047 runs. The URLs differ in 10,927 cases. Different URLs can point to the same article, so the browser uses publication identifiers to combine citations.

### Similar fields that answer different questions

- **Sample composition** describes how many fungal species and strains the evidence supports. **Reported fungal species** lists the fungi. The list contains multiple names in 3,417 runs. One listed species alone cannot establish purity.
- **Sample strain** comes from the submitter. The NCBI strain appears in the lineage. Of 10,424 runs with an NCBI strain, 4,369 lack a submitted strain. The species list and the NCBI species rank differ in 7,382 runs, including blanks, mixtures and differences in naming.
- **Library selection** can refer to more than one step of library preparation. **RNA enrichment** identifies the selected RNA fraction. **cDNA priming** describes how copying began. Each of the 34 selection labels has a fixed explanation and amplification description in this catalog. Those descriptions remain on hover and in run details.
- **SRA spots** and the SeqOut read count differ in 6,361 of the 143,967 runs with positive counts in both fields. Another 5,384 have positive spots without a positive displayed read count. Each paired spot can contain two reads. Use **SRA spots with mates** to check that distinction.
- **Duplicate status** reports the decision for each run. **Duplicate run IDs** lists confirmed matches. The run details keep possible matches separate.

## What the 54 SeqOut fields mean

This catalog’s original export joins 29 run, sample and experiment fields, 15 study and publication fields, and 10 linked archive and study fields. The total of 54 describes this joined export. Individual SeqOut tables and other queries can have different schemas. [See the exact headers and browser labels](SeqOut_fields.csv), including the empty `disease` column.

The full audit covers 157,116 distinct run accessions, including 156,701 from SeqOut and 415 supplementary ENA records. The default view contains 152,740 SeqOut runs. It hides redundant copies and the ENA supplement. Distinct accessions can represent the same sequencing data.

## Duplicate decisions

| Duplicate status | Default view | All accessions |
|---|---:|---:|
| Unique | 148,844 | 149,254 |
| Duplicate - Representative | 3,709 | 3,710 |
| Duplicate - Redundant | 0 | 3,965 |
| Unverified | 187 | 187 |
| **Total** | **152,740** | **157,116** |

Each confirmed group has one representative. All other accessions in that group are redundant. **Unique** means no duplicate was found in the available comparisons. **Unverified** means the evidence was insufficient to decide. A shared strain, sample or experiment alone does not establish that two runs contain the same sequencing data.

## Run archive update

The table and both exports report all matching archives for an accession. We matched `sra_runs.accession`, `ena_experiments.run_accession`, `dra_runs.accession` and `gsa_experiments.run_accession` in the saved SeqOut tables. In the default view, 134 runs have an SRA accession without a matching SRA experiment. The original metadata source remains in the run details.

There are five distinct combinations in the default view and eight in the expanded view. The archive menu counts each accession once per archive. Among 415 supplementary records, 23 also have an SRA accession and 392 have the ENA supplement label.

## How we checked the columns

During the original menu update, all 8,484,264 source values matched the raw export, including empty cells. The original audit also confirmed that all 22,467,588 values across the 143 fields were preserved during that layout change. We recalculated the counts and field comparisons below after updating the duplicate decisions.

The [pairwise file](Column_pairs.tsv) covers 4,806 comparisons against SeqOut and 3,916 among the additional fields. We compared text values after trimming outer whitespace, preserving case and punctuation. The counts refer to all runs except **identical_default**, which uses the default view. **both_nonblank** counts pairs where both values are present. **identical_nonblank** counts equal, present values. **only_one_filled** counts runs with exactly one value present. Explicit labels such as Unknown count as filled. Two fields can match frequently because both say Unknown, so we checked the meanings and the underlying relationships as well.

## All 89 original fields

Each heading below also names the section to expand in a run. **Filled** counts default runs with a nonempty value, including explicit unknowns. **Details** means the field remains in the run and the detailed CSV. The [column map](Additional_columns_audit.csv) includes distinct counts and coverage for both the default view and all accessions.

### Composition

| # | Original field | Filled | Decision | Reason |
|---:|---|---:|---|---|
| 1 | Sample composition | 152,740 | Keep | Shows how many fungal species and strains the evidence supports. A name alone cannot establish this. |
| 2 | Species counted | 147,433 | Rename as Reported fungal species | Lists the fungal names used for filtering. In 3,417 runs, the list includes multiple fungi. The submitted name may omit members of a mixture. |
| 3 | Fungal sample source | 152,740 | Keep | Describes the material used for RNA extraction. The original isolate’s host can differ from that material. |
| 4 | Sample source evidence | 152,740 | Details | The text and source links explain the sample source assignment. They are most useful beside the run. |
| 5 | Composition evidence | 152,740 | Details | The supporting passage explains the composition label. The table retains the evidence badges and the evidence filter stays available. |
| 6 | Species evidence | 22,091 | Details | Keeps justification for the species list and any nonfungal context together with the run. |

### Library preparation

| # | Original field | Filled | Decision | Reason |
|---:|---|---:|---|---|
| 7 | Run cellular resolution | 152,740 | Keep | Distinguishes cell-level and pooled measurements for this run. The SeqOut single-cell fields describe the study. |
| 8 | Strandedness | 152,740 | Keep | Strand information is independent of the assay name and can affect reuse. |
| 9 | Library selection explained | 152,740 | Details | All 34 selection labels have one explanation apiece. Hover over Library selection or open the run. |
| 10 | RNA enrichment | 152,740 | Keep | Describes the RNA fraction selected. Library selection can instead describe copying RNA or amplifying DNA. |
| 11 | Enrichment source | 152,740 | Details | Identifies the evidence for the enrichment decision and belongs beside the explanation. |
| 12 | cDNA priming | 152,740 | Keep | The evidence identifies the first-strand primer for 21,269 runs, including 9,194 labeled simply cDNA. [Review the evidence](./cDNA_priming_audit.zip). |
| 13 | Amplification | 152,740 | Details | Each of the 34 selection labels maps to one amplification description. Hover over Library selection for that description. |
| 14 | Run assay evidence | 152,740 | Details | Provides the basis for the cellular resolution call. Keep the underlying wording with the run. |
| 15 | Strandedness evidence | 152,740 | Details | Explains the strand assignment, including uncertainty, alongside the result. |
| 16 | Enrichment evidence | 152,740 | Details | Supplies the reasoning and links behind RNA enrichment. |
| 17 | Selection evidence | 1,764 | Details | Documents how the archive’s broad selection label was interpreted. |
| 18 | Prep clues in archive | 152,740 | Details | An archive clue is an intermediate observation. The enrichment assessment considers all available sources. |
| 19 | Archive evidence | 61,561 | Details | Identifies the record supporting the archive clue. |
| 20 | Library protocol | 76,709 | Keep | Protocol wording can identify kits or steps that the short method labels omit. |

### Publications

| # | Original field | Filled | Decision | Reason |
|---:|---|---:|---|---|
| 21 | Authors | 106,811 | Keep | A byline identifies contributors and supports author search. SeqOut’s journal and article IDs serve different purposes. |
| 22 | Composition publication | 106,811 | Merge into Linked papers | Show each linked citation once. The original URL used for composition stays in the detailed record. |
| 23 | Composition article accession | 96,059 | Details | Records the accession used to connect a paper with the sample. It helps check the link. |
| 24 | Article assessment | 152,740 | Details | Describes how the article was assessed for this run. A linked paper alone does not verify the sample. |
| 25 | Methods check | 152,740 | Details | Reports the status of the methods review, separate from the biological result. |
| 26 | Methods comparison | 81,904 | Details | Text matches can refer to other samples in a study. Keep them available for inspection. |
| 27 | Prior library review | 152,740 | Details | Preserves the earlier assessment for comparison with the current one. |
| 28 | Reviewed library prep | 10,397 | Details | A paper-based assessment can apply to one study arm. The current enrichment column incorporates the applicable evidence. |
| 29 | Library paper notes | 35,856 | Details | Review notes explain the interpretation of the library methods. |
| 30 | Library paper section | 33,242 | Details | Identifies the location of a methods passage in the linked article. |
| 31 | Library article | 94,047 | Merge into Linked papers | Keep a different library paper when it has a distinct identifier. Preserve the original URL and role in the detailed record. |
| 32 | Library article accession | 79,977 | Details | Records which accession links the library paper to the study or sample. |
| 33 | Library platform evidence | 58,668 | Details | Documents the platform mentioned in the paper. The instrument and platform columns show the run-level result. |
| 34 | Paper vs. archive | 19,669 | Details | Preserves the comparison of the paper and archive, including disagreements. |
| 35 | Library study signal | 22,845 | Details | A phrase in study methods may describe a different library. Keep the clue in context. |

### Archive links

| # | Original field | Filled | Decision | Reason |
|---:|---|---:|---|---|
| 36 | Linked BioProject | 13,664 | Merge into Other study IDs | Collect extra BioProject accessions with other study IDs. Each distinct identifier remains available. |
| 37 | Linked archive study | 56,158 | Merge into Other study IDs | Group archive study accessions with related project IDs. Repeated IDs appear once. |
| 38 | Linked BioSample | 10,919 | Merge into Other sample IDs | Group additional BioSample accessions with archive sample IDs. Keep study and sample identifiers separate. |
| 39 | Linked archive sample | 138,838 | Merge into Other sample IDs | Retain archive sample accessions even when the run already has a different BioSample ID. |
| 40 | Linked GEO series | 1,201 | Merge into Other study IDs | Includes distinct GEO series IDs alongside the project and study IDs. |
| 41 | Sample strain | 98,560 | Keep | The submitter’s strain designation may be absent from the formal taxonomy. Both sources remain available. |
| 42 | Run archive | 152,740 | Keep | Lists every SeqOut archive that indexes the accession. The primary metadata source remains in the run details. |
| 43 | Metadata sources | 152,740 | Details | Lists other databases consulted for verification. They need not be the primary run archive. |
| 44 | Review notes | 13,400 | Details | Keeps exceptions and review comments with the record. |
| 45 | Correction basis | 16,038 | Details | Explains supported corrections. Original values and reasons also remain available in the run view. |

### Instrument and counts

| # | Original field | Filled | Decision | Reason |
|---:|---|---:|---|---|
| 46 | Instrument family | 152,740 | Details | Each of 58 instrument labels maps to one of 36 families. Use the Instrument filter for families or the SeqOut model for detail. |
| 47 | Instrument note | 1,173 | Details | Explains exceptions in the model names. The table retains the model itself. |
| 48 | Read check | 152,740 | Warning only | Show a warning in the run only if the estimated length or read description needs review. |
| 49 | Read evidence | 152,740 | Warning only | Explain the issue next to the warning. Omit routine confirmations. |
| 50 | Depth source | 149,713 | Details | Keep the archive name alongside the original measurements. |
| 51 | Depth unit | 149,713 | Details | Identify whether the archive reports ENA reads or SRA spots. |
| 52 | SRA spots | 149,636 | Keep | SRA spots can differ from read counts. They can also be available when the SeqOut count is missing. |
| 53 | SRA spots with mates | 149,636 | Keep | Identifies how many spots have mates. Layout alone cannot give this number. |
| 54 | Depth comparison | 152,740 | Warning only | Show any unexplained difference in the run with the archive counts and units. |
| 55 | Date source | 152,740 | Details | Describes the origin of the release date. The date itself stays in SeqOut. |

### Taxonomy

| # | Original field | Filled | Decision | Reason |
|---:|---|---:|---|---|
| 56 | Kingdom | 152,740 | Merge into NCBI lineage | All default records have the same kingdom. The lineage still identifies it. |
| 57 | Subkingdom | 148,809 | Merge into NCBI lineage | Only one subkingdom appears where assigned. Missing ranks stay blank in detailed exports. |
| 58 | NCBI phylum | 152,433 | Merge into NCBI lineage | Place the phylum in the lineage with the other named ancestors. The phylum filter remains available. |
| 59 | Subphylum | 150,899 | Merge into NCBI lineage | Show subphylum only where NCBI assigns one. |
| 60 | Class | 151,887 | Merge into NCBI lineage | Keep class in rank order within the lineage. |
| 61 | Subclass | 48,238 | Merge into NCBI lineage | Use the rank label to distinguish subclass from class wherever available. |
| 62 | Order | 151,642 | Merge into NCBI lineage | Retain order as a named level of the lineage. |
| 63 | Suborder | 9,814 | Merge into NCBI lineage | Suborder applies to a subset of runs and fits between order and family. |
| 64 | Superfamily | 86 | Merge into NCBI lineage | Displays the superfamily when the archive provides one. |
| 65 | Family | 150,560 | Merge into NCBI lineage | Keep family with the other named ancestors. |
| 66 | Subfamily | 122 | Merge into NCBI lineage | Displays the subfamily when the archive provides one. |
| 67 | NCBI genus | 152,001 | Merge into NCBI lineage | Keep the genus assigned by NCBI alongside the species or broader taxon. |
| 68 | Subgenus | 9,735 | Merge into NCBI lineage | Show subgenus only where the record supplies one. |
| 69 | Section | 1,634 | Merge into NCBI lineage | Section provides intermediate detail for some genera. |
| 70 | Species group | 12,080 | Merge into NCBI lineage | A species group is broader than a species. Label its rank explicitly. |
| 71 | NCBI species | 150,834 | Merge into NCBI lineage | Keep the submitted species-rank ancestor. Reported fungal species can include several taxa or reflect different names. |
| 72 | Subspecies | 80 | Merge into NCBI lineage | Retains the subspecies rank where available. |
| 73 | Variety | 156 | Merge into NCBI lineage | Retains the variety rank where available. |
| 74 | Form | 103 | Merge into NCBI lineage | Retains the form and its rank where available. |
| 75 | Forma specialis | 1,989 | Merge into NCBI lineage | Label this specialized rank separately from form within the lineage. |
| 76 | NCBI strain | 10,424 | Merge into NCBI lineage | Preserve the NCBI strain even when the submitter’s strain label is absent or different. |
| 77 | Isolate | 1 | Merge into NCBI lineage | Keeps the NCBI isolate in the lineage where available. |
| 78 | Named clades | 152,740 | Merge into NCBI lineage | Show named clades together at the end of the lineage, separate from the ranked ancestors. |

### Duplicates

| # | Original field | Filled | Decision | Reason |
|---:|---|---:|---|---|
| 79 | Duplicate run IDs | 3,709 | Keep | Lists all other accessions in the confirmed duplicate group, including copies hidden by default. |
| 80 | Duplicate status | 152,740 | Keep | Shows whether the run is unique, represents a duplicate group, is a redundant copy or remains unverified. |
| 81 | Representative | 3,709 | Details | Identifies the accession selected to represent a confirmed duplicate group. |
| 82 | Group size | 3,709 | Details | Counts every accession in the confirmed group, including this run. |
| 83 | Match evidence | 152,740 | Details | Identifies the evidence used to check for duplicate sequencing data. |
| 84 | Audit notes | 571 | Details | Explains exceptions and limitations of the duplicate check. |
| 85 | Possible matches | 180 | Details | Lists related accessions that could not be confirmed as duplicates. These links do not count toward group size. |
| 86 | NCBI RunHash | 149,330 | Details | A technical fingerprint supports duplicate checks. Retain the exact value for reproducibility. |
| 87 | NCBI ReadHash | 149,330 | Details | The read fingerprint serves a different check from RunHash. Both remain available for verification. |
| 88 | submitted MD5 | 20,533 | Details | Submitted file checksums identify specific files. Keep them together with the file information. |
| 89 | submitted bytes | 20,533 | Details | Submitted file sizes measure storage in bytes. SeqOut base counts measure sequence length. |
