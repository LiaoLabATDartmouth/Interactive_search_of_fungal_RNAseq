# Fungal short-read RNA-seq

**[Open the live browser](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/)** · [Download for offline use](https://github.com/LiaoLabATDartmouth/Interactive_search_of_fungal_RNAseq/raw/refs/heads/main/Explore_Fungal_RNAseq.html) · About 75 MiB · Last updated December 24, 2026

The default view contains **153,272 SeqOut runs** across **18,323 studies**, including 103,057 paired-end and 50,215 single-end runs. This catalog covers short-read RNA sequencing associated with fungi, including single-cell, bulk and mixed samples. Unresolved records remain available for review. Selecting a run opens its evidence, source links and archive fields.

## Which runs should I use?

For published evidence, choose **Paper supports single fungus** in **Composition paper check**. This returns **34,987 runs** in the default view. To include direct archive evidence, choose **Confirmed single fungus** in **Sample composition**. Select a run to see what supports its classification.

| Sample composition | Runs | Interpretation |
|---|---:|---|
| Confirmed single fungus | 42,945 | The paper or a direct culture, cell or sample record supports one fungal source. |
| Single fungus reported | 83,122 | The record names one fungus. Whether the library came from that fungus alone is unresolved. |
| Mixed or genuinely uncertain | 27,205 | Includes documented mixtures, pooled strains, host samples and records with insufficient or conflicting evidence. |

These labels describe the reported biological inputs. They do not establish sequence purity, exclude incidental contamination or confirm a particular library preparation. Some studies have specialized RNA assays. Check the assay and methods for your intended use.

## Publication audit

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
- Across all three groups, the browser has sample-level assessments for 42,262 runs against 458 papers. The breakdown is 34,987 single-fungus runs, 4,800 with mixed inputs and 2,475 still uncertain. **Methods check** is a separate text comparison. **Prior library review** refers to the preparation audit and may cite another paper.

**Why read the methods?** [GSE211918](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE211918) focuses on budding yeast. The authors added fission yeast RNA to every sample as a standard, so all 109 runs count toward both species. In [GSE238170](https://pmc.ncbi.nlm.nih.gov/articles/PMC10681322/), the archive sample descriptions and study design distinguish 64 fungal control runs from 64 runs involving amoebae. A paper's subject alone cannot establish the input of each library.

## Counting species

The **Species** menu counts each run once for each identifiable species in the sample. Selecting multiple species returns their union, so a run still appears once. Members include documented fungal partners, biological spike-ins and nonfungal hosts. The original organism and archive lineage stay available for comparison.

The default view has **5,701 runs** with multiple named species and **5,767 runs** without a defensible species count. The 2,280 species names include nonfungal partners. The uncertain group retains 45 plant controls for traceability under **Composition basis → No fungal input established**. These controls contribute no species counts.

## Browse and export

- [Open the browser](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261224-16) in a recent desktop browser. The first load is about 75 MiB. The downloaded HTML works offline for searches and exports. Article and archive links require internet access.
- Search by run, BioProject, species, strain or keyword. Multiple choices within one filter match any selected value. Different filters apply together. Taxonomic rank selections must match the same organism. See the [instrument reference](INSTRUMENTS.md) for standardized names.
- **Cellular resolution** indicates the 3,120 supported single-cell libraries and 1,000 documented bulk libraries. Unspecified means cellular resolution is unresolved. **Assay type**, **Strandedness** and **RNA enrichment** are separate attributes.
- **Reset filters** restores the default run filters and hides duplicate copies. It keeps your column choices. Clear **Record source** to include the 411 additional ENA runs. Clear **Duplicate runs** as well to see all 157,279 accessions. Ambiguous duplicate matches stay visible.

### Choose columns and SeqOut values

The browser opens in **Compact view** with nine columns. The two menus above Taxonomy control the table and CSV independently of the run filters.

| Column menu | Available | Shown by default |
|---|---:|---|
| **SeqOut** | 54 | Run accession, scientific name, layout, platform, read count, base count |
| **Additional information** | 88 | Sample composition, strandedness, RNA enrichment |

- Search either menu and check as many columns as you want. **Select all** and **Select none** apply to the entire open menu, even during a search. The counter shows selected and available columns.
- Under **SeqOut values**, choose **Original** for the source values, including blanks, or **Corrected** (the default) for supported corrections, fills and standardized labels. This keeps your columns, additional information and run filters in place.
- **Compact view** restores the nine default columns. Filters and the choice of SeqOut values stay in place. **Jump to columns** lists visible sections. Click a row to read the full record, including hidden fields and their evidence.
- **Export CSV** includes all matching runs and only the selected columns. SeqOut fields come first in source order, followed by the selected additional fields. For all 54 original fields alone, choose **Original**, **Select all** in SeqOut and **Select none** in Additional information. Spreadsheet-sensitive strings are escaped.

### Reading the values

- **Platform** and **Instrument model** each appear once. Corrections use the same field as the submitted value. A standardized label can also reflect formatting or grouping.
- Teal cells indicate confirmation, gray indicates incomplete verification and amber indicates a correction or supported fill. Hover over an amber cell or open the run to see the original value and reason. Blue identifies additional information.
- Independent archive evidence filled **4,803 missing scientific names** across the full SeqOut snapshot. For [SRR37634021](https://www.ncbi.nlm.nih.gov/sra/SRR37634021), the [project](https://www.ncbi.nlm.nih.gov/bioproject/1432457) and archive identify *Schizosaccharomyces pombe* (TaxID 4896). The original display and its CSV retain the blank. The corrected view includes the name in the table and CSV when **Scientific name** is selected.
- Corrected values use verified positive depth values where available. Unresolved zero or negative placeholders appear as missing. SRA spots have a distinct unit and remain separate from the read count. ENA-only runs have no SeqOut row. If you include them, only the run identifier is available in the original SeqOut columns.

## Snapshot and future updates

| Event | Date |
|---|---|
| [SeqOut bulk export](https://seqout.org/cli/python/parquet/) used for this snapshot | December 3, 2026 |
| SeqOut queried and bulk tables retrieved | December 23, 2026 Eastern time, corresponding to December 24 UTC |
| Bulk retrieval window | December 24, 2026, 04:19–04:34 UTC |
| Archive, taxonomy, duplicate and publication review snapshot | December 24, 2026 UTC |

The evidence audit covered all 160,226 candidate accessions, including the separate ENA supplement. The initial catalog screen omitted 2,947 records with unsupported assays, DNA experiments, synthetic inputs or insufficient fungal evidence. Refreshes should repeat the source, composition, article, duplicate and species audits before updating the counts.
