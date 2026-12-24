# Single-fungus short-read RNA-seq

**[Open the live browser](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/)** · [Download for offline use](https://github.com/LiaoLabATDartmouth/Interactive_search_of_fungal_RNAseq/raw/refs/heads/main/Explore_Fungal_RNAseq.html) · About 46 MiB · Last updated December 24, 2026

Search **86,694 runs from 1,649 fungal species** across 13,171 studies. The catalog includes 57,282 paired-end and 29,412 single-end runs after hiding confirmed duplicate copies. All enrichment methods and short-read platforms are eligible.

**Start with Cellular resolution** to see single-cell or bulk libraries. **Unspecified** means the metadata support single-fungus RNA sequencing but do not establish how many cells contributed to a library.

## Open the browser

**Online** — [Open the interactive catalog](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261224-10) in a recent desktop browser. No GitHub account or installation is needed. The first visit loads the full catalog, so allow time for the table to appear.

**Offline** — [Save the HTML file](https://github.com/LiaoLabATDartmouth/Interactive_search_of_fungal_RNAseq/raw/refs/heads/main/Explore_Fungal_RNAseq.html) and open `Explore_Fungal_RNAseq.html` in Chrome, Edge, Firefox or Safari. If GitHub opens a preview, select **Download raw file**.

The viewer and metadata are bundled together. Searches, filters and CSV exports run in your browser. Links to papers and archive records require internet access.

## Search and export

- Search for a species, strain, accession or keyword. Complete run and BioProject accessions match exactly. Use quotation marks for an exact phrase, such as `"Candida glabrata"`.
- All 44 filter menus support multiple selections. Open a menu, check one or more options and choose **Done**. Results update immediately. A run can match **any** checked option in one filter and must satisfy **every** active filter.
- Search inside a menu without losing previous choices. **Check matches** adds every option that matches the menu search. The species menu searches recorded synonyms, so *Candida glabrata* also finds *Nakaseomyces glabratus*.
- A **+1** badge indicates one additional choice. In the open menu, select the checked count to review your choices. Uncheck individual items or use **Clear** to remove that filter.
- Menus list matching options by run count, highest first, with unknown and unresolved values last. Ties are alphabetical. Options with zero matches disappear until you broaden the search or change a filter. If a previous selection loses all matches, click the selected count to review or remove it.
- Each option shows its own run count under the other active filters. The menu footer shows the combined number of matching runs. Some categories overlap, and some records have missing values. Each run ID appears once in the results and CSV.
- Hover over a column heading or filter label for its definition. Open **Explanations → Column definitions** to search for a term on any device. Select a run ID to view its full record, library evidence and article links.
- **Reset filters** restores the single-fungus catalog with confirmed duplicates hidden. Clear **Duplicate runs** to see all 87,593 eligible accessions. The 899 duplicate copies belong to 843 matched groups. Use the Duplicate audit view to compare group members. Possible matches remain visible.
- **Export CSV** includes 153 columns. The first 54 contain the run accession and source fields. The remaining 99 include additional metadata, evidence, assignments and corrections. Formula-like text is escaped for spreadsheets. The export preserves the isolate column for compatibility even though this snapshot has no isolate-rank records.
- The taxonomy controls cover 22 populated [NCBI ranks](https://ftp.ncbi.nlm.nih.gov/pub/taxonomy/). The strain rank differs from a submitted strain label. The [instrument reference](INSTRUMENTS.md) lists all platform, family and model counts.

## How to read the filters

| Question | Filter | Interpretation |
|---|---|---|
| Was an individual cell measured? | Cellular resolution | 2,929 single-cell runs, 825 documented bulk runs and 82,940 with unspecified resolution. The last group likely includes many conventional bulk libraries. |
| Which RNA assay was reported? | Assay type | RNA-seq includes strand-specific RNA-seq. Small and noncoding RNA assays have separate labels. This catalog includes specialized RNA experiments. |
| Does the library preserve strand? | Strandedness | Stranded, unstranded or unresolved. This is an assessment of available descriptions and protocols. |
| Which RNA went into the library? | RNA enrichment | Look for poly(A) selection, rRNA depletion or explicitly unenriched total RNA. Combined treatments are listed separately. Unresolved is never evidence of no enrichment. |
| How reliable is that assessment? | Enrichment source | A sample record or a matched paper can identify the study arm. Archive text is a clue and can mention other libraries. Select a run for the supporting evidence. |
| How was cDNA made or amplified? | cDNA priming and Amplification | A reported primer and an amplification method describe different steps. An oligo(dT) primer alone cannot establish a separate poly(A) capture step. |
| What did the submitter call it? | Archive source and Archive method | Source describes the starting material. The selection field mixes different preparation steps. Original SeqOut values remain available for comparison. |

**Why cDNA and RT-PCR are common.** The [archive vocabulary](https://www.ddbj.nig.ac.jp/dra/metadata-e.html) allows both labels. cDNA is DNA copied from RNA. RT-PCR combines reverse transcription with amplification. Neither establishes which RNA fraction the lab retained. In [PRJNA673133](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA673133), all 252 runs say cDNA. Sample attributes distinguish 108 poly(A) selections, 120 rRNA depletions and 24 unenriched controls. These are 63 BioSamples with four runs each.

For higher-confidence depletion evidence, select **rRNA depleted** under **Reviewed library prep**. This returns 136 runs. The broader **RNA enrichment** filter includes archival clues. Check for other treatments before using those records. **Prep clues in paper** may describe another experiment. Selecting that filter clears Reviewed library prep and vice versa.

## What qualifies as one fungus?

The original search collected 160,226 candidate accessions. The published subset requires RNA sequencing on a reported short-read platform, one species-level fungal assignment, one BioSample and supporting information about the strain, fungal material, culture or individual cell. The screen uses names, sample attributes, experimental designs, protocols, duplicate links, taxonomy and selected publications. Opening a run shows **Composition evidence** and **Assay evidence**. No reads were analyzed.

- Community and metatranscriptomic records, host mixtures, pooled strains, ambiguous fungal identities and unsupported assays were removed from the published file. Clearing filters cannot bring them back. The screen is deliberately conservative. It can omit genuine single-fungus experiments when the host is recorded, the study describes several arms or the record lacks detail.
- An archive source of GENOMIC or OTHER can conflict with the experiment description. The catalog retains 68 genomic-labeled runs with RNA evidence from protocols or publications and 304 runs labeled OTHER with supporting evidence. The archive labels remain visible. Whole-genome, DNA-based chromatin and uncertain assays are excluded when identified.
- The [single-cell reporting guidelines](https://pmc.ncbi.nlm.nih.gov/articles/PMC9302581/) distinguish cell isolation from downstream preparation. A study flag or a low-input kit alone is insufficient. In PRJEB29696, 2,026 individual wells report one cell. The screen excludes the 780 unmatched wells that lack this confirmation.
- These checks evaluate the submitted evidence. They cannot prove sample purity, rule out contamination or guarantee whole-transcriptome coverage.

## What the colors mean

Every table view groups **SeqOut** fields on the left under a teal banner and **Additional information** on the right under a blue banner. The right side groups standardized fields, archive checks and findings from papers. Select **Combined table** for all table columns or click a run ID for the complete record. On small screens, scroll horizontally. The run ID stays visible.

| Cell | Meaning |
|---|---|
| Teal | Confirmed against a separately checked archive record or a publication linked by accession. |
| Gray | Missing, unconfirmed or disputed. Some fields have no independent check. Gray alone does not imply an error. |
| Amber ↺ | Corrected for display. Hover, focus, or tap to see the original value and evidence. |
| Blue | Additional information, including records supplied directly by ENA and methods identified from papers. |

There are 2,330 display corrections across 1,244 records. The CSV records the original value and exports the corrections separately. Archive agreement establishes how a record was deposited. It cannot independently confirm the contents of a sequencing tube.

## Snapshot and future updates

| Event | Date |
|---|---|
| [SeqOut bulk export](https://seqout.org/cli/python/parquet/) used for this snapshot | December 3, 2026 |
| SeqOut queried and bulk tables retrieved | December 23, 2026 Eastern time, corresponding to December 24 UTC |
| Bulk retrieval window | December 24, 2026, 04:19–04:34 UTC |
| Archive, taxonomy, duplicate and publication audit completed | December 24, 2026 UTC |

The retained catalog includes 160 supplementary ENA accessions. They can link to SeqOut study information even when no matching SeqOut run record was available.

This is a dated snapshot. To refresh it, compare the SeqOut export date, repeat the archive, sample, assay and duplicate audits, and rerun the browser and CSV verification before publishing.
