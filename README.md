# Fungal short-read RNA-seq

**[Open the live browser](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/)** · [Download for offline use](https://github.com/LiaoLabATDartmouth/Interactive_search_of_fungal_RNAseq/raw/refs/heads/main/Explore_Fungal_RNAseq.html) · About 76 MiB · Last updated December 25, 2026

The default view contains **153,189 SeqOut runs** across **18,323 studies**, including 102,985 paired-end and 50,204 single-end runs. This catalog covers short-read RNA sequencing associated with fungi, including single-cell, bulk and mixed samples. All primary TaxIDs fall under Fungi. Mixed runs stay in the catalog when they include a fungal source. Selecting a run opens its evidence, source links and archive fields.

## Which runs should I use?

For published evidence, choose **Paper supports single fungus** in **Composition paper check**. This returns **34,987 runs** in the default view. To include direct archive evidence, choose **Confirmed single fungus** in **Sample composition**. Select a run to see what supports its classification.

| Sample composition | Runs | Interpretation |
|---|---:|---|
| Confirmed single fungus | 42,945 | The paper or a direct culture, cell or sample record supports one fungal source. |
| Single fungus reported | 83,117 | The record names one fungus. Whether the library came from that fungus alone is unresolved. |
| Mixed or genuinely uncertain | 27,127 | Includes documented mixtures, pooled strains, host samples and records with insufficient or conflicting evidence. |

These labels describe the reported biological inputs. They do not establish sequence purity, exclude incidental contamination or confirm a particular library preparation. Some studies have specialized RNA assays. Check the assay and methods for your intended use.

## Publication audit

The publication audit below is a **December 24 snapshot**. It includes 83 controls later excluded from the searchable catalog. The current counts appear above. The historical links and evidence are preserved for comparison.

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

**Taxonomy covers fungal lineages only.** The only domain is Eukaryota and the only kingdom is Fungi. All 3,194 original primary TaxIDs were checked against the December 24 NCBI fungal taxonomy. Older menus included 43 non-fungal partners in mixed samples. Among the default runs, 2,897 name such partners, including 89 with bacteria. The catalog retains these organisms in **Species evidence** and source records for context.

We excluded **83 plant controls** where fungal input was absent or could not be established. This includes 45 controls already flagged, 23 further likely host-only controls and 15 ambiguous mock controls. Labels and protocols distinguish controls from inoculated samples in the same project. The filter is based on records and cannot establish the contents of individual reads.

- The **Species** filter includes 2,237 fungal species names in the default view. A run contributes once to each supported fungus and once to the total for any combination of filters. There are 2,813 runs with multiple identified fungi.
- For 5,704 runs the fungal evidence supports no specific species count. Search by a broader rank or the archive name. **Species counted** lists the assigned fungi. The taxonomy columns retain the submitted lineage.

## RNA enrichment

The December 25 follow-up screened the **116,135** runs previously labeled Unknown in the default SeqOut view. We assigned **12,847** of them to existing categories. The original SeqOut fields and all previously assigned enrichment methods remain unchanged. Open a run and look under **Library preparation** for **Enrichment source** and **Enrichment evidence**.

| RNA enrichment | Previous runs | Change | Current runs | Interpretation |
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
- Search for `"4TU nascent RNA capture"`. All **879 runs** appear under **Targeted fraction + rRNA depletion**. The [library preparation](https://pmc.ncbi.nlm.nih.gov/articles/PMC12882699/#P41) selected newly synthesized RNA and then removed rRNA. The ordinary rRNA depletion filter excludes these libraries.
- The **71** new unenriched total RNA runs come from eight articles. Enrichment alone does not establish assembly suitability. For example, [24 runs used size-selected 30–50 nt fragments](https://pmc.ncbi.nlm.nih.gov/articles/PMC6382079/#P38), and [another six retained a high proportion of rRNA](https://pmc.ncbi.nlm.nih.gov/articles/PMC3276176/#s15).
- The [paper for GSE342733](https://pmc.ncbi.nlm.nih.gov/articles/PMC13729134/#s4-4) reports Ribo-Zero and [a corresponding GEO sample](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM9937389) describes poly(A) capture. These four runs remain Unknown. Two different accounts do not establish sequential treatment.

[Download the enrichment audit](https://github.com/LiaoLabATDartmouth/Interactive_search_of_fungal_RNAseq/raw/refs/heads/main/Enrichment_audit.zip). Filter `default_view` to 1 to reproduce the counts. The archive includes the complete run table, search coverage for every previous Unknown, separate paper and GEO evidence tables with locations and limitations, and a list of the 71 newly identified unenriched runs. The summary above refers to the default view. The files also cover the additional ENA records and hidden duplicates.

## Browse and export

- [Open the browser](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261225-18) in a recent desktop browser. The first load is about 76 MiB. The downloaded HTML works offline for searches and exports. Article and archive links require internet access.
- Search by run, BioProject, species, strain or keyword. Multiple choices within one filter match any selected value. Different filters apply together. Taxonomic rank selections must match the same organism. See the [instrument reference](INSTRUMENTS.md) for standardized names.
- **Cellular resolution** indicates the 3,120 supported single-cell libraries and 1,000 documented bulk libraries. Unspecified means cellular resolution is unresolved. **Assay type**, **Strandedness** and **RNA enrichment** are separate attributes.
- **Reset filters** restores the default run filters and hides duplicate copies. It keeps your column choices. Clear **Record source** to include the 411 additional ENA runs. Clear **Duplicate runs** as well to see all 157,196 accessions. Ambiguous duplicate matches stay visible.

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
| Fungal membership and RNA enrichment review | December 25, 2026 Eastern time |

The evidence audit covered all 160,226 candidate accessions, including the separate ENA supplement. The initial catalog screen omitted 2,947 records with unsupported assays, DNA experiments, synthetic inputs or insufficient fungal evidence. The December 25 review removed a further 83 controls, leaving 157,196 accessions before display filters. Refreshes should repeat the source, composition, article, duplicate and species audits before updating the counts.
