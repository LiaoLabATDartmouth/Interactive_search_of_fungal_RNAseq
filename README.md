# Fungal short-read RNA-seq

**[Open the live browser](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-71)** · [Download the duplicate audit](./Duplicate_audit.zip) · [Download the browser for offline use](https://github.com/LiaoLabATDartmouth/Interactive_search_of_fungal_RNAseq/raw/refs/heads/main/Explore_Fungal_RNAseq.html) · Updated December 27, 2026

The default view contains **152,536 SeqOut runs** across **18,327 distinct study accession values**, including 102,466 paired-end and 50,070 single-end runs. This catalog covers fungal short-read RNA sequencing, including bulk, single-cell and mixed samples. All primary taxonomic IDs fall under Fungi. The evidence for a fungal contribution varies by sample. Open a run for the source links, archive fields and supporting evidence.

The **Duplicate status** filter shows all four categories as soon as you open it. The counts include hidden copies and supplementary ENA runs matching the other filters. Choosing a category reveals its matching runs. [See how the duplicate audit works](#how-duplicates-were-classified).

**Unverified** has a separate meaning in each field. Under **Sample composition**, we couldn’t determine the number of fungal species. Under **Duplicate status**, we found a possible match with another run, but the comparison was inconclusive. Elsewhere, **Unknown** indicates insufficient evidence for an assessment. Missing archive labels and instrument models retain **Unspecified**.

## December 27, 2026 update

The [field summary](./SeqOut_fields.csv) includes all 156,912 accessions. The default view hides redundant copies and the separate ENA supplement. The table and CSV use the same corrected values. Open a run to see the original SeqOut entry, the reason for a change and the available sources.

### What does the purple Inferred badge mean?

**Inferred** means we interpreted the evidence to assign a value. For example, a study can describe measuring cells together without calling it bulk RNA-seq. **Paper** and **Archive** identify sources and can appear alongside **Inferred**. Click a run to see the supporting details.

The table and filters show **Bulk RNA-seq** with a purple **Inferred** badge. The CSV keeps the original category **Bulk RNA-seq - Inferred**.

### What do the three names mean?

Open a run and expand **Run, library & sample names**. General search still finds these values. The column picker and table CSV omit them because their meanings depend on the study.

| Field | What the name refers to | Example |
|---|---|---|
| [Run alias](https://ena-docs.readthedocs.io/en/latest/submit/reads/programmatic.html) | A label for the sequencing run. It can be a file name. | [SRR10246852](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-71&run=SRR10246852) uses `S_uvarum_REP3_17086_CGTACG_read1.fastq.gz`. |
| [Library name](https://www.ncbi.nlm.nih.gov/sra/docs/submitportal/) | The label for the material prepared for sequencing. It can include the treatment or replicate number. | [CRR013603](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-71&run=CRR013603) uses `cd56-0h-rep2`. |
| [Sample alias](https://ena-docs.readthedocs.io/en/latest/submit/samples/programmatic.html) | The name used for the biological sample in this submission. It can help match the sample to a paper. | [ERR11275694](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-71&run=ERR11275694) uses `Alternaria burnsii NCIM 1409 Day 1 Rep 1`. |

Use **Run accession** to identify a sequencing run and **Sample accession** to find its biological sample. Names can repeat across studies. **Library selection** and **RNA enrichment** still describe how the library was prepared.

### Find a location and check its source

Choose **SeqOut → Location** and **Additional information → Location evidence**. Select **Add filters → Additional information → Location evidence** to choose which sources to include. Select both columns for CSV export if you need to separate reported countries from estimates.

We want to know where researchers grew, treated or harvested the material for RNA. We keep a location already recorded for the sample. An archive entry can refer to the original collection, so it may not establish the later experiment site. For a blank entry we check the sample description, protocol, paper and supplementary files. In studies with several sites we look for the sample ID or experimental group.

If the site remains unclear, we use the country of the researchers credited with the experimental work, followed by the corresponding author’s affiliation. We label these estimates **Inferred**. When several countries remain plausible at the same level, the location stays blank. The location in the paper’s byline may differ from the lab or field site.

**Study country code** refers to a study contact, organization or SeqOut estimate. For [ERR12950665](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-71&run=ERR12950665), [ENA](https://www.ebi.ac.uk/ena/browser/view/ERR12950665) records Czechia (CZ). SeqOut estimates the United Kingdom (GB) for the study. The [paper](https://pubmed.ncbi.nlm.nih.gov/39791427/) describes a later culture without naming the site. We preserved the archive entry and explain the uncertainty on the run card. See the [UN country code list](https://unstats.un.org/unsd/methodology/m49/overview/) for two-letter codes.

Across 156,912 runs, we preserved all 51,937 existing locations and filled 67,282 blanks. Of the new entries, 66,961 are estimates from affiliations. A further 37,693 runs lack a location. The [audit summary](./COLUMN_AUDIT.md) explains the evidence and the counts for the default view.

### Where to find related columns

The **SeqOut** menu groups sequencing details, accessions, titles and descriptions, sample details, and study and publication fields. **Study title**, **Study description**, **Sample title**, **Sample description** and **Experiment title** appear together. We removed **Organism counts**, a study total.

**Additional information** groups sample characteristics and taxonomy, RNA and library preparation, publications, archive links and duplicate records. The CSV follows the same order.

### Where to find linked IDs, species and SRA counts

The table offers **30 SeqOut columns and 16 Additional information columns**. The default view still has 14. Open a run to follow the links next to related values.

| In the run card | Follow the link to |
|---|---|
| Study accession or Sample accession | **Archive links** for other study, project and sample identifiers |
| Scientific name | **Composition** when the list of reported fungi differs from the submitted name |
| Read count | **Instrument and counts** for SRA sequencing records and the number with both reads |

General search still finds the supporting values. Choose **Explanations → Export detailed CSV** to download them. **Run archive** stays in the menu and filters because a run can appear in multiple archives. **Study source** describes the study record.

We filled 96 missing read counts from ENA. For 1,184 other runs, the card shows a separate total labeled **Inferred** from the counts for each read position in SRA. [Read the column audit](COLUMN_AUDIT.md) for the comparison of all 20 previous Additional information fields.

### Where to find the five less common sample fields

Click a run accession and expand **Sample & experiment**. The five fields below remain searchable and retain their original values and evidence in the run card. They no longer appear in the column menus, results table or its CSV export. The 14 default columns are unchanged.

| Field | Default view (152,536 runs) | All runs (156,912) |
|---|---:|---:|
| Host | 18,255 (11.97%) | 18,545 (11.82%) |
| Tissue type | 10,665 (6.99%) | 11,138 (7.10%) |
| Cell type | 11,700 (7.67%) | 12,075 (7.70%) |
| Disease | 0 (0.00%) | 0 (0.00%) |
| Developmental stage | 2,066 (1.35%) | 2,162 (1.38%) |

These percentages use the current public catalog and exclude empty entries and placeholders such as “missing” or “Not applicable.” A filled value may still be unconfirmed. The [field summary](./SeqOut_fields.csv) counts all nonempty entries, including placeholders. An empty Disease field means the catalog has no displayed value for that run.

### Can a cultured sample have a host?

Yes. [NCBI defines Host as the natural host of the sampled organism](https://www.ncbi.nlm.nih.gov/biosample/docs/attributes/). **Fungal sample source** tells you what the researchers collected for RNA extraction. **Sample composition** counts the fungal species and strains that contributed RNA. A plant or animal does not add a fungal species. A second fungus counts only when there is evidence it contributed RNA.

- [SRR12379300](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-71&run=SRR12379300) lists wheat as the host. The [study methods](https://pmc.ncbi.nlm.nih.gov/articles/PMC10658818/) describe harvesting the fungus from liquid culture for RNA extraction.
- The same soybean host appears on 21 runs. The library labels and [study methods](https://pmc.ncbi.nlm.nih.gov/articles/PMC13170202/) distinguish 18 infected plant samples, including [SRR33699582](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-71&run=SRR33699582), from three inferred culture controls, including [SRR33699602](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-71&run=SRR33699602).
- [SRR15068242](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-71&run=SRR15068242) has conflicting descriptions of the material collected. Its RNA source remains **Unknown**. The run card shows both statements.

We cross-checked the three fields by computer across all 156,912 public runs, including redundant copies and the ENA supplement. We reviewed individual study groups and added source notes for 702 runs. We could assign 235 previously unknown RNA sources, including 60 marked **Inferred**. Five runs gained an inferred strain count. Host names alone never determine either classification.

We filled 1,702 blank Host fields from linked archive records, updated one host name and cleared 5,222 entries that used placeholders, described materials or settings, or reported no host. Original SeqOut values remain available in run details. Where the archive supplies another label, open the source links to compare records.

### Comparing the evidence for a run

Open a run and select a field in the comparison panel. The numbered entries show what each source reported. Quotation marks identify original values or short excerpts. An ellipsis marks omitted text. We label summaries and explain why the catalog uses a value or leaves it unconfirmed. The sources may disagree, use different units or describe different parts of a study.

- [ERR4315149](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-71&run=ERR4315149) shows a sample location that the archive and supplementary tables report differently. The catalog keeps the archive entry visible and marks it unconfirmed.
- [SRR15276873](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-71&run=SRR15276873) shows why we changed the study country code using the [GEO contact record](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE180992).
- [ERR12865542](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-71&run=ERR12865542) shows two read files listed by ENA and a zero in the SRA field for records containing both reads. That zero alone cannot establish whether a file is missing.

See [Location and its source](#find-a-location-and-check-its-source) for the difference between a sample location and the study country code.

We removed 16 study statistics and nested archive fields from the menus, search, run details and exports. The original values for the retained fields are preserved. The last column of the field summary compares displayed values with version 64.

### Other catalog changes

- **Assay type and strandedness.** [ENA defines ssRNA-seq as strand-specific RNA sequencing](https://github.com/enasequence/webin-xml/blob/master/src/main/resources/uk/ac/ebi/ena/sra/schema/SRA.experiment.xsd#L43-L46). The assay is RNA-seq. Strandedness is reported separately. The sources support this assay for 3,553 runs, including [seven libraries described in the paper](https://pubmed.ncbi.nlm.nih.gov/41174887/). Where the protocol contradicts the strand label, the assay is still RNA-seq and strandedness stays Unknown.
- **Library source.** A [sample sheet](https://www.ebi.ac.uk/biostudies/files/E-MTAB-6825/E-MTAB-6825.sdrf.txt) and [study methods](https://discovery.ucl.ac.uk/id/eprint/10068059/1/Saint_et_al_accepted_manuscript.pdf) distinguish the single-cell wells from 780 controls containing extracted RNA. [A second paper](https://pubmed.ncbi.nlm.nih.gov/36719232/) describes 12 additional bulk libraries. All 792 use Transcriptome as their library source.
- **Complete read pairs.** SRA counts a pair as one sequencing record. A complete pair means both reads are present. When SRA lists both reads for only some records, the layout explanation gives the actual counts. A paired-end label alone cannot confirm the contents of the files.
- **Paper links.** The catalog removes 877 unsupported associations between a paper and a run, adds 101 matched associations and corrects three bylines. The paper links in the run details explain the basis for the updated additional information. The catalog marks interpretations from a study group as Inferred.
- **Scope.** We excluded 203 runs. The following sources explain these decisions.

| Reason for exclusion | Runs | Studies |
|---|---:|---|
| DNA marker surveys | 140 | [Study 1](https://pubmed.ncbi.nlm.nih.gov/39318436/), [Study 2](https://doi.org/10.1016/j.ecolind.2023.110224), [Study 3](https://pubmed.ncbi.nlm.nih.gov/38674498/), [Study 4](https://doi.org/10.1007/s40333-024-0009-z) |
| Host controls without fungi | 24 | [Study 1](https://pubmed.ncbi.nlm.nih.gov/37275245/), [Study 2](https://pubmed.ncbi.nlm.nih.gov/38799130/), [Study 3](https://pubmed.ncbi.nlm.nih.gov/41033679/) |
| Synthetic RNA standards | 20 | [Study 1](https://pubmed.ncbi.nlm.nih.gov/36971106/), [Study 2](https://pubmed.ncbi.nlm.nih.gov/35041803/) |
| Companion barcode libraries | 17 | [Study 1](https://pubmed.ncbi.nlm.nih.gov/38238840/), [Preprint](https://pubmed.ncbi.nlm.nih.gov/37790443/) |
| Nonfungal RNA | 2 | [Study](https://pubmed.ncbi.nlm.nih.gov/22722195/) |

Earlier review sections below preserve the counts from December 26 or the date stated in each section. For current totals use the browser or its CSV export.

## December 26 field audit

We checked all **54 SeqOut fields** across **157,115 run accessions**, including hidden records. The [current field summary](./SeqOut_fields.csv) covers the 38 retained fields. Open a run for the original values and the reasons behind gray and amber cells. The archives sometimes confirm only part of a record. For example, we may be able to verify an experiment ID without confirming every attribute in an embedded archive record. That field stays gray.

- We removed an unrelated paper from 139 yeast runs. The correct [yeast paper](https://pubmed.ncbi.nlm.nih.gov/37490041/) uses **GSE224833**. The other paper referred to **GSE22483**.
- For 39 libraries in [PRJNA957595](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA957595), the supplementary table and individual BioSample titles agree. The run archives link all 60 libraries to the same ID. We show the 39 individual IDs as catalog corrections and preserve the shared ID in each explanation. [See an example](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-71&run=SRR24223557).
- We excluded [ERR15934722](https://www.ebi.ac.uk/ena/browser/view/ERR15934722) because the sample and project records identify genomic DNA.
- For [PMID 40288644](https://pubmed.ncbi.nlm.nih.gov/40288644/), we replaced a mismatched attachment with the [journal supplement](https://ars.els-cdn.com/content/image/1-s2.0-S0021925825003886-mmc1.docx). Table S3 identifies the yeast strains.

**Study source** names the archive associated with a study. We confirmed 153,914 populated values. Another 70 lack enough evidence and 3,131 records have no value in this field. **Run archive** lists the archives that carry the run accession.

## How duplicates were classified

A run ID identifies a set of sequencing reads in an archive. For example, sequencing the same RNA sample twice can produce different reads. Both runs can be unique, even though they came from one sample. Uploading the same set of reads under two IDs creates a duplicate. Counts of unique runs do not establish the number of independent biological samples.

| Duplicate status | Default view | All accessions | What it means |
|---|---:|---:|---|
| Unique | 148,850 | 149,260 | We found no evidence that another run in this catalog contains the same reads. |
| Duplicate - Representative | 3,709 | 3,710 | This run represents a group of matching runs. It has at least one redundant copy. |
| Duplicate - Redundant | 0 | 3,965 | This run repeats the representative’s reads. The default view hides this copy. |
| Unverified | 180 | 180 | Another run may contain the same reads, but the records disagree or only some files match. |
| **Total** | **152,739** | **157,115** | |

The browser hides redundant copies and all 415 supplementary ENA runs by default. Four supplementary runs are also redundant. One group contains only supplementary runs. The **Duplicate status** filter includes the representative and its copy. All 180 unverified runs stay visible in the default view.

We verified the 3,710 groups and all 7,675 member lists. Each group contains exactly one representative, and every member links back to the others. There are 255 more redundant copies than representatives because some groups have three to five members. Some matches rely on inferred read reuse. Quality scores and file formats can differ.

The audit preserved the previous representatives. For new groups, we preferred an accession in the SeqOut catalog, then one with a read count and base count, then the earliest release date. The accession breaks any remaining tie. This choice helps keep comparisons consistent across updates. It doesn’t establish which laboratory produced the original data.

### What happened to the 740 runs marked Review?

We assigned 562 of the 740 runs to duplicate groups. Of those, 274 became representatives and 288 were redundant. The remaining 178 became Unverified. Each count below refers to runs, so a pair of previously flagged accessions can contribute two runs.

| Evidence for the decision | Runs previously marked Review |
|---|---:|
| The NCBI read fingerprint, layout, positive spot and base totals, read length statistics and counts for each base or instrument color agreed. We found no conflicting sample labels in these comparisons. | 470 |
| All submitted files matched by checksum and byte count. | 77 |
| The alignment file (BAM) matched by checksum and size. The extra file was its index. | 9 |
| Both NCBI fingerprints, BioSample ID, read lengths, SOLiD color totals and ENA counts agreed. | 6 |
| Evidence remained inconclusive. | 178 |
| **Total** | **740** |

For the first 470 runs, we inferred that the same reads were reused. File formats and quality scores may differ. We compared archive records without downloading the sequencing files. Check **Match evidence** and **Audit notes** in a run’s details before choosing a file for analysis.

The version 52 recheck of 781 previously unverified runs found no duplicate for 756, kept 3 as representatives, hid 15 as redundant copies and left 7 unverified. A wider comparison found 60 more representatives, 66 redundant copies and 2 possible matches. The default table dropped from 153,109 to 152,740 runs at that time.

### Why 180 runs remain unverified

In version 56 we inspected all 187 previously unverified runs. Seven had no candidate duplicate. We moved them to **Unique** and preserved a warning in their details. Four lacked file checksums. Three had a checksum for only one file in a pair, and none of those checksums matched another run. The archive reported all seven as unavailable. This limits what we could verify. These seven were already visible, so the default total stays the same.

The remaining 180 runs form 90 possible pairs. In 89 pairs an NCBI read fingerprint matched, but another part of the comparison raised a question. In one pair only part of the file set matched. Each run links to its counterpart under **Possible matches**.

| Reason for uncertainty | Pairs | Runs |
|---|---:|---:|
| One record stores SOLiD instrument color codes and the other stores DNA bases. We could not compare their totals directly. | 47 | 94 |
| Sample descriptions disagree about the organism, isolate, material or treatment. | 36 | 72 |
| The records disagree about single-end versus paired-end sequencing. | 5 | 10 |
| One record has an extra file. | 1 | 2 |
| Read length statistics disagree. | 1 | 2 |
| **Total** | **90** | **180** |

[Download the duplicate audit](./Duplicate_audit.zip) and search **Duplicate_decisions.tsv** for an accession. The file records the representative, group members, possible matches and reason for each decision. **Decision_changes.tsv** links the seven new decisions to their previous records. Use the evidence IDs to find the supporting archive records in **Duplicate_evidence.tsv**. **Duplicate_links.tsv** lists the links used to connect group members. **Read_comparisons.tsv** documents the additional checks for possible matches that shared a read fingerprint.

To see both sides of a match, [compare duplicate runs](#compare-duplicate-runs).

## Which archives list each run?

Open **Columns to filter → Add filters → Run archive**, then choose **Apply filters**. A run counts once in each archive that lists its accession in the [SeqOut bulk export](https://seqout.org/cli/python/parquet/) from December 3, 2026. Choose **Columns to display → Additional information → Run archive** to show every matching archive in one cell in the table and CSV.

| Run archive | Default runs |
|---|---:|
| SRA · NCBI Sequence Read Archive | 149,723 |
| ENA · European Nucleotide Archive | 138,837 |
| DRA · DDBJ Sequence Read Archive | 3,254 |
| GSA · Genome Sequence Archive | 3,016 |

**139,818 of 152,739 runs appear in multiple archives.** Selecting several archives returns every run listed in at least one of them, with each accession shown once. For example, selecting DRA and ENA returns 139,818 runs. To require both, enter `run_archive:DRA AND run_archive:ENA` in the search box. This returns 2,273 runs.

We matched exact accessions in the four saved archive tables before joining experiment metadata. This checks which archives indexed a run at the time of the snapshot. The original submission site and current file availability can differ. Open a run and expand **Additional information · Archive links** to see where the catalog obtained its metadata.

[Open the example run DRR001783](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-71&run=DRR001783). The Run archive field lists **SRA, ENA, DRA**. ENA supplied the metadata displayed for this run.

The expanded view includes 415 runs with metadata supplied separately by ENA. Of those, 23 have a matching SRA run accession without a matching experiment in SeqOut. Their Run archive value is SRA. The remaining 392 have no match in the four tables and appear as **ENA supplement**.

## Where did the fungus come from before RNA extraction?

**Fungal sample source** describes the material collected for RNA extraction. Each run has one label. Yeast cells harvested from a growing culture go under **Culture**. Spores collected separately from the same culture go under **Spores or fungal tissue**. Use **Sample composition** to check how many fungal species and strains contributed. Selecting **Culture** and **Single species, single strain** gives 84,005 runs.

| Fungal sample source | Default runs | What it means |
|---|---:|---|
| Culture | 97,867 | RNA came from fungi grown alone or in a co-culture. Examples include yeast cells and mycelium. |
| Host material with fungi | 4,777 | RNA came from a host sample containing fungi, such as a leaf, lung or body fluid. The host sample itself was processed. |
| Spores or fungal tissue | 2,197 | RNA came from spores or fungal tissue, such as a mushroom cap, even if the fungus grew in culture. |
| Environmental sample | 850 | RNA came from material in the environment or an experimental habitat, such as colonized wood or soil. |
| Fungi recovered from host material | 134 | RNA came from fungal cells collected from host material or after contact with host cells, without further growth in culture. |
| Unknown | 46,711 | RNA came from a sample whose collection conditions could not be verified. |

### Can spores or fungal tissue come from a culture?

Yes. Researchers can also collect them in the field. A [field study](https://journals.asm.org/doi/10.1128/msystems.00544-21) analyzed mushroom tissue collected in a woodlot. A [shiitake study](https://pmc.ncbi.nlm.nih.gov/articles/PMC8026754/) used fruiting bodies produced in a cultivation trial. A [fission yeast study](https://pmc.ncbi.nlm.nih.gov/articles/PMC7062879/) analyzed dormant spores, germinating spores and vegetative cells separately. The archive identifies 12 vegetative-cell runs in that study, now assigned to **Culture**. Its 72 spore runs retain the material label.

The version 34 review screened the archive records for all 2,081 spore and tissue runs in its default view and checked selected articles against the experimental groups. It did not cover every paper. Among the remaining 2,069 runs, cultivation is documented for 334, field collection for 70, and the growth setting was not established for 1,665. Field collection alone cannot establish whether a specimen grew wild. Use **Sample source evidence** for run-specific details.

A mushroom cap belongs under **Spores or fungal tissue** whether it grew in the lab or in the field. To find cultivated specimens in that category, check **Sample source evidence**. These checks cover the group previously labeled **Spores or fungal tissue**. The evidence download includes Source_review34.tsv, with one assessment per run, and Source_observations34.tsv, with individual source records. Both include the 84 additional runs outside the version 34 default view.

An example is [GSE171092](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE171092). The [human fluid sample](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM5218594) is in the direct collection group. The same study also has [laboratory cultures](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA718309). Each run follows its own experimental group.

Before the duplicate audit, the source review examined **105,935** previously Unknown runs and assigned **54,692** to a collection condition, including **51,476** additional Culture runs. Each run has a check record. The review combined automated archive and GEO checks with targeted review of papers and their experimental groups. A paper can cover both cultures and host tissues. Runs without enough evidence for the final collection condition remain **Unknown**.

Open a run and look for **Sample source evidence**. The [earlier evidence snapshot](./Sample_evidence.zip) records the dated decision, earlier label, supporting fields, publication locations, limitations and checks without a conclusive answer. The archive and a published article can describe the same experiment. Such reports are counted once per run.

A source can be known even when sample composition is unknown. For example, a cell culture label does not establish which species grew together. Conversely, identifying a single fungus does not establish how it was collected. A host name alone cannot settle either question. The original SeqOut host field is unchanged.

## How many fungal species and strains contributed RNA?

**Sample composition** counts fungi in the same sample. A nonfungal host or partner adds no fungal species. A biological fungal reference added before sequencing counts as a second species if it belongs to another fungal species. Sequencing separately prepared libraries together does not turn them into a mixture. The labels describe the experimental inputs documented in the records. They cannot establish read purity.

| Sample composition | Default runs | What it means |
|---|---:|---|
| Single species, single strain | 132,063 | RNA came from one strain or isolate of a single fungal species. |
| Single species, multiple strains | 340 | RNA came from two or more strains of the same fungal species in one sample. |
| Single species, strain count unknown | 9,345 | RNA came from one fungal species. The records don’t say whether one strain or several contributed. |
| Multiple species | 3,728 | RNA came from two or more fungal species. This includes fungal RNA added as a reference. |
| Unverified | 7,060 | RNA came from a sample for which we couldn’t determine the number of fungal species. |

**Single species, strain count unknown** means the evidence supports one fungal species. **Unverified** means even the number of fungal species is uncertain. Examples include incompletely described mixtures and interspecies hybrids without a clear species assignment. Two parental species do not by themselves establish a mixed RNA sample.

In the December 26 default view, 7,529 runs have unverified sample composition. We found no linked paper for 2,832 runs. For 230 runs, we found a paper but couldn’t locate the RNA-seq methods for that sample. For the other 4,467 runs, the methods review left the fungal species count unclear.

### Historical paper and supplement review, version 40

[Download the run-level review](./Composition_review_v40.zip) for **59,485 runs** with a linked publication that previously had only archive evidence or no evidence for the number of fungal species. Search **Review40.tsv** for a run accession. **Observations40.tsv** gives the relevant passage or table as a paraphrase, its location, the sample match and the limits of that match. The browser shows those notes in the run details.

- Of 53,788 archive-only runs, 6,592 gained paper support. For 105 of them, the paper also clarified that the sample contained one strain. Six day-zero plant controls returned to Unverified because fungal input was uncertain.
- Of 5,697 unverified runs, 932 gained paper support alone, 32 gained support from both sources and 32 gained archive evidence alone. This leaves 4,701 of the original group unverified.

We used automated text searches to find relevant methods and tables. We then assessed specific sample groups for 8,257 runs and reviewed methods passages against strain IDs for 2,928 more. A matching strain can confirm the fungal background while the archive supplies the count per library. An accession used solely to link a run to a paper does not count as independent archive evidence. Files with incomplete text, inaccessible papers, citation mismatches and unreviewed matches are marked in the download. This review did not cover every full paper or supplement.

The review also flagged possible DNA assays, long reads and RNA controls. Those flags are separate from the composition decisions. The run list and original SeqOut values are unchanged. The version 40 files take precedence over earlier composition decisions for the runs they cover.

### Earlier composition review, version 31

[Download the version 31 audit](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Composition_review_v31.zip?v=20261225-31) for one row per run, the evidence checks and the previous decisions. This review screened all 153,109 default runs and all 4,007 additional records. It included 143,948 default runs that already had a classification. The screen checked the link from run to experiment and BioSample, source records, support IDs, species and strain counts, and archive descriptions. It looked for pooling, hybrids, co-cultures, community material, reference RNA and controls. Those words trigger a check. Their presence alone cannot establish how many fungi went into a library.

- Of **9,161** previously unverified default runs, **767** gained support. The evidence identified one strain in 421 runs, multiple strains of one species in 12, one species with an unknown strain count in 303 and multiple species in 31.
- Of the previously classified default runs, **138** returned to Unverified. These include 114 with a hybrid designation, 15 host controls with uncertain fungal input and 9 nutrient-bag metatranscriptomes where a collection code had been treated as a strain ID. Another **3** changed from one strain to multiple species.
- **8,532** remained unverified under the five categories. Open a run for the reason and use the audit files for traceable source records.

For example, the [dual RNA-seq study](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1473721) distinguishes pure cultures and their interaction zone. The [mixed mycelium record](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-71&run=SRR38967828) has a single strain field, but the library and harvest identify both fungi. The pure cultures keep their original labels. A [hybrid line](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-71&run=SRR948556) has a different issue. Its parental species describe ancestry. Counting it as a mixture of two organisms would require separate evidence.

### Reasons recorded in version 31

These counts describe the earlier release. The current filter incorporates the paper and supplement review above.

| Main reason | No linked paper found | Couldn’t find RNA-seq methods for this sample | Methods checked, fungal species count unclear | Total |
|---|---:|---:|---:|---:|
| No clear link from the study or organism label to all inputs in this library | 1,833 | 117 | 2,390 | 4,340 |
| Fungal membership unclear in a community or sample | 871 | 131 | 634 | 1,636 |
| Possible additional fungal input or mixture | 41 | 12 | 1,266 | 1,319 |
| Interspecies hybrid or unresolved cross | 9 | 8 | 789 | 806 |
| Unclear which organisms contributed RNA in an interaction study | 81 | 6 | 121 | 208 |
| RNA-seq eligibility needs review | 0 | 0 | 208 | 208 |
| Host control with unclear fungal input | 0 | 0 | 15 | 15 |
| **Total** | **2,835** | **274** | **5,423** | **8,532** |

The evidence review used automated field and text screening across the catalog and closer reading of selected sample records and publications. Sometimes we couldn’t find a linked paper or match its RNA-seq methods to the sample. A methods screen can find a study without establishing which organisms contributed to a particular run. An archive name, a project-wide list of strains or a reference to a control may be insufficient. Unverified means the current evidence or the five categories do not settle the count. It does not establish that the information can never be recovered. A supported label describes the reported material, with no guarantee about read purity.

The [preceding review](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Composition_review_v30.zip?v=20261225-30) documents how the catalog reached 9,161 unverified default runs. New decisions preserve the earlier values and their sources.

### Historical archive review, version 29

[Download the archive review](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Archive_review_v29.zip?v=20261225-29) to see previous values, archive links, observations and the reason for each decision. The December 25 archive review covered all 16,824 runs left open in the preceding review. These groups describe the earlier paper search. All three received the same archive checks.

| Earlier paper search | Reviewed | Newly classified | Unverified |
|---|---:|---:|---:|
| Methods available but inconclusive | 10,418 | 3,407 | 7,011 |
| No linked paper | 5,660 | 1,471 | 4,189 |
| Paper linked, methods unavailable for review | 746 | 284 | 462 |
| **Total** | **16,824** | **5,162** | **11,662** |

Of the newly classified runs, 2,798 indicate one strain, 29 indicate multiple strains of one species and 8 indicate multiple species. Another 2,327 indicate one species with no reliable strain count. **Unverified** means the number of fungal species contributing RNA could not be established. The remaining uncertainty includes incomplete sample descriptions, unresolved mixtures and interspecies hybrids. These counts describe recorded inputs. They do not measure contamination.

That review added both fungi in the eight newly classified mixed-species runs. Another 156 default runs gained a supported species name. Archive_members.tsv links each added name to the evidence for the biological input and to NCBI Taxonomy. The taxonomy record validates the name and lineage. Sample evidence establishes its presence. Selecting both fungi counts a shared run once.

For example, [GSE51809](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE51809) includes parental yeast lines and reciprocal hybrids. The [parental sample GSM1253100](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM1253100) identifies a single *Saccharomyces cerevisiae* culture. The hybrid records remain unverified for species count. The [GSM1161329 record](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM1161329) identifies RNA from two yeast species in a single direct RNA sample.

### Historical review of species counts, version 28

[Download the composition audit](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Composition_review_v28.zip?v=20261225-28) to inspect every run reviewed, the source evidence, inconclusive checks, and the assay flags. The December 25 follow-up reviewed all 30,550 runs previously labeled **Unknown number of fungal species** in the default view. Of those, 10,870 lacked a linked paper, 2,376 had a linked paper whose RNA-seq methods we couldn’t match to the sample in the earlier review and 17,304 had methods available with the fungal inputs still undetermined.

That earlier review supported a more specific classification for **13,726 runs**. These included 10,231 with one strain, 80 with several strains of one species, 3,294 with one species and an uncertain strain count and 121 with several fungal species. The 16,824 then remaining included samples with incomplete metadata, ambiguous mixtures and interspecies hybrids. A hybrid can have two parental species while contributing just one cell line. An organism name alone cannot determine the sample composition.

Archive checks included sample genotypes, growth and harvest descriptions, project designs and matched GEO records. Targeted paper checks for 8,030 default runs covered 256 publications, including inconclusive findings. These checks used matched passages from original methods, results or data availability statements. Broader automated text searches helped find possible mixtures. Screening alone cannot establish the biological inputs.

- [SRR3721324](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-71&run=SRR3721324) is one of 16 libraries from a [Fusarium study](https://pmc.ncbi.nlm.nih.gov/articles/PMC5082872/#sec003). Each population combined ten isolates. The wheat host adds no fungal species.
- [SRR5295944](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-71&run=SRR5295944) belongs to a [two-species project](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE95479). The sample title identifies just the G1 line.
- [SRR13554868](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-71&run=SRR13554868) represents a [hybrid yeast line](https://pmc.ncbi.nlm.nih.gov/articles/PMC8367379/). Its two parental species do not establish mixed RNA.
- [ERR1530362](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-71&run=ERR1530362) belongs to a [barley study](https://pmc.ncbi.nlm.nih.gov/articles/PMC8570322/) with both inoculated and control plants. All 324 accessions share one BioSample. The inspected records did not link individual libraries to those groups.

**Assay review pending.** The methods linked to 193 default runs across four projects describe DNA marker sequencing. Some studies include multiple assays. The composition review retained these records as uncertain and marked their evidence for follow-up. See Assay_flags.tsv in the audit. No original SeqOut values or run eligibility were changed.

### Historical review of both uncertainty categories

The preceding December 25 review covered both uncertainty categories. Of the 47,281 default runs checked, 14,615 moved to a more specific category. Each run counts once. Of 6,436 runs with one species already supported, 4,320 had evidence of one strain. Of 40,845 with the number of species unknown, 10,098 had evidence of one strain, 77 had evidence of one species with strain count still open and 120 had evidence of multiple fungal species.

In the [yeast aging study](https://pmc.ncbi.nlm.nih.gov/articles/PMC12993945/), the authors analyzed different yeast lines in separate samples. The archive used the **cell line** field. The [bulk series](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE318874) has 18 runs and the [single-cell series](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE318875) has 11. Together they represent 25 GEO samples and five yeast lines. The default view shows 23 of these runs. Check **Include duplicate copies and supplementary ENA runs** below the table to include the six bulk records that have matches in another series. All 29 runs are **Single species, single strain**. Each sample has one line identifier. The shared S288C background alone would be insufficient. [Inspect a single-cell run](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-71&run=SRR37174619).

The distinction matters for field specimens. A [wheat rust study](https://pmc.ncbi.nlm.nih.gov/articles/PMC5730935/) describes a predominant genotype in its European 2014 analysis. Other strains can still contribute RNA. For these samples one species can be supported while strain count stays open.

The review combined automated screening with closer review of matched studies and sample records. Saved methods could be screened for 28,719 of the 47,281 default runs. Another 14,264 had no linked paper and 4,298 had no sample-specific RNA-seq methods in the material we could review. Separate targeted reviews covered 7,698 default runs across 96 publications in the full catalog. An article match alone never establishes composition. Retractions are excluded from decisions. Fungal cells or extracted fungal RNA added to a sample count as biological inputs. Synthetic reference transcripts do not add a fungal species.

### Filter by composition evidence

**A paper link tells you which study to look at.** The **Paper** and **Archive** badges show which sources helped us determine how many fungal species and strains were in a particular sample. A study may include several experiments, and a paper may reuse data without describing the original sample.

The current default view has 90,098 runs supported by the archive alone, 17,524 by the paper alone and 37,854 by both. For 7,060 runs, neither source establishes how many fungal species were present. The table below preserves the December 26 snapshot of paper links.

| Composition evidence | With a paper link | Without a paper link | All default runs |
|---|---:|---:|---:|
| From archive only | 46,972 | 43,231 | 90,203 |
| From paper only | 17,223 | 0 | 17,223 |
| Both sources | 37,784 | 0 | 37,784 |
| None | 4,697 | 2,832 | 7,529 |
| **Total** | **106,676** | **46,063** | **152,739** |

- **From archive only** — We used only the sample, experiment or library record in the sequencing archive.
- **From paper only** — We used only the paper’s description of this sample or its experimental group.
- **Both sources** — We used the archive and the paper. If they give conflicting information about the same sample, we flag it in the run details.
- **None** — We couldn’t determine the number of fungal species from either source.

For example, the paper may name the fungal species and the archive may record the strain. That counts as **Both sources**. We flag a conflict only when the records give incompatible accounts of the same sample. A different sequencing platform or an observation about another experimental group doesn’t count as a conflict about sample composition. We found **no confirmed sample composition conflicts** in this release.

We counted a run once when its **Linked papers** column contained at least one article. Including duplicate copies and supplementary ENA runs brings the total to 157,115 accessions. Of those, 108,962 have a paper link. We used paper evidence for 56,090 and both sources for 38,088.

One strain or isolate ID for the sample is enough to count a single strain unless the records suggest a mixture or leave the source unclear. We count multiple strains only when they contributed to the same sample. A study can include several strains in separate libraries.

For example, [Af01–Af06](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1296862) all count as **Single species, multiple strains**. The six experiment descriptions report that RNA from 306 *A. fumigatus* strains was assigned to six pools. Each sample is identified as mixed. The [Af01 experiment](https://www.ebi.ac.uk/ena/browser/view/SRX29912387) and [BioSample](https://www.ebi.ac.uk/ena/browser/view/SAMN50205297) illustrate how the pool name doubles as a strain label. The data do not establish the number of strains in each pool.

The review used the saved experimental designs, archive strain and isolate fields and matched publication evidence. This included a separate check of earlier multiple-strain assignments and targeted review of pool descriptions. The taxonomic listing remains an independent record of names. It can be incomplete when the methods establish a mixture.

Use **Sample composition** to find single or mixed samples. Use **Taxonomy → Species** to look up individual fungi. A study may establish that several species contributed RNA even if it identifies only one by name. Open a run for the names and supporting evidence. No read-level purity check was performed.

[Download sample and library evidence](https://github.com/LiaoLabATDartmouth/Interactive_search_of_fungal_RNAseq/raw/refs/heads/main/Sample_evidence.zip) for every retained accession, the 54 full-length cDNA decisions and the cellular assessments. Composition_support.tsv documents each contributing source. See Guide.md for definitions and limitations.

### Example of fungal RNA capture from mouse lung

[Open SRR6503046 and its evidence](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-71&run=SRR6503046). Its filters are **Single species, single strain**, **1 species** and **Host material with fungi**. The [sample description](https://www.ncbi.nlm.nih.gov/biosample/SAMN08133245) and [published methods](https://pmc.ncbi.nlm.nih.gov/articles/PMC6127098/#Par10) identify infected mouse lung as the source of the RNA and *Aspergillus fumigatus* Af293 as the fungus studied. The submitted host field says Homo sapiens. The specimen description and methods identify the experimental host more precisely.

[SRR6503045](https://www.ncbi.nlm.nih.gov/sra/SRR6503045) and [SRR6503046](https://www.ncbi.nlm.nih.gov/sra/SRR6503046) share library IL100073468. Their combined 1,188,035,380 reads agree exactly with the sample group, replicate and total in [Supplementary Dataset 2, cells B1–B6](https://pmc-oa-opendata.s3.amazonaws.com/PMC6127098.1/41598_2018_31420_MOESM3_ESM.xlsx). This links the two runs to the fungal capture arm after poly(A) selection. The table reports 3,720,790 fungal alignments (0.31%) for the entire library. The run-specific percentage and the mouse fraction are unknown. The broad RNA enrichment filter retains the poly(A) step. Composition evidence records the additional capture.

## Assay type

The browser displays SeqOut’s `library_strategy` column as **Assay type**. Search the **SeqOut** column menu or the glossary for “Assay type”, “library strategy” or `library_strategy`. The CSV keeps the original header. **Library selection** is a separate field about library preparation.

| Assay type | Default runs | Description |
|---|---:|---|
| RNA-seq | 149,846 | The assay profiles a broad range of RNA transcripts in the sequencing library. |
| miRNA-seq | 1,552 | The assay profiles microRNAs, short RNAs that help regulate gene expression. |
| ncRNA-seq | 1,298 | The assay profiles noncoding RNAs, which do not encode proteins. |
| Small RNA-seq | 35 | The assay profiles small RNAs, such as microRNAs and small interfering RNAs. |
| tRNA-seq | 8 | The assay profiles transfer RNAs, which carry amino acids during protein synthesis. |

The [archive strategy](https://www.ddbj.nig.ac.jp/dra/metadata-e.html) describes the assay. RNA-seq alone does not establish which transcripts were captured or whether they were represented equally. For example, poly(A) selection favors transcripts with a poly(A) tail. Check **RNA enrichment** for the method recorded for a run. [RNA Sequencing and Analysis](https://pmc.ncbi.nlm.nih.gov/articles/PMC4863231/) explains how library preparation affects coverage.

## Cellular resolution

Select **Bulk RNA-seq - Confirmed** for studies with direct evidence. Select both bulk options to include conventional RNA-seq inferred from the methods or study design. Together they cover **140,749 default runs**. Each accession appears once.

| Cellular resolution | Default runs | What the evidence shows |
|---|---:|---|
| Bulk RNA-seq - Confirmed | 12,841 | The sample record or paper identifies bulk RNA-seq or describes extracting RNA from a group of cells for one profile. |
| Bulk RNA-seq - Inferred | 127,908 | The methods or study design suggest that cells were measured together. We found no evidence of individual cell profiles for this run. |
| Single-cell RNA-seq | 3,127 | Each RNA profile represents one cell, such as a yeast cell. |
| Single host cell RNA-seq | 251 | Each RNA profile represents one host cell. That cell can contain several fungal cells. |
| Unknown | 8,409 | We couldn’t determine whether the cells were measured individually or together. The records lack detail or disagree. |

The earlier version 60 review checked all 157,116 catalog records. The default view excludes redundant copies and supplementary ENA records. Of the 138,468 previously unknown default runs, 1,885 now have direct evidence for bulk RNA-seq and 128,026 have indirect evidence. The membership of both single-cell groups stayed the same.

**How we inferred bulk.** We looked for conventional RNA preparation, RNA sequencing by experimental condition or replicate, or comparable information in a linked paper. We checked for single-cell, single-nucleus, spatial and mixed study designs. A generic RNA-seq label, a publication link or a missing single-cell flag alone was insufficient. Inferred labels can be wrong if researchers omitted important method details.

**What remains unknown.** For 7,219 runs, the available descriptions do not establish the measurement unit. Another 1,338 have a potential single-cell, mixed or specialized protocol that we could not resolve for the run. A study-wide single-cell flag can include controls. For instance, the [E-MTAB-6825 sample sheet](https://www.ebi.ac.uk/biostudies/files/E-MTAB-6825/E-MTAB-6825.sdrf.txt) and [publication](https://pubmed.ncbi.nlm.nih.gov/30718845/) distinguish 780 extracted RNA controls from 2,026 individual-cell runs. The [yeast time-course study](https://pmc.ncbi.nlm.nih.gov/articles/PMC6874299/) used RNA from cell pellets and also imaged individual cells.

**How to check a run.** Open **Library preparation → Run assay evidence** or export the detailed CSV. The review used saved run records, earlier evidence and an automated screen of 4,599 eligible article texts. We checked selected experimental groups directly. An automated article match supports an inference only, and a study can contain several experimental groups. Earlier downloadable audits preserve their original classifications.

For example, [GSM3038582](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM3038582) is from the [macrophage study](https://pmc.ncbi.nlm.nih.gov/articles/PMC6453965/). Open [SRR6827228](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-71&run=SRR6827228) to see the host-cell assignment. The resolution audit identifies 42 cases where the submitted source label and the population-level methods disagree. The original values are preserved.

## Historical full-length cDNA review

The preparation label FL-cDNA alone cannot determine assay scope. Of 54 original runs, 22 across 12 experiments and five studies have evidence for transcriptome RNA sequencing. They appear as RNA-seq in the assay filter and corrected view. Open a run to see the deposited strategy and the reason for its correction. The other 32 are documented in the downloadable evidence tables.

- The [targeted URA3 libraries](https://www.ebi.ac.uk/ena/browser/view/ERX12238308) account for 29 exclusions. Each has a corresponding [expression library](https://www.ebi.ac.uk/ena/browser/view/ERX12238307) that remains searchable.
- Two runs measured [a pool of four oligoribonucleotides](https://www.ebi.ac.uk/ena/browser/view/SRS004382). One other run was [direct RNA profiling of polyadenylation sites](https://www.ebi.ac.uk/ena/browser/view/SRP003929).
- The [wheat rust paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC5295586/#s9) and its [supplementary methods](https://pmc-oa-opendata.s3.amazonaws.com/PMC5295586.1/361FileS1.docx) support seven bulk, poly(A)-selected runs. Five concern spores and two concern infected wheat. The evidence notes a discrepancy in the germination time.
- Three yeast profiles match [Table 1 in the original publication](https://genome.cshlp.org/content/20/4/519.full.pdf#page=2) by alias and read count. Two fragmented replicates lack that exact link and retain Unknown enrichment and resolution.

The earlier [composition review](https://github.com/LiaoLabATDartmouth/Interactive_search_of_fungal_RNAseq/raw/refs/heads/main/Composition_audit.zip) remains available for historical comparisons. The new evidence download includes a crosswalk for 27 historical identifiers.

## Historical publication audit

The publication audit below is a **December 24 snapshot**. The current catalog excludes 131 earlier controls and 32 additional runs from the cDNA review. The current counts appear above. The historical links and evidence are preserved for comparison.

[Download the six audit tables and guide](https://github.com/LiaoLabATDartmouth/Interactive_search_of_fungal_RNAseq/raw/refs/heads/main/Publication_audit.zip) to review candidate articles, run-to-paper links, individual evidence and the new assignments. The archive contains metadata and assessments. It does not include copies of the papers.

The December 24 review started with the two groups below. It retained the earlier 21,863 confirmed runs and added 21,082. Counts use the default SeqOut view with verified duplicate copies hidden.

| Previous group | Reviewed | Newly supported by a paper | Newly supported by archive protocol alone | Still reported | Mixed or uncertain after review |
|---|---:|---:|---:|---:|---:|
| Single fungus reported | 103,174 | 16,156 | 1,855 | 83,122 | 2,041 |
| Mixed or genuinely uncertain | 28,235 | 3,071 | 0 | 0 | 25,164 |
| **Total** | **131,409** | **19,227** | **1,855** | **83,122** | **27,205** |

**How much could be checked?** Searches used archive accessions, BioProject, GEO, ENA, associated study records, PubMed, Europe PMC and available articles. The search linked 87,934 runs to at least one candidate publication. No candidate surfaced for 43,475. A candidate can be a later use of the data or an incorrect link.

- The automated screen covered 5,496 candidate records. It had article text for 4,631, abstracts for 849, citation information for 15 and one unresolved identifier. Full text availability varies, and some papers omit detailed protocols. Selected records also received separate publisher or archive checks. There was no manual full reading of every paper.
- Within the two groups, 26,502 runs have a specific composition assessment against 428 publications. The 19,227 new paper-supported single-fungus runs draw on 346 of those publications. The audit ties 145 of these runs to the study through a verified duplicate accession. Five candidate records were flagged as retracted and excluded as confirmation.
- Across all three groups, the December 24 review had sample-level assessments for 42,262 runs against 458 papers. The breakdown is 34,987 single-fungus runs, 4,800 with mixed inputs and 2,475 still uncertain. **Methods check** is a separate text comparison. **Prior library review** refers to the preparation audit and may cite another paper.

**Why read the methods?** [GSE211918](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE211918) focuses on budding yeast. The authors added fission yeast RNA to every sample as a standard, so all 109 runs count toward both species. In [GSE238170](https://pmc.ncbi.nlm.nih.gov/articles/PMC10681322/), the archive sample descriptions and study design distinguish 64 fungal control runs from 64 runs involving amoebae. A paper's subject alone cannot establish the input of each library.

## Counting species

**Taxonomy covers fungal lineages only.** All 3,194 original primary TaxIDs were checked against the December 24 NCBI fungal taxonomy. The 22 rank menus start with Kingdom. All entries belong to Fungi. See **Fungal sample source** for collection conditions. Organism associations are preserved in the evidence records.

After the earlier 83 plant control exclusions, we set aside 48 further runs without established fungal input. The audit preserves these accessions and the reasons for exclusion.

- The archive identifies 12 mock plant samples in [PRJNA1279063](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1279063) and three uninfected silkworm samples in [PRJNA1273716](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1273716).
- The [silkworm study](https://link.springer.com/article/10.1186/s12864-025-11762-z) and library groups support treating 27 runs as uninfected controls in PRJNA549766.
- Sample titles and the [epithelial cell study](https://pmc.ncbi.nlm.nih.gov/articles/PMC13309572/#Par60) identify six host-only controls in PRJNA1460316. The fungal treatment groups remain searchable.

- The **Reported fungal species** entry in the run card lists 2,247 fungal names in the default view. A run contributes once to each supported fungus and once to the total for any combination of filters. There are 3,417 runs with multiple listed fungi.
- In the default view, 5,167 runs have a blank species list. A documented isolate can establish the number of strains even when the species is unnamed. Search by a broader rank or the archive name. The **NCBI lineage** column describes the submitted taxon. Individual ranks are available in the detailed CSV, where **Species counted** is the original heading for **Reported fungal species**.

## RNA enrichment

**RNA enrichment** describes the RNA selection or depletion method. Being a control is an experimental role. A control with a documented selection method appears under that method. If the record only identifies a comparison or background sample, its method is **Unknown**.

**Targeted RNA selection** covers a defined fraction, such as size-selected small RNAs, RNA isolated from a cellular compartment or RNA purified by affinity. A method label describes the preparation and does not imply that the target was recovered successfully. Open **Enrichment evidence** for the specific technique, any additional steps and evidence about the comparison group. Check this information before using a run as a conventional transcriptome.

| RNA enrichment | Default runs | What the method aims to do |
|---|---:|---|
| Poly(A) selection | 38,422 | The library preparation aimed to capture RNAs with a poly(A) tail, including most messenger RNAs. |
| rRNA depletion | 8,633 | The library preparation aimed to remove ribosomal RNA so other RNAs would be easier to detect. |
| Targeted RNA selection + rRNA depletion | 1,330 | The library preparation aimed to isolate a specific group of RNAs, such as newly made RNA, and remove ribosomal RNA. |
| Targeted RNA selection | 1,097 | The library preparation aimed to isolate a specific group of RNAs, such as small RNAs or RNAs from one part of the cell. |
| Unenriched total RNA | 105 | The library preparation aimed to keep the full mix of RNAs, including ribosomal RNA, without selecting a particular group. |
| Poly(A) selection + rRNA depletion | 89 | The library preparation aimed to capture RNAs with a poly(A) tail and remove ribosomal RNA from the same library. |
| Unknown | 103,063 | We couldn’t determine which RNAs, if any, the researchers selected or removed. |

The earlier full-length cDNA review added ten poly(A) assignments. The 32 excluded runs previously had Unknown enrichment.

### How to read SeqOut Library selection

Hover over **Library selection** in a run or open a run and expand **Library preparation**. The entry **Library selection explained** describes the archive label. Other columns show what is known about each step from the available records.

| Library selection | Meaning | Where to look |
|---|---|---|
| cDNA | Researchers copied RNA into complementary DNA. The primer and RNA fraction are unspecified by this label. | **cDNA priming** if the primer was documented separately |
| RANDOM | Random fragmentation | Open a run → **Library preparation → Library selection explained** |
| cDNA_randomPriming or cDNA_oligo_dT | The primer used to copy RNA into DNA | **cDNA priming** |
| RT-PCR | Reverse transcription followed by PCR | Open a run → **Library preparation → Amplification** |
| RANDOM PCR | PCR with random primers | Open a run → **Library preparation → Amplification** |
| PolyA | Selection of polyadenylated RNA | **RNA enrichment** |

In [PRJNA673133](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA673133), all 252 runs have the label cDNA. The sample records distinguish 108 poly(A)-selected runs, 120 rRNA-depleted runs and 24 unenriched controls. See the [archive definitions of library selection](https://www.ddbj.nig.ac.jp/dra/metadata-e.html) for more examples.

### Historical method review on December 25, 2026

Of the 1,139 runs in the former category in that review’s default view, 1,098 retained evidence of targeted selection. The 41 that moved to Unknown comprised 36 samples without the NAD capture treatment, three without metabolic labeling and two mock immunoprecipitations. One additional background sample, [GSM2904903](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM2904903), had documented rRNA depletion but lacked the label required for nascent RNA capture. That run is counted under rRNA depletion. The sample evidence retains the background designation.

For example, [GSM4379033](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM4379033) received the treatment for NAD capture. [GSM4379036](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM4379036) omitted the key enzyme. Their method classifications differ even though both titles refer to the same assay. [GSM1210905](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM1210905) is a control whose molecule subtype explicitly identifies immunoprecipitated RNA.

[Download the method review](https://github.com/LiaoLabATDartmouth/Interactive_search_of_fungal_RNAseq/raw/refs/heads/main/Enrichment_methods.zip) for the previous and current classifications, sample matches, paper evidence and field names. The review covers all 2,472 accessions previously in the two targeted categories. It uses the existing archive and paper evidence with additional GEO matching for the former combined category and the related GSE108550 arm. The earlier review files retain their original terminology.

### Previous enrichment audit (v18)

The table and downloadable audit below are historical. They cover 153,189 runs before 48 additional controls were set aside and before enrichment labels were revised. Use the current counts above when filtering the browser.

The December 25 follow-up screened the **116,135** runs previously labeled Unknown in the default SeqOut view. We assigned **12,847** of them to existing categories. The original SeqOut fields and all previously assigned enrichment methods remain unchanged. Open a run and look under **Library preparation** for **Enrichment source** and **Enrichment evidence**.

| RNA enrichment | Previous runs | Change | Runs at v18 | Interpretation |
|---|---:|---:|---:|---|
| Poly(A) selection | 30,165 | +8,406 | 38,571 | Physical capture or purification of polyadenylated transcripts. |
| rRNA depletion | 6,354 | +2,312 | 8,666 | Ribosomal RNA removed without another documented selection step. |
| Targeted fraction + rRNA depletion | 103 | +1,228 | 1,331 | A selected fraction, such as newly synthesized RNA, also underwent rRNA removal. |
| Targeted fraction or control | 372 | +767 | 1,139 | Specific RNA, subcellular fraction or experimental control. |
| Unenriched total RNA | 34 | +71 | 105 | Unselected total RNA with rRNA retained and no natural poly(A) selection. |
| Poly(A) selection + rRNA depletion | 26 | +63 | 89 | Evidence for both treatments in the same preparation. |
| Unknown | 116,135 | -12,847 | 103,288 | The available evidence is missing, ambiguous or conflicting. |
| **Total** | **153,189** | **0** | **153,189** | |

**Why so many unknowns?** A study can extract total RNA and then select mRNA or remove ribosomal RNA. The extraction step, a cDNA label, an oligo(dT) primer or a general library kit cannot establish which fraction was sequenced. Even an explicit statement that poly(A) selection was omitted leaves the rRNA treatment open. We keep conflicting or unmatched experimental groups Unknown.

### How the evidence was checked

- We searched for linked papers using publication identifiers, sample and study accessions, archive cross-references and available original texts. The default-view screen covered **3,816** candidate article texts. For **38,204** runs we found no candidate paper, and for another **7,656** the citation lacked an eligible text in the screen. Some records have additional evidence from a separately reviewed source, abstract or sample record. This was a text screen followed by focused methods reviews, not a full manual reading of every paper.
- Publications supported **10,049** new assignments across **497** articles, including **450** also supported by GEO. Another **2,798** used GEO sample records alone. Each run contributes once. Of the publication-based assignments, **1,185** came from automated matching of organism, accession and preparation wording. They are marked as provisional in the evidence. Use **Enrichment source** to separate automated checks from individually assessed groups.
- The original archive review checked protocols, study designs, run titles, selection fields, attributes and prior preparation reviews. In the follow-up, a shared project identifier alone was insufficient when an article described several preparations. Study-level evidence can still miss unreported exceptions. Candidate papers and strong accession matches in the screen are leads, independent of the final run classification.

### Examples from the version 18 review

- Search for `"Two rounds of oligo(dT) capture"`. The [yeast isolate series](https://pmc.ncbi.nlm.nih.gov/articles/PMC11176082/#Par33) has **1,048 runs** under **Poly(A) selection**. Repeating the same purification does not add another method. The article reports 1,046 samples. The archive counts sequencing runs. In a [separate eight-run series](https://pmc.ncbi.nlm.nih.gov/articles/PMC11363252/#s13), the authors also used riboPOOL, so those eight appear under **Poly(A) selection + rRNA depletion**.
- Search for `"4TU nascent RNA capture"`. All **879 runs** now appear under **Targeted RNA selection + rRNA depletion**. The [library preparation](https://pmc.ncbi.nlm.nih.gov/articles/PMC12882699/#P41) selected newly synthesized RNA and then removed rRNA. The ordinary rRNA depletion filter excludes these libraries.
- The **71** new unenriched total RNA runs come from eight articles. Enrichment alone does not establish assembly suitability. For example, [24 runs used size-selected 30–50 nt fragments](https://pmc.ncbi.nlm.nih.gov/articles/PMC6382079/#P38), and [another six retained a high proportion of rRNA](https://pmc.ncbi.nlm.nih.gov/articles/PMC3276176/#s15).
- The [paper for GSE342733](https://pmc.ncbi.nlm.nih.gov/articles/PMC13729134/#s4-4) reports Ribo-Zero and [a corresponding GEO sample](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM9937389) describes poly(A) capture. These four runs remain Unknown. Two different accounts do not establish sequential treatment.

[Download the enrichment audit](https://github.com/LiaoLabATDartmouth/Interactive_search_of_fungal_RNAseq/raw/refs/heads/main/Enrichment_audit.zip). Filter `default_view` to 1 to reproduce the historical counts from that release. The archive includes the complete run table, search coverage for every previous Unknown, separate paper and GEO evidence tables with locations and limitations, and a list of the 71 newly identified unenriched runs. The summary above refers to the default view. The files also cover the additional ENA records and hidden duplicates.

## Find runs by author

Use **General search** or choose **Author** to search bylines alone. Try [Robert A. Cramer](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-71&author=Robert%20A%20Cramer). Use a surname for broad coverage, especially when a source lists initials. The Author option matches all name parts to the same person. Select **Linked papers** to search paper titles, PMIDs, PMCIDs and DOIs.

Choose **Additional information → Publications → Authors** for the table and CSV. A vertical bar separates publications. Open a run for each title, paper link and byline. A dash means the catalog has no linked publication for the run.

We matched author lists for **105,971 of 152,536 default runs**. The other **46,565** have no linked publication in this snapshot. We used the catalog’s existing PubMed and DOI fields, composition references and library articles. We matched exact identifiers to SeqOut’s PubMed metadata and filled gaps with Europe PMC, PubMed, PubMed Central, Crossref and journal bylines. Some sources abbreviate names or omit contributors. Linked articles may reuse the data. A byline alone cannot establish who produced a sample.

## Browse and export

Each filter option has a short explanation below its name. Taxonomy choices show broader groups from the recorded fungal lineage. Hover over a filter name to see what that field measures. Within one field, runs can match any selected option. Different fields apply together.

- [Open the browser](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261227-71) in a recent desktop browser. The first load is about 48 MiB. The downloaded HTML works offline for searches and exports. Article and archive links require internet access.
- Search by author, paper, run, BioProject, species, strain or keyword. Multiple choices within one filter match any selected value. Different filters apply together. Taxonomic rank selections must match the same organism. See the [instrument reference](INSTRUMENTS.md) for standardized names.
- **Cellular resolution** indicates whether RNA was measured for individual cells or groups of cells.
- **Reset filters** clears your search and restores the default 152,536 SeqOut runs. Your column choices stay in place. Check **Include duplicate copies and supplementary ENA runs** below the table to include all 156,912 accessions. Enter an exact run accession in the search box to see it even if normally hidden. Other active filters still apply.

### Compare duplicate runs

Choose **Additional information → Duplicates → Duplicate run IDs**. The table and CSV list the other accessions in each confirmed group, including hidden copies. For example, **CRR076410** lists **CRR1289764**, and **CRR1289764** lists **CRR076410**. Click the IDs in a cell to compare the whole group. **Back to results** restores your search.

There are 3,710 duplicate groups. Of these, 3,497 contain two accessions, 178 contain three, 28 contain four and 7 contain five. Each member lists every other member once. A dash in the table or a blank in the CSV means no duplicate was assigned. Check **Duplicate status** to distinguish Unique from Unverified.

Go to **Columns to filter → Add filters → Duplicate status**, then choose **Apply filters**. All four categories appear together. Choose **Duplicate - Redundant** to show the matching copies, or select both duplicate categories to see all members. Other filters still apply. A category with zero matches stays visible. Clearing the status restores your previous setting for hidden copies and supplementary runs.

### Read and depth warnings

Open a run to see any warnings at the top of its details. You’ll see the reported values when archive counts differ, or a short explanation if the estimated read length or the description needs review. A warning calls for a closer look. It does not exclude the run.

SRA records a pair of reads as one sequencing record. ENA can count the two reads separately, so its total can be twice as large. The run details show how many records contain both reads.

### Choose columns

The browser opens with 14 columns selected. Use the SeqOut menu to choose among 30 run, sample, study and publication fields. The original values remain available in the run details.

The **Additional information** menu offers 16 fields. Open a run for the evidence, duplicate checks and individual taxonomy ranks. Use **Explanations → Export detailed CSV** for the run accession and 86 additional fields for the filtered runs. Join the two CSVs on `run_accession` if you want both sets of fields together. The detailed file can be large.

[Read the current field comparison](COLUMN_AUDIT.md) · [Download the historical December 25 column map](Additional_columns_audit.csv)

**Columns to display → Additional information → Composition evidence** shows the same categories as the filter. Each run has one value, **From archive only**, **From paper only**, **Both sources** or **None**. Open a run to see the composition notes. The detailed CSV retains the original notes under its existing header.

**Columns to display** controls the table and regular CSV. You can search or filter a field even while its column is hidden.

### Select categories or search for text

The filters appear in one row below Taxonomy. On narrower screens, use the arrows or swipe horizontally to reach the other fields.

Under **Columns to filter**, choose **Add filters** to choose among 20 fields with discrete categories. Each category has a short description and a run count. Select a field such as **cDNA priming**, click **Apply filters**, then choose values above the table. A run can match any value within a field and must match every field you use. The 22 taxonomy ranks are always available.

To select several strains, choose **Add filters → Sample strain → Apply filters**. Open the new filter, search for each label and check it. In the default view, SC5314 (2,110 runs), SN152 (39) and CAI4 (10) together return **2,159 runs**. The menu groups capitalization variants and ignores spaces at either end. Choosing CAI4 alone excludes longer labels containing CAI4. Use **Check matches** to select every matching label instead. Missing labels and explicit missing-value placeholders appear under **Unknown**. The table and CSV keep the original submitted text.

Use × to remove an added filter and clear its condition. **Reset filters** clears the search and selections. **Add filters → Restore defaults → Apply filters** restores the original controls.

**General search** checks all 38 SeqOut fields, including the eight shown only in run details, all 16 Additional information columns, linked IDs, species lists, SRA totals and the fields in the detailed CSV. Hidden columns count too. A word can appear in a study description, a sample alias or an experiment title. Different words can match different fields in the same run. Put a phrase in double quotes to find it together in one field. The browser scans the catalog locally and shows progress. Repeated terms are faster in the same tab.

A run ID can appear in another run’s duplicate links. Choose **Run accession** or use `run=SRR6503046` to find only that run. To limit your search to any other table column, choose it beside the search box.

Choose **Advanced** to build a query or type one into the search box. AND requires both conditions and OR accepts either. AND runs first unless you group alternatives in parentheses. Put phrases in double quotes. A colon searches for text within a field. An equals sign matches the whole value, ignoring capitalization.

| Example | What it finds in the default catalog |
|---|---|
| `sample_strain=SC5314` | The exact submitted label SC5314 (2,110 runs) |
| `ncbi_strain="Candida albicans SC5314"` | The formal NCBI strain entry (299 runs) |
| `strain:SC5314` | A mention in either strain field, including possible derivatives and mixtures (2,798 runs) |
| `author:Cramer AND species:"Aspergillus fumigatus"` | A matching author and species (139 runs) |
| `(protocol:"Ribo-Zero" OR protocol:"RiboMinus") AND gb>=1` | A mention of either kit in a library with at least one billion bases (2,973 runs) |

Use **Taxonomy → Species** to select fungi. Open a run and look under **Composition → Reported fungal species** to see the names recorded for that run. In the detailed CSV this field is called **Species counted**. **NCBI lineage** shows the submitted taxon’s place in the taxonomy. Researchers may include a strain label in the sample record when the taxon only identifies a species. Just 174 runs meet both exact SC5314 conditions above. A label alone cannot establish sample purity.

**Library protocol** preserves the archive’s description of preparation steps and kits. A text match gives you a passage to check. For instance, oligo(dT) beads may select RNA before reverse transcription. Later PCR steps may use random primers. Neither detail identifies the primer used to start the first DNA copy of the RNA.

### Which primer started the first cDNA strand?

Add **cDNA priming** under **Columns to filter** or **Columns to display → Additional information**. Open a run and expand **Additional information · Library preparation** for the reason, supporting links and any previous label.

In the current default view, 22,118 of 152,536 runs have a documented primer class. The December 25 primer audit used the earlier default of 153,109 runs and resolved 13,012 previously unknown runs. Papers alone supported 5,791, archive records alone supported 5,314, and both sources supported 1,907. The review corrected another 109 labels where the library protocol gives a different primer from the short selection label. For 897 runs the citation now points to the original study that generated the data.

| First-strand primer | Runs |
|---|---:|
| Oligo(dT) | 11,957 |
| Random primers | 8,290 |
| Adapter primers | 733 |
| Specific primers | 258 |
| Mixed primers | 31 |
| Unknown | 131,470 |

Researchers may use oligo(dT) beads to select mRNA, then use random primers to copy that RNA into cDNA. In that case **RNA enrichment** is poly(A) selection and **cDNA priming** is random primers. We require a primer description tied to the sequencing library or an explicit first-strand archive label. A kit name alone, an RNA capture step or a qPCR primer does not establish the library primer.

The review combined automated screening of 4,899 article texts and 8,351 supplementary files with searchable content, targeted checks of original methods and archive protocols, and checks of the study and library groups. Some text extracts were partial. A publication link can lead to a paper that reuses a dataset. **Unknown** means we could not establish the primer from the evidence checked. A method may still appear elsewhere.

[Download the cDNA priming audit](./cDNA_priming_audit.zip) for the decisions, evidence and search coverage, including why a primer could not be assigned. The review covers all 157,116 catalog records. Its historical inclusion flags reflect the earlier default view. The primer table above uses the latest duplicate decisions.

### Default display

| Column menu | Available | Shown by default |
|---|---:|---|
| **SeqOut** | 30 | Run accession, scientific name, layout, library selection, assay type, library source, platform, instrument model, read count, base count |
| **Additional information** | 16 | Sample composition, run cellular resolution, strandedness, RNA enrichment |

- Search either menu and check as many columns as you want. **Select all** and **Select none** apply to the entire open menu, even during a search. The counter shows selected and available columns.
- The table and CSV always use corrected SeqOut values, including supported fills and standardized labels. The original entries are preserved in the underlying data.
- **Reset default views** restores the 14 default columns while keeping your search and filters. The SeqOut header shows the color key for confirmed, unconfirmed and corrected values. If only the three color squares fit, hover over one or tap it to see what it means. Click a row to read the full record, including hidden fields and their evidence.
- **Export CSV** includes all matching runs and only the selected columns. SeqOut fields come first in menu order, followed by the selected additional fields. For the 30 selectable SeqOut columns alone, choose **Select all** in SeqOut and **Select none** in Additional information. Spreadsheet-sensitive strings are escaped.

### Reading the values

- **Platform** and **Instrument model** each appear once. Corrections use the same field as the submitted value. A standardized label can also reflect formatting or grouping.
- Teal cells indicate confirmation, gray indicates incomplete verification and amber indicates a correction or supported fill. Hover over an amber or gray cell or open the run to see the original value and reason. Blue identifies additional information.
- We filled missing scientific names where archive records supported them. For [SRR37634021](https://www.ncbi.nlm.nih.gov/sra/SRR37634021), the [project](https://www.ncbi.nlm.nih.gov/bioproject/1432457) and archive identify *Schizosaccharomyces pombe* (TaxID 4896). The table and CSV include the name when **Scientific name** is selected. The correction note records that the original field was blank.
- Corrected values use verified positive depth values where available. Unverified zero or negative placeholders appear as missing. SRA sequencing records have a distinct unit and remain separate from the read count. The records added from ENA use supplementary metadata, shown in blue.

## Snapshot and future updates

| Event | Date |
|---|---|
| [SeqOut bulk export](https://seqout.org/cli/python/parquet/) used for this snapshot | December 3, 2026 |
| SeqOut queried and bulk tables retrieved | December 23, 2026 Eastern time, corresponding to December 24 UTC |
| Bulk retrieval window | December 24, 2026, 04:19–04:34 UTC |
| Initial archive, taxonomy, duplicate and publication review | December 24, 2026 UTC |
| Fungal membership, sample composition and RNA enrichment reviews | December 25, 2026 Eastern time |
| Added purple Inferred badges to the table, filters and run details, version 71 | December 27, 2026 Eastern time |
| Moved Run alias, Library name and Sample alias into searchable run details, version 70 | December 27, 2026 Eastern time |
| Grouped related columns, removed Organism counts and added Location evidence, version 69 | December 27, 2026 Eastern time |
| Moved five supporting fields to run cards and the detailed export, verified linked IDs and filled 96 ENA counts, version 68 | December 27, 2026 Eastern time |
| Moved five sample fields to run cards, version 67 | December 27, 2026 Eastern time |
| Compared reported hosts with RNA sources and fungal composition, version 66 | December 27, 2026 Eastern time |
| Numbered evidence, country checks and a smaller column menu, version 65 | December 27, 2026 Eastern time |
| Updated assay labels, study links, library sources and sample eligibility, version 64 | December 27, 2026 Eastern time |
| Audit of all 54 fields, paper and BioSample corrections and one genomic DNA exclusion, version 62 | December 26, 2026 Eastern time |
| Cellular resolution review and separate confirmed and inferred bulk labels, version 60 | December 26, 2026 Eastern time |
| Composition evidence column and searchable Sample strain filter, version 59 | December 26, 2026 Eastern time |
| General search across all columns and detailed fields, version 57 | December 25, 2026 Eastern time |
| Duplicate status filter, group links and unmatched records, version 56 | December 25, 2026 Eastern time |

The evidence audit covered all 160,226 candidate accessions, including the separate ENA supplement. The initial catalog screen omitted 2,947 records with unsupported assays, DNA experiments, synthetic inputs or insufficient fungal evidence. The two earlier December 25 reviews set aside 131 controls. The cDNA review removed a further 32 runs, leaving 157,116 accessions before display filters. The version 62 review excluded one more genomic DNA run, leaving 157,115. Refreshes should repeat the source, composition, article, duplicate and species audits before updating the counts. The December 27 exclusions bring the total to 156,912.
