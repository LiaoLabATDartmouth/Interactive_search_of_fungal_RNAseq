# Fungal short-read RNA-seq browser

**[Open the live browser](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/)** · [Download for offline use](https://github.com/LiaoLabATDartmouth/Interactive_search_of_fungal_RNAseq/raw/refs/heads/main/Explore_Fungal_RNAseq.html) · About 96 MiB · Last updated December 24, 2026

Search **147,822 fungal short-read RNA-seq runs** in the default view. The collection covers 2,635 species-rank taxon IDs and includes 98,779 paired-end and 49,043 single-end runs. It includes Illumina and other short-read platforms and all library selections, including poly(A) enrichment.

## Open the browser

**Online** — [Open the interactive catalog](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261224-5) in a recent desktop browser. No GitHub account or installation is needed. The first visit loads the full catalog, so allow time for the table to appear.

**Offline** — [Save the HTML file](https://github.com/LiaoLabATDartmouth/Interactive_search_of_fungal_RNAseq/raw/refs/heads/main/Explore_Fungal_RNAseq.html) and open `Explore_Fungal_RNAseq.html` in Chrome, Edge, Firefox or Safari. If GitHub opens a preview, select **Download raw file**.

The viewer and metadata are bundled together. Searches, filters and CSV exports run in your browser. Links to papers and archive records require internet access.

## Search and export

- Search for a species, strain, accession or keyword. Use quotation marks for an exact phrase, such as `"Candida glabrata"`.
- All 40 filter menus support multiple selections. Open a menu, check one or more options and choose **Done**. Results update immediately. A run can match **any** checked option in one filter and must satisfy **every** active filter.
- Search inside a menu without losing previous choices. **Check matches** adds every option that matches the menu search. The species menu searches recorded synonyms, so *Candida glabrata* also finds *Nakaseomyces glabratus*.
- A **+1** badge indicates one additional choice. In the open menu, select the checked count to review your choices. Uncheck individual items or use **Clear** to remove that filter.
- Menus list matching options by run count, highest first, with alphabetical ties. Options with zero matches disappear until you broaden the search or change a filter. If a previous selection loses all matches, click the selected count to review or remove it.
- Each option shows its own run count under the other active filters. The menu footer shows the combined number of matching runs. Some categories overlap, and some records have missing values. Each run ID appears once in the results and CSV.
- Hover over a column heading or filter label for its definition. Open **Explanations → Column definitions** to search for a term on any device. Select a run ID to view its full record, library evidence and article links.
- To find reviewed rRNA-depleted libraries, choose **Reset filters**, then **rRNA depleted** under **Reviewed library prep**. This snapshot returns 189 runs. Selecting a preparation clue from a paper clears the reviewed method, and vice versa.
- **Reset filters** restores the default fungal short-read view and hides confirmed duplicate rows. For the complete audit inventory, reset first, then use **Clear** in both **Fungal RNA-seq check** and **Duplicate runs**.
- **Export CSV** saves all matching rows across all pages with 136 fields. The first 108 fields are unchanged. The 28 new fields include four standardized labels, 23 taxonomic ranks and a list of named clades. Filter first for a smaller file.

The default menu has 2,711 taxon names. A further 206 names occur only in runs marked **Possibly mixed**, **Needs review** or **Outside criteria**. The species total above the table counts distinct species-level taxonomy IDs. The menu also includes names at other taxonomic ranks.

### Example with two species and two library methods

Starting from **Reset filters**, select *Candida albicans* and *Saccharomyces cerevisiae* in **Species or taxon**. In **Reviewed library prep**, check **rRNA depleted** and **Poly(A) selected**. This snapshot returns 3,823 runs across the two species and two preparation methods.

## How to read the filters

- **Taxonomy** includes all 23 formal ranks present in this [NCBI Taxonomy snapshot](https://ftp.ncbi.nlm.nih.gov/pub/taxonomy/), from domain through isolate. For example, choose *Ascomycota* under **Phylum**, then open **Genus** to see genera ranked by matching runs. The **Taxonomy** table view shows missing ranks as dashes. CSV exports leave those fields blank. Named clades appear separately because a lineage can contain several.
- **Species or taxon** includes submitted names above or below species. The **Species** rank groups runs by their species-level ancestor. The **Strain** rank uses NCBI strain nodes. The submitter’s strain label is available separately.
- **Reported platform** follows the archive categories, including [Complete Genomics](https://www.ncbi.nlm.nih.gov/sra/SRX18869070). Each run has one **Instrument model** within its platform. Select **454** in the default view to see six models totaling 55 runs. The browser combines spelling variants of Illumina HiSeq X Ten, NextSeq 500 and NextSeq 550. Missing models and repeated platform names appear under their own platform, such as **Illumina — Unspecified**.
- The [SRA metadata definitions](https://www.ncbi.nlm.nih.gov/sra/docs/sra-cloud-based-metadata-table/) distinguish platform and instrument. Some archives list MGISEQ-2000RS under BGISEQ and others under MGISEQ. The browser keeps these groups separate so their counts agree with each reported platform. A paper may report a different instrument.
- **Assay type** describes what was sequenced. For all 143 runs labeled `OTHER` by SeqOut, experiment titles, sample titles or library names explicitly describe RNA-seq (99), small RNA-seq (36) or tRNA-seq (8). The CSV keeps the original `library_strategy`, the interpreted **Added strategy** and the **Added correction basis**. The [ENA schema](https://github.com/enasequence/webin-xml/blob/master/src/main/resources/uk/ac/ebi/ena/sra/schema/SRA.experiment.xsd) defines ssRNA-seq as strand-specific RNA sequencing.
- **Library source** describes the starting material. The archive groups unlisted and unknown sources under `OTHER`. The browser displays these as **Unspecified**. The default view has three sources — Transcriptome (143,429), Single-cell transcriptome (3,712) and Unspecified (681).
- **Library selection** describes selection, priming or amplification. Under the [ENA definitions](https://github.com/enasequence/webin-xml/blob/master/src/main/resources/uk/ac/ebi/ena/sra/schema/SRA.experiment.xsd#L445-L454), **Other method** (4,058 default runs) indicates a process outside the named categories. **Unspecified** (3,091) means this field gives no method. Neither tells you whether the library was enriched. The menu combines alternate spellings of DNase and inverse rRNA selection.
- **Reviewed library prep** reflects a check of the paper against the run, sample or relevant study arm. **Prep clues in paper** covers automated text matches that may describe a different experiment. Extracting total RNA alone does not establish whether the library retained non-polyadenylated RNA.

## What the colors mean

| Color | Information | How to use it |
|---|---|---|
| Teal | Original SeqOut fields | Inspect the source values as archived. |
| Amber | Supplemental archive data and audit findings | Compare taxonomy, layout, count units, duplicate evidence and scope. |
| Lavender | Publication evidence | Distinguish a reviewed library assignment from an automated mention in a study's methods. |

## Scope and audit

The intended scope is **short-read RNA sequencing of fungi only**. The default view requires a taxon under [NCBI Fungi](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=4751) and a short-read instrument, and hides confirmed duplicate rows. Long-read platforms such as PacBio and Oxford Nanopore were excluded. Among the default runs, 2,940 lack positive depth counts for an independent read-length estimate. These were assessed by instrument and archive metadata. Raw reads were not examined for species purity.

| Fungal RNA-seq check | CSV term | Meaning | Runs before hiding duplicates |
|---|---|---|---:|
| Fungal short reads | Supported | The metadata supports fungal short-read RNA-seq with no identified conflict. | 151,209 |
| Possibly mixed | Mixed | The sample may include other organisms or strains, including a fungus and host. | 3,822 |
| Needs review | Review | The metadata is insufficient or conflicting. | 3,516 |
| Outside criteria | Out of scope | Evidence points to a different sample or assay, such as a DNA marker survey. | 1,679 |
| **All distinct run accessions** | | | **160,226** |

The platform check identified one additional non-fungal run. [The study for SRR32080790](https://www.mdpi.com/2075-4450/16/4/360) describes insect RNA after fungal treatment. This run remains available under **Outside criteria**. Nine [Aspergillus flavus runs](https://www.frontiersin.org/journals/microbiology/articles/10.3389/fmicb.2019.02946/full) already marked **Needs review** now carry a note about the discrepancy between the paper and the archived platform. All original SeqOut fields are unchanged.

Different accessions can contain the same sequencing data. The audit flagged 3,626 duplicate rows across the full inventory, including 3,387 within the supported set. A possible match or missing fingerprint remains visible until a duplicate can be confirmed. Open **Explanations** in the browser for the matching rules and evidence limits.

## Snapshot and future updates

| Event | Date |
|---|---|
| [SeqOut bulk export](https://seqout.org/cli/python/parquet/) used for this snapshot | December 3, 2026 |
| SeqOut queried and bulk tables retrieved | December 23, 2026 Eastern time, corresponding to December 24 UTC |
| Bulk retrieval window | December 24, 2026, 04:19–04:34 UTC |
| Archive, taxonomy, duplicate and publication audit completed | December 24, 2026 UTC |

The inventory combines SeqOut's SRA, ENA, DRA and GSA records with archive cross-checks and 415 additional ENA records. The full inventory includes the flagged records so collaborators can inspect the evidence.

This is a dated snapshot. It does not refresh when SeqOut changes. For the next update, compare the SeqOut export date with the one above, repeat the archive and scope checks, reconcile run accessions and duplicate groups, and verify the new browser and CSV exports. Replace the HTML file under the same name and revise the dates and counts here. GitHub Pages publishes updates from the root of `main`. Keep the HTML filename and entry page in place. Bump the version in the entry page redirect, fallback link and direct online link to refresh cached copies. Visitors can refresh the live page or save a fresh offline copy.
