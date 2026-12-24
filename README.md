# Fungal short-read RNA-seq browser

**[Open the live browser](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/)** · [Download for offline use](https://github.com/LiaoLabATDartmouth/Interactive_search_of_fungal_RNAseq/raw/refs/heads/main/Explore_Fungal_RNAseq.html) · About 97 MiB · Last updated December 24, 2026

Search **147,822 fungal short-read RNA-seq runs** in the default view. The collection covers 2,635 species-rank taxon IDs and includes 98,779 paired-end and 49,043 single-end runs. It includes Illumina and other short-read platforms and all library selections, including poly(A) enrichment.

## Open the browser

**Online** — [Open the interactive catalog](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261224-6) in a recent desktop browser. No GitHub account or installation is needed. The first visit loads the full catalog, so allow time for the table to appear.

**Offline** — [Save the HTML file](https://github.com/LiaoLabATDartmouth/Interactive_search_of_fungal_RNAseq/raw/refs/heads/main/Explore_Fungal_RNAseq.html) and open `Explore_Fungal_RNAseq.html` in Chrome, Edge, Firefox or Safari. If GitHub opens a preview, select **Download raw file**.

The viewer and metadata are bundled together. Searches, filters and CSV exports run in your browser. Links to papers and archive records require internet access.

## Search and export

- Search for a species, strain, accession or keyword. Complete run and BioProject accessions match exactly. Use quotation marks for an exact phrase, such as `"Candida glabrata"`.
- All 40 filter menus support multiple selections. Open a menu, check one or more options and choose **Done**. Results update immediately. A run can match **any** checked option in one filter and must satisfy **every** active filter.
- Search inside a menu without losing previous choices. **Check matches** adds every option that matches the menu search. The species menu searches recorded synonyms, so *Candida glabrata* also finds *Nakaseomyces glabratus*.
- A **+1** badge indicates one additional choice. In the open menu, select the checked count to review your choices. Uncheck individual items or use **Clear** to remove that filter.
- Menus list matching options by run count, highest first, with alphabetical ties. Options with zero matches disappear until you broaden the search or change a filter. If a previous selection loses all matches, click the selected count to review or remove it.
- Each option shows its own run count under the other active filters. The menu footer shows the combined number of matching runs. Some categories overlap, and some records have missing values. Each run ID appears once in the results and CSV.
- Hover over a column heading or filter label for its definition. Open **Explanations → Column definitions** to search for a term on any device. Select a run ID to view its full record, library evidence and article links.
- To find reviewed rRNA-depleted libraries, choose **Reset filters**, then **rRNA depleted** under **Reviewed library prep**. This snapshot returns 189 runs. Selecting a preparation clue from a paper clears the reviewed method, and vice versa.
- **Reset filters** restores the default fungal short-read view and hides confirmed duplicate rows. For the complete audit inventory, reset first, then use **Clear** in both **Fungal RNA-seq check** and **Duplicate runs**.
- **Export CSV** saves every matching run in accession order with 143 fields. The 108 original fields retain their existing values. The 35 extra fields include standardized labels, the full taxonomy, instrument family and notes, library selection evidence, strandedness and its evidence, confirmed SeqOut fields and corrections.

The **Species** menu in the taxonomy row covers 2,635 species in the default view. Another 1,157 runs have no species-rank assignment. They remain searchable by name, taxon ID and accession in the main search box.

### Example with two species and two library methods

Starting from **Reset filters**, select *Candida albicans* and *Saccharomyces cerevisiae* under **Taxonomy → Species**. In **Reviewed library prep**, check **rRNA depleted** and **Poly(A) selected**. This snapshot returns 3,823 runs across the two species and two preparation methods.

## How to read the filters

- **Taxonomy** includes all 23 formal ranks present in this [NCBI Taxonomy snapshot](https://ftp.ncbi.nlm.nih.gov/pub/taxonomy/), from domain through isolate. For example, choose *Ascomycota* under **Phylum**, then open **Genus** to see genera ranked by matching runs. The **Taxonomy** table view shows missing ranks as dashes. CSV exports leave those fields blank. Named clades appear separately because a lineage can contain several.
- **Organism** shows the catalog name, which may be above or below species rank. **Species** groups runs by their species-level ancestor. **Strain** uses NCBI strain nodes. The submitter’s strain label is available separately.
- **Reported platform** follows the archive categories, including [Complete Genomics](https://www.ncbi.nlm.nih.gov/sra/SRX18869070). Open **Instrument** and choose **Families** or **Exact models**. Both share the same selections. Checking a family selects its listed models. A partially checked box indicates a subset. Missing models have their own platform label, such as **Illumina · Unspecified**.
- **Families** groups related models for browsing. For example, the 5500 series combines 149 runs on the 5500 and 349 on the 5500xl. These [two models differ in capacity](https://documents.thermofisher.com/TFS-Assets/LSG/Specification-Sheets/cms_088661.pdf#page=10). The [ENA instrument list](https://github.com/enasequence/webin-xml/blob/master/src/main/resources/uk/ac/ebi/ena/sra/schema/SRA.common.xsd#L956-L972) distinguishes an early SOLiD system of unspecified version from 2.0. For 454, six model labels account for 55 default runs, including 40 in the GS FLX family.
- The default view contains 38 families and 60 model labels across 12 platforms. The full inventory has 39 families and 61 model labels across 13 platforms. MGISEQ-2000RS counts stay with their reported BGISEQ or MGISEQ platform. A model marked ⓘ has a review note. For example, 139 default runs list NovaSeq 5000, a model [Illumina cancelled before launch](https://www.illumina.com/content/dam/illumina-marketing/documents/company/investor-relations/Q317_Illumina_Summary_of_PreparedRemarks.pdf#page=2). [An archive record](https://www.ncbi.nlm.nih.gov/sra/SRX1670756) also reports SOLiD 3.0 where [the corresponding paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC4981222/) reports a 5500xl. The browser retains the archive grouping and flags the discrepancy.

- **Assay type** describes what was sequenced. For all 143 runs labeled `OTHER` by SeqOut, experiment titles, sample titles or library names explicitly describe RNA-seq (99), small RNA-seq (36) or tRNA-seq (8). The CSV keeps the original `library_strategy`, the interpreted **Added strategy** and the **Added correction basis**. The [ENA schema](https://github.com/enasequence/webin-xml/blob/master/src/main/resources/uk/ac/ebi/ena/sra/schema/SRA.experiment.xsd) defines ssRNA-seq as strand-specific RNA sequencing.
- **Library source** describes the starting material. The archive groups unlisted and unknown sources under `OTHER`. The browser displays these as **Unspecified**. The default view has three sources — Transcriptome (143,429), Single-cell transcriptome (3,712) and Unspecified (681).
- **Library selection** describes selection, priming or amplification. Of the 4,058 default runs labeled `other`, 1,764 now have more specific labels supported by experiment descriptions, protocols, matched GEO records or a paper linked to the relevant libraries. Open a run for the evidence. Examples include [poly(A) selection](https://pmc.ncbi.nlm.nih.gov/articles/PMC4754627/), [separate tRNA and footprint libraries](https://doi.org/10.1016/j.celrep.2018.03.035) and [matched GEO cDNA labels](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE255158). A cDNA label alone does not establish enrichment.
- **Other method (unresolved)** covers 2,294 default runs that still lack enough evidence for a specific method. **Unspecified** covers 3,091 runs with no selection method in that field. The [ENA definitions](https://github.com/enasequence/webin-xml/blob/master/src/main/resources/uk/ac/ebi/ena/sra/schema/SRA.experiment.xsd#L445-L454) distinguish the two. Combined methods have separate entries.
- **Reviewed library prep** reflects a check of the paper against the run, sample or relevant study arm. **Prep clues in paper** covers automated text matches that may describe a different experiment. Extracting total RNA alone does not establish whether the library retained non-polyadenylated RNA.

### Strandedness

The **Strandedness** menu and column describe whether the library retains the RNA strand of origin. Select a run to see its evidence. The assessment uses run metadata, including assay, experiment and sample descriptions, protocols and specific kit names. It does not test the raw reads or establish read 1 orientation.

| Status | Default runs | Interpretation |
|---|---:|---|
| Stranded | 32,099 | The library retains the strand of origin. |
| Unstranded | 2,452 | The library loses strand information. |
| Ambiguous | 458 | Descriptions leave several possible methods. |
| Conflicting | 109 | Evidence supports opposite assignments. |
| Unspecified | 112,704 | There is insufficient evidence to assign a status. |

The [ENA assay definitions](https://github.com/enasequence/webin-xml/blob/master/src/main/resources/uk/ac/ebi/ena/sra/schema/SRA.experiment.xsd#L37-L48) identify `ssRNA-seq` as strand-specific. Of 3,460 default runs with this label, 20 have conflicting protocol evidence. Generic RNA-seq, paired-end sequencing, rRNA depletion and poly(A) selection alone cannot establish strandedness. Kit checks use [Illumina](https://knowledge.illumina.com/library-preparation/rna-library-prep/library-preparation-rna-library-prep-reference_material-list/000002238), [NEB](https://www.neb.com/en/faqs/what-is-the-difference-between-the-nebnext-ultra-ii-directional-rna-library-prep-kit-neb-e7760-an), [QuantSeq](https://www.lexogen.com/wp-content/uploads/2021/08/015UG009V0260_QuantSeq_Illumina_2021-08-16.pdf#page=6), [CORALL](https://www.lexogen.com/wp-content/uploads/2019/09/095PF191V0120_CORALL_Total-RNA-Seq.pdf) and [ScriptSeq](https://targetepigenomics.org/docs/library_construction_protocol_perlab/Bartolomei_RNAseq_ScriptSeq.pdf#page=3) documentation.

## What the colors mean

**Teal headers** identify fields generally supplied by SeqOut. **Blue headers** identify additional information from metadata checks or papers. In the overview, standardized spellings retain their original source status. Supplemental and reinterpreted values have a blue background. Choose **SeqOut fields** from the table view menu for the source columns.

| Cell | Meaning |
|---|---|
| Teal | Confirmed against a separately checked archive record or a publication linked by accession. |
| Gray | Missing, unconfirmed or disputed. Some fields have no independent check. Gray alone does not imply an error. |
| Amber ↺ | Corrected for display. Hover, focus, or tap to see the original value and evidence. |
| Blue | Additional information, including records supplied directly by ENA and methods identified from papers. |

Across the complete inventory, 4,553 cells in 2,368 runs have corrections. These comprise 60 layouts, 30 BioSample IDs, 2,278 read counts and 2,185 base counts. Layout corrections require agreement between ENA file manifests and NCBI mate counts. Positive replacements for zeros require consistent ENA and SRA records. The displayed read count comes from ENA because a paired SRA spot can contain two reads. The original CSV fields remain unchanged.

For a concrete example, search for **SRR29232739** and choose **SeqOut fields**. Its original layout was SINGLE. Both FASTQ files are present in the archive manifest and NCBI reports mates for all spots, so the browser displays PAIRED. A record agreeing with an archive can still be biologically inaccurate.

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
