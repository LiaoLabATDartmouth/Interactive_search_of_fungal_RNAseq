# Fungal short-read RNA-seq

**[Open the live browser](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/)** · [Download for offline use](https://github.com/LiaoLabATDartmouth/Interactive_search_of_fungal_RNAseq/raw/refs/heads/main/Explore_Fungal_RNAseq.html) · About 75 MiB · Last updated December 24, 2026

The default view contains **153,272 SeqOut runs** across **18,323 studies**, including 103,057 paired-end and 50,215 single-end runs. This catalog covers fungal short-read RNA-seq, including single-cell, bulk and mixed samples. Unresolved records remain available for review. Selecting a run opens its evidence, source links and archive fields.

## Which runs should I use?

| Sample composition | SeqOut runs | Evidence |
|---|---:|---|
| Confirmed single fungus | 21,863 | The identified experimental arm, culture record or individual cell supports one fungal source. |
| Single fungus reported | 103,174 | A single species is reported, with insufficient evidence to establish isolation. |
| Mixed or genuinely uncertain | 28,235 | Includes communities, infected tissue, pooled strains, biological spike-ins and unresolved inputs. |

For a published single-fungus experiment, choose **Paper supports single fungus** under **Composition paper check**. For broader coverage, select **Confirmed single fungus** and **Single fungus reported** in **Sample composition**. Use **Composition basis** to distinguish known mixtures from incomplete evidence. No read-level purity testing was performed.

## How papers were checked

We compared the archive identifiers with BioProject, GEO, ENA, PubMed, Europe PMC and available article text. We searched for specific accessions, linked series and study aliases, then checked whether the experiment applied to the sample. An article may describe more than one treatment or reuse someone else's data.

- **19,927 runs** were assessed against experimental arms or designs in **81 original articles**. They include 15,760 with evidence for a single fungus, 2,300 with mixed inputs and 1,867 that remained unresolved. Linked duplicate records identify the original accession in the evidence.
- **48,674 runs** lacked an identifiable paper. For the other 84,671, article evidence was limited to automated checks, possible citations, incomplete full text or uncertain sample linkage. Unpublished and inaccessible material can leave gaps.
- **Methods check** compares available methods text with species, strain, instrument platform, layout and enrichment evidence. A possible difference merits review because a paper can describe several experiments. A single matching field does not validate every other field.
- **Prior library review** records the earlier preparation audit. It can refer to a different paper or lack an article that the newer composition search found. The current check appears in **Composition paper check** and **Composition publication**.

In [PRJNA588316](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA588316), three *Fusarium* controls and three co-cultures share a project. The [original study](https://www.frontiersin.org/journals/microbiology/articles/10.3389/fmicb.2021.724842/full) identifies the second fungus in the co-cultures. The archive host field alone never assigns another species.

## Counting species

The **Species** menu counts each run once for each identifiable species in the sample. Selecting multiple species returns their union, so a run still appears once. Members can include fungal partners, biological spike-ins and nonfungal hosts supported by the experimental arm. The submitted organism and its original NCBI lineage remain visible separately. A sample may contain other unidentified organisms.

The default view has **3,398 runs** with multiple named species and **5,737 runs** without a defensible species-level count. The 2,272 names include nonfungal partners. The number of reads attributable to each participant was not measured.

## Browse and export

- [Open the browser](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261224-12) in a recent desktop browser. The first load is about 75 MiB. The downloaded HTML works offline for searches and exports. Article and archive links require internet access.
- Search by run, BioProject, species, strain or keyword. Multiple choices within one filter match any selected value. Different filters apply together. Taxonomic rank selections must match the same organism. See the [instrument reference](INSTRUMENTS.md) for standardized names.
- **Cellular resolution** indicates the 3,120 supported single-cell libraries and 1,000 documented bulk libraries. Unspecified means cellular resolution is unresolved. **Assay type**, **Strandedness** and **RNA enrichment** are separate attributes.
- **Reset filters** restores the default SeqOut view and hides duplicate copies. Clear **Record source** to include the 411 additional ENA runs. Clear **Duplicate runs** as well to see all 157,279 accessions. Ambiguous duplicate matches stay visible.

### Choose a display

| Display | What you see and export |
|---|---|
| SeqOut original values | The 54 source fields, including missing values and the original archive labels. |
| SeqOut corrected values | The same 54 fields with supported corrections, fills and standardized labels. |
| SeqOut corrected values + additional information | The default. The corrected fields come first, followed by 88 fields for sample composition, preparation, publication evidence, archive links, quality checks, taxonomy and duplicates. |

Switching displays preserves the selected runs. Filters use audited classifications in every display. **Jump to columns** moves to a section, and **Additional information →** skips the source fields. Open a run for details in the selected display.

- **Platform** and **Instrument model** each appear once. Corrections use the same field as the submitted value. A standardized label can also reflect formatting or grouping.
- Teal cells indicate confirmation, gray indicates incomplete verification and amber indicates a correction or supported fill. Hover over an amber cell or open the run to see the original value and reason. Blue identifies additional information.
- Independent archive evidence filled **4,803 missing scientific names** across the full SeqOut snapshot. For [SRR37634021](https://www.ncbi.nlm.nih.gov/sra/SRR37634021), the [project](https://www.ncbi.nlm.nih.gov/bioproject/1432457) and archive identify *Schizosaccharomyces pombe* (TaxID 4896). The original display and its CSV retain the blank. Both corrected displays and their CSVs contain the name.
- Corrected views use verified positive depth values where available. Unresolved zero or negative placeholders appear as missing. SRA spots have a distinct unit and remain separate from the read count. ENA-only runs have no SeqOut row. If you include them, the original display provides just the run identifier.
- **Export CSV** includes all filtered runs and the fields in the selected display. The first 54 column names and their order are the same in all three exports. Spreadsheet-sensitive strings are escaped.

## Snapshot and future updates

| Event | Date |
|---|---|
| [SeqOut bulk export](https://seqout.org/cli/python/parquet/) used for this snapshot | December 3, 2026 |
| SeqOut queried and bulk tables retrieved | December 23, 2026 Eastern time, corresponding to December 24 UTC |
| Bulk retrieval window | December 24, 2026, 04:19–04:34 UTC |
| Archive, taxonomy, duplicate and publication audit completed | December 24, 2026 UTC |

The evidence audit covered all 160,226 candidate accessions, including the separate ENA supplement. The catalog omits 2,947 records with unsupported assays, DNA experiments, synthetic inputs or insufficient fungal evidence. Refreshes should repeat the source, composition, article, duplicate and species audits before updating the counts.
