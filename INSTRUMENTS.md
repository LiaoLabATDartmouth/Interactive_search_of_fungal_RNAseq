# Platform and instrument reference

[Open the browser](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261224-10) · December 24, 2026

Select **Platform** to narrow the instrument menu. Switch between **Families** and **Exact models** to choose a group or a specific model. The standardized names beneath **Additional information** drive the filters. The archive label can differ.

The default view shows 86,694 runs. Including duplicate accessions gives 87,593 records. Each model belongs to a single platform and family. Unspecified models remain under the known platform.

## Platform totals

| Platform | Default runs | All accessions |
|---|---:|---:|
| Illumina | 81,346 | 82,158 |
| DNBSEQ | 1,787 | 1,816 |
| BGISEQ | 1,548 | 1,588 |
| ABI SOLiD | 1,030 | 1,039 |
| Ion Torrent | 449 | 449 |
| MGISEQ | 251 | 260 |
| Element | 238 | 238 |
| Helicos | 17 | 17 |
| GenapSys | 12 | 12 |
| Complete Genomics | 9 | 9 |
| 454 | 7 | 7 |
| **Total** | **86,694** | **87,593** |

## How to interpret the labels

- **Illumina NovaSeq.** [Illumina’s 2017 update, page 2](https://www.illumina.com/content/dam/illumina-marketing/documents/company/investor-relations/Q317_Illumina_Summary_of_PreparedRemarks.pdf#page=2) records the decision to cancel the planned 5000.
- **ABI SOLiD.** The [5500xl succeeded the 4](https://cumming.ucalgary.ca/research/cat/health-genomics/instrumentation). [The manufacturer lists 5500 and 5500xl](https://documents.thermofisher.com/TFS-Assets%2FLSG%2Fbrochures%2F5500-discontinuance-letter.pdf) as model names. Family numbers follow the manufacturer’s names. The 3 series includes 3.0 and 3 Plus.
- **MGISEQ.** The [ENA schema](https://github.com/enasequence/webin-xml/blob/master/src/main/resources/uk/ac/ebi/ena/sra/schema/SRA.common.xsd#L981-L985) accepts MGISEQ-2000RS under BGISEQ. The browser groups the model by its [MGI product name](https://en.mgi-tech.com/Uploads/Temp/file/20200226/5e5635337a159.pdf#page=6).
- **Other families.** The [archive instrument definitions](https://github.com/enasequence/webin-xml/blob/master/src/main/resources/uk/ac/ebi/ena/sra/schema/SRA.common.xsd#L910-L1040) distinguish multiple generations and configurations. The browser keeps HiSeq X separate from HiSeq and NovaSeq X separate from NovaSeq. It groups the 454 FLX variants and the Ion Torrent S5 variants while preserving individual model names. The separate BGISEQ, MGISEQ and DNBSEQ groups reflect product labels. The groups do not imply distinct sequencing chemistries.

## Evidence and limitations

The audit compared the archive labels with available ENA, SRA and GSA metadata, duplicate links, run protocols and selected study methods. A model named for another experiment in the same paper does not establish the platform of a particular run. An ⓘ beside a model identifies an instrument note. Open the run for its evidence. If an archive and a paper disagree, the note records the discrepancy. Some conflicts leave the archive label in place. An unflagged model can still be inaccurate. No raw FASTQ files were examined.

Examples of evidence used for the standardized display include the following.

The **CSV** retains the original SeqOut fields, including each supplied platform and model. **Added platform** and **Added instrument** retain the earlier archive groupings. Use **Standardized platform**, **Standardized instrument model**, **Instrument family** and **Instrument note** to reproduce the current filters. Confirmed source corrections have a separate **SeqOut corrections** field. Other standardized assignments do not overwrite the original values.

## All instrument groups

| Platform | Family | Model label | Default runs | All accessions |
|---|---|---|---:|---:|
| 454 | GS 20 | GS 20 | 1 | 1 |
| 454 | GS FLX series | GS FLX | 1 | 1 |
| 454 | GS FLX series | GS FLX Titanium | 4 | 4 |
| 454 | GS FLX series | GS FLX+ | 1 | 1 |
| ABI SOLiD | 2 series | 2.0 | 18 | 18 |
| ABI SOLiD | 3 series | 3 Plus | 18 | 23 |
| ABI SOLiD | 3 series | 3.0 | 13 | 13 |
| ABI SOLiD | 4 series | 4 | 486 | 486 |
| ABI SOLiD | 5500 series | 5500 | 137 | 141 |
| ABI SOLiD | 5500 series | 5500xl | 293 | 293 |
| ABI SOLiD | Unspecified | Unspecified | 65 | 65 |
| BGISEQ | 2000 | 2000 | 10 | 10 |
| BGISEQ | 500 | 500 | 1,538 | 1,578 |
| Complete Genomics | Unspecified | Unspecified | 9 | 9 |
| DNBSEQ | G400 series | G400 | 768 | 777 |
| DNBSEQ | G400 series | G400 FAST | 6 | 6 |
| DNBSEQ | G50 | G50 | 167 | 167 |
| DNBSEQ | T7 | T7 | 846 | 866 |
| Element | AVITI | AVITI | 238 | 238 |
| GenapSys | GS111 | GS111 | 12 | 12 |
| Helicos | HeliScope | HeliScope | 17 | 17 |
| Illumina | Genome Analyzer series | Genome Analyzer | 236 | 236 |
| Illumina | Genome Analyzer series | Genome Analyzer II | 528 | 532 |
| Illumina | Genome Analyzer series | Genome Analyzer IIx | 384 | 394 |
| Illumina | HiScanSQ | HiScanSQ | 57 | 57 |
| Illumina | HiSeq X series | HiSeq X | 337 | 337 |
| Illumina | HiSeq X series | HiSeq X Five | 67 | 67 |
| Illumina | HiSeq X series | HiSeq X Ten | 2,176 | 2,227 |
| Illumina | HiSeq series | HiSeq (model unspecified) | 20 | 20 |
| Illumina | HiSeq series | HiSeq 1000 | 137 | 138 |
| Illumina | HiSeq series | HiSeq 1500 | 632 | 636 |
| Illumina | HiSeq series | HiSeq 2000 | 11,300 | 11,431 |
| Illumina | HiSeq series | HiSeq 2500 | 19,406 | 19,517 |
| Illumina | HiSeq series | HiSeq 3000 | 486 | 486 |
| Illumina | HiSeq series | HiSeq 4000 | 6,587 | 6,646 |
| Illumina | MiSeq | MiSeq | 1,552 | 1,554 |
| Illumina | MiniSeq | MiniSeq | 25 | 25 |
| Illumina | NextSeq 1000 / 2000 | NextSeq 1000 | 128 | 128 |
| Illumina | NextSeq 1000 / 2000 | NextSeq 2000 | 1,044 | 1,046 |
| Illumina | NextSeq 500 / 550 | NextSeq 500 | 10,407 | 10,502 |
| Illumina | NextSeq 500 / 550 | NextSeq 550 | 1,206 | 1,218 |
| Illumina | NovaSeq X series | NovaSeq X | 1,196 | 1,198 |
| Illumina | NovaSeq X series | NovaSeq X Plus | 2,629 | 2,656 |
| Illumina | NovaSeq series | NovaSeq (model unspecified) | 43 | 43 |
| Illumina | NovaSeq series | NovaSeq 6000 | 20,756 | 21,057 |
| Illumina | Unspecified | Unspecified | 1 | 1 |
| Illumina | iSeq 100 | iSeq 100 | 6 | 6 |
| Ion Torrent | PGM | PGM | 27 | 27 |
| Ion Torrent | Proton | Proton | 360 | 360 |
| Ion Torrent | S5 series | GeneStudio S5 Prime | 42 | 42 |
| Ion Torrent | S5 series | S5 | 16 | 16 |
| Ion Torrent | S5 series | S5 XL | 4 | 4 |
| MGISEQ | 2000 series | 2000RS | 251 | 260 |
| **Total** | | | **86,694** | **87,593** |
