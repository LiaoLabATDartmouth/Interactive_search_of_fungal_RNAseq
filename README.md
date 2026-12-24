# Fungal short-read RNA-seq browser

**[Open the live browser](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/)** · [Download for offline use](https://github.com/LiaoLabATDartmouth/Interactive_search_of_fungal_RNAseq/raw/refs/heads/main/Explore_Fungal_RNAseq.html) · About 96 MiB · Audited December 24, 2026

Search **147,823 fungal short-read RNA-seq runs** in the default view. The collection covers 2,635 species-rank taxon IDs and includes 98,780 paired-end and 49,043 single-end runs. It includes Illumina and other short-read platforms and all library selections, including poly(A) enrichment.

## Open the browser

**Online** — [Open the interactive catalog](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html) in a recent desktop browser. No GitHub account or installation is needed. The first visit loads the full catalog, so allow time for the table to appear.

**Offline** — [Save the HTML file](https://github.com/LiaoLabATDartmouth/Interactive_search_of_fungal_RNAseq/raw/refs/heads/main/Explore_Fungal_RNAseq.html) and open `Explore_Fungal_RNAseq.html` in Chrome, Edge, Firefox or Safari. If GitHub opens a preview, select **Download raw file**.

The viewer and metadata are bundled together. Searches, filters and CSV exports run in your browser. Links to papers and archive records require internet access.

## Search and export

- Search for a species, strain, accession or keyword. Use quotation marks for an exact phrase, such as `"Candida glabrata"`.
- Select a run accession to see the original records, audit notes, library evidence and article links.
- To find reviewed rRNA-depleted libraries, keep **Supported** and **Hide duplicates**, open **More filters**, then choose **rRNA depleted** under **Reviewed library**. This snapshot returns 189 runs.
- **Export CSV** saves all matching rows across all pages with all 108 fields. Filter first for a smaller file.
- **Show all** clears filters and exposes the full audit inventory, including excluded records. Reopen the HTML file to restore the default view.

## What the colors mean

| Color | Information | How to use it |
|---|---|---|
| Teal | Original SeqOut fields | Inspect the source values as archived. |
| Amber | Supplemental archive data and audit findings | Compare taxonomy, layout, count units, duplicate evidence and scope. |
| Lavender | Publication evidence | Distinguish a reviewed library assignment from an automated mention in a study's methods. |

A study can use several preparation methods. **Reviewed library** reflects a check of the paper against the run, sample or relevant study arm. **Study text only** identifies a methods clue that may describe a different library. Extracting total RNA alone does not establish that the sequenced library retained non-polyadenylated RNA.

## Scope and audit

The intended scope is **short-read RNA sequencing of fungi only**. The default view requires a taxon under [NCBI Fungi](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=4751) and a short-read instrument, and hides confirmed duplicate rows. Long-read platforms such as PacBio and Oxford Nanopore were excluded. Among the default runs, 2,940 lack positive depth counts for an independent read-length estimate. These were assessed by instrument and archive metadata. Raw reads were not examined for species purity.

| Scope before hiding duplicates | Runs |
|---|---:|
| Supported fungal short-read RNA-seq | 151,210 |
| Mixed or potentially mixed material | 3,822 |
| Needs review | 3,516 |
| Out of scope | 1,678 |
| **All distinct run accessions** | **160,226** |

Different accessions can contain the same sequencing data. The audit flagged 3,626 duplicate rows across the full inventory, including 3,387 within the supported set. A possible match or missing fingerprint remains visible until a duplicate can be confirmed. Open **Sources** in the browser for the matching rules and evidence limits.

## Snapshot and future updates

| Event | Date |
|---|---|
| [SeqOut bulk export](https://seqout.org/cli/python/parquet/) used for this snapshot | December 3, 2026 |
| SeqOut queried and bulk tables retrieved | December 23, 2026 Eastern time, corresponding to December 24 UTC |
| Bulk retrieval window | December 24, 2026, 04:19–04:34 UTC |
| Archive, taxonomy, duplicate and publication audit completed | December 24, 2026 UTC |

The inventory combines SeqOut's SRA, ENA, DRA and GSA records with archive cross-checks and 415 additional ENA records. The full inventory includes the flagged records so collaborators can inspect the evidence.

This is a dated snapshot. It does not refresh when SeqOut changes. For the next update, compare the SeqOut export date with the one above, repeat the archive and scope checks, reconcile run accessions and duplicate groups, and verify the new browser and CSV exports. Replace the HTML file under the same name and revise the dates and counts here. GitHub Pages publishes updates from the root of `main`. Keep the HTML filename and the entry page in place so both links continue to work. Visitors can refresh the live page or save a fresh offline copy.
