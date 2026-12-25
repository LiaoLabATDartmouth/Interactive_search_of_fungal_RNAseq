# Fungal short-read RNA-seq

**[Open the live browser](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/)** · [Download for offline use](https://github.com/LiaoLabATDartmouth/Interactive_search_of_fungal_RNAseq/raw/refs/heads/main/Explore_Fungal_RNAseq.html) · About 77 MiB · Last updated December 25, 2026

The default view contains **153,109 SeqOut runs** across **18,321 studies**, including 102,911 paired-end and 50,198 single-end runs. This catalog covers short-read RNA sequencing associated with fungi, including single-cell, bulk and mixed samples. All primary TaxIDs fall under Fungi. The evidence for a fungal contribution varies by sample. Selecting a run opens its evidence, source links and archive fields.

**Unknown** indicates that the available evidence cannot establish a catalog assessment. Missing archive labels and instrument models retain **Unspecified**. Original SeqOut values are unchanged. The method review includes a table mapping previous field labels to their current names.

## Where did the fungus come from before RNA extraction?

**Fungal sample source** describes the final collection condition. Choose **Culture** if researchers grew the fungus in the lab before collecting it for RNA, even if they first isolated the strain from a host. For a single fungus grown separately, combine **Culture** with **Sample composition → One fungus grown in culture**. That gives 42,720 runs. Culture alone includes separately grown material combined later, co-cultures and records where the number of fungi is unclear.

| Fungal sample source | Default runs | What it means |
|---|---:|---|
| Culture | 94,126 | RNA came from fungus grown in the lab before collection. This includes strains regrown after isolation and fungi grown together. |
| Host tissue, cells or fluid | 4,608 | RNA came from host material containing a fungus, such as an infected leaf, lung, host cell or body fluid. |
| Spores or fungal tissue | 2,081 | RNA came from spores or fungal tissue such as a fruiting body. A final culture step could not be verified. |
| Environmental sample | 971 | RNA came from material in the environment or an experimental habitat, such as colonized wood or soil. |
| Fungal cells directly from host | 80 | RNA came from fungal cells collected directly from a host or after contact with host cells, without regrowth. |
| Unknown | 51,243 | RNA came from a sample whose collection conditions could not be verified. |

An example is [GSE171092](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE171092). The [human fluid sample](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM5218594) is in the direct collection group. The same study also has [laboratory cultures](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA718309). Each run follows its own experimental group.

The source review examined **105,935** previously Unknown runs and assigned **54,692** to a collection condition, including **51,476** additional Culture runs. Each run has a check record. The review combined automated archive and GEO checks with targeted review of papers and their experimental groups. A paper can cover both cultures and host tissues. Runs without enough evidence for the final collection condition remain **Unknown**.

Open a run and look for **Sample source evidence**. The [evidence download](./Sample_evidence.zip) records the dated decision, earlier label, supporting fields, publication locations, limitations and checks without a conclusive answer. The archive and a published article can describe the same experiment. Such reports are counted once per run.

A source can be known even when sample composition is unknown. For example, a cell culture label does not establish which species grew together. Conversely, identifying a single fungus does not establish how it was collected. A host name alone cannot settle either question. The original SeqOut host field is unchanged.

## What was sequenced?

Open **Sample composition** to identify which material was analyzed together. Select **Host sample with fungus** for tissue, cells or fluid containing the fungus.

### Filter by composition evidence

Composition evidence is a separate filter. In the table, the **Paper** badge appears when a publication supports the material or group assigned to that run. **Archive** appears when a submitted sample, experiment or library record contributes evidence. A sample can carry both badges. A typical example is a paper that identifies one fungus and a submission that describes its culture. A citation, species name or culture alone cannot establish that one fungus was sequenced separately.

Choose **From paper** or **From archive** to include all runs with that source. Choosing both options returns their union. Use **Both sources** to require both badges. A run counts once in the results. In the default view, 39,517 runs have paper evidence, 28,166 have archive evidence and 14,092 have both. Another 99,518 have unknown composition. An absence of evidence for a source can reflect gaps in the saved assessments.

A **Conflict** badge requires incompatible descriptions of the same sampled material. The review of 348 possible mismatches found no substantiated conflict in the saved composition evidence. As with other filters, a zero-count option stays hidden. Differences about a host name, archive assay code, earlier stage or degree of detail do not automatically imply a disagreement about composition. The review did not re-read every publication.

| Sample composition | Default runs | What it means |
|---|---:|---|
| One fungus grown in culture | 42,720 | Researchers grew one fungus separately in the lab. This includes cultures of a single hybrid strain. |
| Host sample with fungus | 3,824 | RNA came from tissue, fluid or cells of a plant, animal or person, and the sample included a fungus. |
| Multiple fungal species or strains | 2,365 | Researchers combined two or more fungal species or strains in one sample. |
| Several organisms, some unidentified | 1,700 | Several organisms were sampled together. The record does not identify all of them. |
| Samples mixed in the lab | 1,471 | Researchers deliberately added cells or RNA, often as a reference for comparison. |
| One fungus, unknown if cultured | 862 | Researchers identified one fungus in the sample. The available evidence does not establish a separate culture. |
| Fungus growing on wood | 314 | Researchers extracted RNA from wood where a fungus was growing. |
| Fungal sample after host contact | 214 | Researchers collected fungal material after contact with a host. See Fungal sample source to check for direct collection or regrowth. |
| Fungus grown with another organism | 121 | A fungus lived or grew with a partner such as a bacterium. The run may capture only one partner. |
| Unknown | 99,518 | The available information does not establish what was sampled. A species name alone is insufficient. |

**Fungal species listed** counts the fungal species identified in the evidence. One species is listed for 144,069 runs, multiple species for 3,339 and the number is unknown for 5,701. Naming a fungus does not establish that it was sequenced alone. Open a run to see the experimental group, sample source and supporting evidence. The classification describes reported material. No read-level purity check was performed.

[Download sample and library evidence](https://github.com/LiaoLabATDartmouth/Interactive_search_of_fungal_RNAseq/raw/refs/heads/main/Sample_evidence.zip) for every retained accession, the 54 full-length cDNA decisions and the cellular assessments. Composition_support.tsv documents each contributing source. See Guide.md for definitions and limitations.

### Example of fungal RNA capture from mouse lung

[Open SRR6503046 and its evidence](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261225-25&run=SRR6503046). Its filters are **Host sample with fungus**, **1 species** and **Host tissue, cells or fluid**. The [sample description](https://www.ncbi.nlm.nih.gov/biosample/SAMN08133245) and [published methods](https://pmc.ncbi.nlm.nih.gov/articles/PMC6127098/#Par10) identify infected mouse lung as the source of the RNA and *Aspergillus fumigatus* Af293 as the fungus studied. The submitted host field says Homo sapiens. The specimen description and methods identify the experimental host more precisely.

[SRR6503045](https://www.ncbi.nlm.nih.gov/sra/SRR6503045) and [SRR6503046](https://www.ncbi.nlm.nih.gov/sra/SRR6503046) share library IL100073468. Their combined 1,188,035,380 reads agree exactly with the sample group, replicate and total in [Supplementary Dataset 2, cells B1–B6](https://pmc-oa-opendata.s3.amazonaws.com/PMC6127098.1/41598_2018_31420_MOESM3_ESM.xlsx). This links the two runs to the fungal capture arm after poly(A) selection. The table reports 3,720,790 fungal alignments (0.31%) for the entire library. The run-specific percentage and the mouse fraction are unknown. The broad RNA enrichment filter retains the poly(A) step. Composition evidence records the additional capture.

## Cellular resolution

| Measured unit | Default runs | Meaning |
|---|---:|---|
| Bulk RNA-seq | 10,952 | RNA measured across a population of cells |
| Single-cell RNA-seq | 3,127 | RNA is measured separately for each cell, such as a yeast cell. Check Assay evidence for the cell type. |
| Single host cell RNA-seq | 251 | Each profile represents one host cell, such as an infected macrophage. It can contain several fungal cells. |
| Unknown | 138,779 | Insufficient evidence to assign a measurement unit |

This update integrates 10,200 earlier run-level assessments. A further ten bulk runs were identified in the cDNA review. Another 28,529 runs had only indirect hints of bulk preparation and remain Unknown. Single-nucleus RNA-seq can be displayed when supported at run level. No such assignment was verified in this review. A study-wide label cannot establish which samples came from a particular arm.

For example, [GSM3038582](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM3038582) is from the [macrophage study](https://pmc.ncbi.nlm.nih.gov/articles/PMC6453965/). Open [SRR6827228](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261225-25&run=SRR6827228) to see the host-cell assignment. The resolution audit identifies 42 cases where the submitted source label and the population-level methods disagree. The original values are preserved.

## Full-length cDNA review

The preparation label FL-cDNA alone cannot determine assay scope. Of 54 original runs, 22 across 12 experiments and five studies have evidence for transcriptome RNA sequencing. They appear as RNA-seq in the assay filter and corrected view. Choose **Original** to see the deposited strategy. The other 32 are documented in the downloadable evidence tables.

- The [targeted URA3 libraries](https://www.ebi.ac.uk/ena/browser/view/ERX12238308) account for 29 exclusions. Each has a corresponding [expression library](https://www.ebi.ac.uk/ena/browser/view/ERX12238307) that remains searchable.
- Two runs measured [a pool of four oligoribonucleotides](https://www.ebi.ac.uk/ena/browser/view/SRS004382). One other run was [direct RNA profiling of polyadenylation sites](https://www.ebi.ac.uk/ena/browser/view/SRP003929).
- The [wheat rust paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC5295586/#s9) and its [supplementary methods](https://pmc-oa-opendata.s3.amazonaws.com/PMC5295586.1/361FileS1.docx) support seven bulk, poly(A)-selected runs. Five concern spores and two concern infected wheat. The evidence notes a discrepancy in the germination time.
- Three yeast profiles match [Table 1 in the original publication](https://genome.cshlp.org/content/20/4/519.full.pdf#page=2) by alias and read count. Two fragmented replicates lack that exact link and retain Unknown enrichment and resolution.

The earlier [composition review](https://github.com/LiaoLabATDartmouth/Interactive_search_of_fungal_RNAseq/raw/refs/heads/main/Composition_audit.zip) remains available for historical comparisons. The new evidence download includes a crosswalk for 27 historical identifiers.

## Publication audit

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

**Taxonomy covers fungal lineages only.** All 3,194 original primary TaxIDs were checked against the December 24 NCBI fungal taxonomy. The only domain is Eukaryota and the only kingdom is Fungi. See **Fungal sample source** for collection conditions. Organism associations are preserved in the evidence records.

After the earlier 83 plant control exclusions, we set aside 48 further runs without established fungal input. The audit preserves these accessions and the reasons for exclusion.

- The archive identifies 12 mock plant samples in [PRJNA1279063](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1279063) and three uninfected silkworm samples in [PRJNA1273716](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1273716).
- The [silkworm study](https://link.springer.com/article/10.1186/s12864-025-11762-z) and library groups support treating 27 runs as uninfected controls in PRJNA549766.
- Sample titles and the [epithelial cell study](https://pmc.ncbi.nlm.nih.gov/articles/PMC13309572/#Par60) identify six host-only controls in PRJNA1460316. The fungal treatment groups remain searchable.

- The **Species** filter includes 2,237 fungal species names in the default view. A run contributes once to each supported fungus and once to the total for any combination of filters. There are 3,339 runs with multiple identified fungi.
- For 5,701 runs the fungal evidence supports no specific species count. Search by a broader rank or the archive name. **Species counted** lists the assigned fungi. The taxonomy columns retain the submitted lineage.

## RNA enrichment

**RNA enrichment** describes the RNA selection or depletion method. Being a control is an experimental role. A control with a documented selection method appears under that method. If the record only identifies a comparison or background sample, its method is **Unknown**.

**Targeted RNA selection** covers a defined fraction, such as size-selected small RNAs, RNA isolated from a cellular compartment or RNA purified by affinity. A method label describes the preparation and does not imply that the target was recovered successfully. Open **Enrichment evidence** for the specific technique, any additional steps and evidence about the comparison group. Check this information before using a run as a conventional transcriptome.

| RNA enrichment | Default runs |
|---|---:|
| Poly(A) selection | 38,542 |
| rRNA depletion | 8,664 |
| Targeted RNA selection + rRNA depletion | 1,330 |
| Targeted RNA selection | 1,098 |
| Unenriched total RNA | 105 |
| Poly(A) selection + rRNA depletion | 89 |
| Unknown | 103,281 |

Ten additional poly(A) assignments come from the current full-length cDNA review. The 32 excluded runs previously had Unknown enrichment.

### Method review on December 25, 2026

Of 1,139 default runs in the old category, 1,098 retained evidence of targeted selection. The 41 that moved to Unknown comprised 36 samples without the NAD capture treatment, three without metabolic labeling and two mock immunoprecipitations. One additional background sample, [GSM2904903](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM2904903), had documented rRNA depletion but lacked the label required for nascent RNA capture. That run is counted under rRNA depletion. The sample evidence retains the background designation.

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

### Examples you can reproduce

- Search for `"Two rounds of oligo(dT) capture"`. The [yeast isolate series](https://pmc.ncbi.nlm.nih.gov/articles/PMC11176082/#Par33) has **1,048 runs** under **Poly(A) selection**. Repeating the same purification does not add another method. The article reports 1,046 samples. The archive counts sequencing runs. In a [separate eight-run series](https://pmc.ncbi.nlm.nih.gov/articles/PMC11363252/#s13), the authors also used riboPOOL, so those eight appear under **Poly(A) selection + rRNA depletion**.
- Search for `"4TU nascent RNA capture"`. All **879 runs** now appear under **Targeted RNA selection + rRNA depletion**. The [library preparation](https://pmc.ncbi.nlm.nih.gov/articles/PMC12882699/#P41) selected newly synthesized RNA and then removed rRNA. The ordinary rRNA depletion filter excludes these libraries.
- The **71** new unenriched total RNA runs come from eight articles. Enrichment alone does not establish assembly suitability. For example, [24 runs used size-selected 30–50 nt fragments](https://pmc.ncbi.nlm.nih.gov/articles/PMC6382079/#P38), and [another six retained a high proportion of rRNA](https://pmc.ncbi.nlm.nih.gov/articles/PMC3276176/#s15).
- The [paper for GSE342733](https://pmc.ncbi.nlm.nih.gov/articles/PMC13729134/#s4-4) reports Ribo-Zero and [a corresponding GEO sample](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM9937389) describes poly(A) capture. These four runs remain Unknown. Two different accounts do not establish sequential treatment.

[Download the enrichment audit](https://github.com/LiaoLabATDartmouth/Interactive_search_of_fungal_RNAseq/raw/refs/heads/main/Enrichment_audit.zip). Filter `default_view` to 1 to reproduce the historical counts from that release. The archive includes the complete run table, search coverage for every previous Unknown, separate paper and GEO evidence tables with locations and limitations, and a list of the 71 newly identified unenriched runs. The summary above refers to the default view. The files also cover the additional ENA records and hidden duplicates.

## Browse and export

Each filter option has a short explanation below its name. Taxonomy choices show broader groups from the recorded fungal lineage. Hover over a filter name to see what that field measures. Within one field, runs can match any selected option. Different fields apply together. The two preparation menus that describe alternative types of article evidence warn before one replaces the other.

- [Open the browser](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261225-25) in a recent desktop browser. The first load is about 77 MiB. The downloaded HTML works offline for searches and exports. Article and archive links require internet access.
- Search by run, BioProject, species, strain or keyword. Multiple choices within one filter match any selected value. Different filters apply together. Taxonomic rank selections must match the same organism. See the [instrument reference](INSTRUMENTS.md) for standardized names.
- **Cellular resolution** identifies the unit used to measure RNA. Open Run assay evidence for the sample-specific assessment.
- **Reset filters** restores the default run filters and hides duplicate copies. It keeps your column choices. Clear **Record source** to include the 411 additional ENA runs. Clear **Duplicate runs** as well to see all 157,116 accessions. Ambiguous duplicate matches stay visible.

### Choose columns and SeqOut values

The browser opens in **Compact view** with ten columns. The two menus above Taxonomy control the table and CSV independently of the run filters.

| Column menu | Available | Shown by default |
|---|---:|---|
| **SeqOut** | 54 | Run accession, scientific name, layout, platform, read count, base count |
| **Additional information** | 89 | Sample composition, cellular resolution, strandedness, RNA enrichment |

- Search either menu and check as many columns as you want. **Select all** and **Select none** apply to the entire open menu, even during a search. The counter shows selected and available columns.
- Under **SeqOut values**, choose **Original** for the source values, including blanks, or **Corrected** (the default) for supported corrections, fills and standardized labels. This keeps your columns, additional information and run filters in place.
- **Compact view** restores the ten default columns. Filters and the choice of SeqOut values stay in place. **Jump to columns** lists visible sections. Click a row to read the full record, including hidden fields and their evidence.
- **Export CSV** includes all matching runs and only the selected columns. SeqOut fields come first in source order, followed by the selected additional fields. For all 54 original fields alone, choose **Original**, **Select all** in SeqOut and **Select none** in Additional information. Spreadsheet-sensitive strings are escaped.

### Reading the values

- **Platform** and **Instrument model** each appear once. Corrections use the same field as the submitted value. A standardized label can also reflect formatting or grouping.
- Teal cells indicate confirmation, gray indicates incomplete verification and amber indicates a correction or supported fill. Hover over an amber cell or open the run to see the original value and reason. Blue identifies additional information.
- Independent archive evidence filled **4,803 missing scientific names** across the full SeqOut snapshot. For [SRR37634021](https://www.ncbi.nlm.nih.gov/sra/SRR37634021), the [project](https://www.ncbi.nlm.nih.gov/bioproject/1432457) and archive identify *Schizosaccharomyces pombe* (TaxID 4896). The original display and its CSV retain the blank. The corrected view includes the name in the table and CSV when **Scientific name** is selected.
- Corrected values use verified positive depth values where available. Unverified zero or negative placeholders appear as missing. SRA spots have a distinct unit and remain separate from the read count. ENA-only runs have no SeqOut row. If you include them, only the run identifier is available in the original SeqOut columns.

## Snapshot and future updates

| Event | Date |
|---|---|
| [SeqOut bulk export](https://seqout.org/cli/python/parquet/) used for this snapshot | December 3, 2026 |
| SeqOut queried and bulk tables retrieved | December 23, 2026 Eastern time, corresponding to December 24 UTC |
| Bulk retrieval window | December 24, 2026, 04:19–04:34 UTC |
| Archive, taxonomy, duplicate and publication review snapshot | December 24, 2026 UTC |
| Fungal membership, sample composition and RNA enrichment reviews | December 25, 2026 Eastern time |

The evidence audit covered all 160,226 candidate accessions, including the separate ENA supplement. The initial catalog screen omitted 2,947 records with unsupported assays, DNA experiments, synthetic inputs or insufficient fungal evidence. The two earlier December 25 reviews set aside 131 controls. The cDNA review removed a further 32 runs, leaving 157,116 accessions before display filters. Refreshes should repeat the source, composition, article, duplicate and species audits before updating the counts.
