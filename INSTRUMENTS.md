# Platform and instrument reference

[Open the browser](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261224-11) · December 24, 2026

Select **Platform** to narrow the instrument menu. Switch between **Families** and **Exact models** to choose a group or a specific model. The standardized names beneath **Additional information** drive the filters. The archive label can differ.

The default view shows 153,272 SeqOut runs. Including additional ENA and duplicate records gives 157,279 accessions. Each instrument belongs to one platform and family.

## Platform totals

| Platform | Default runs | All accessions |
|---|---:|---:|
| Illumina | 144,542 | 148,236 |
| DNBSEQ | 3,058 | 3,222 |
| BGISEQ | 2,721 | 2,819 |
| ABI SOLiD | 1,211 | 1,220 |
| Ion Torrent | 727 | 727 |
| Element | 549 | 549 |
| MGISEQ | 355 | 397 |
| Helicos | 41 | 41 |
| 454 | 36 | 36 |
| Complete Genomics | 18 | 18 |
| GenapSys | 14 | 14 |
| **Total** | **153,272** | **157,279** |

## How to interpret the labels

- **Illumina NovaSeq.** [Illumina’s 2017 update, page 2](https://www.illumina.com/content/dam/illumina-marketing/documents/company/investor-relations/Q317_Illumina_Summary_of_PreparedRemarks.pdf#page=2) records the decision to cancel the planned 5000.
- **ABI SOLiD.** The [5500xl succeeded the 4](https://cumming.ucalgary.ca/research/cat/health-genomics/instrumentation). [The manufacturer lists 5500 and 5500xl](https://documents.thermofisher.com/TFS-Assets%2FLSG%2Fbrochures%2F5500-discontinuance-letter.pdf) as model names. Family numbers follow the manufacturer’s names. The 3 series includes 3.0 and 3 Plus.
- **MGISEQ.** The [ENA schema](https://github.com/enasequence/webin-xml/blob/master/src/main/resources/uk/ac/ebi/ena/sra/schema/SRA.common.xsd#L981-L985) accepts MGISEQ-2000RS under BGISEQ. The browser groups the model by its [MGI product name](https://en.mgi-tech.com/Uploads/Temp/file/20200226/5e5635337a159.pdf#page=6).
- **Other families.** The [archive instrument definitions](https://github.com/enasequence/webin-xml/blob/master/src/main/resources/uk/ac/ebi/ena/sra/schema/SRA.common.xsd#L910-L1040) distinguish multiple generations and configurations. The browser keeps HiSeq X separate from HiSeq and NovaSeq X separate from NovaSeq. It groups the 454 FLX variants and the Ion Torrent S5 variants while preserving individual model names. The separate BGISEQ, MGISEQ and DNBSEQ groups reflect product labels. The groups do not imply distinct sequencing chemistries.

## Evidence and limitations

The audit compared the archive labels with available ENA, SRA and GSA metadata, duplicate links, run protocols and selected study methods. A model named for another experiment in the same paper does not establish the platform of a particular run. An ⓘ beside a model identifies an instrument note. Open the run for its evidence. If an archive and a paper disagree, the note records the discrepancy. Some conflicts leave the archive label in place. An unflagged model can still be inaccurate. No raw FASTQ files were examined.

The **CSV** retains the original SeqOut fields, including each supplied platform and model. **Added platform** and **Added instrument** retain the earlier archive groupings. Use **Standardized platform**, **Standardized instrument model**, **Instrument family** and **Instrument note** to reproduce the current filters. Confirmed source corrections have a separate **SeqOut corrections** field. Other standardized assignments do not overwrite the original values.

## All instrument groups

| Platform | Family | Model label | Default runs | All accessions |
|---|---|---|---:|---:|
| 454 | GS | GS | 6 | 6 |
| 454 | GS 20 | GS 20 | 8 | 8 |
| 454 | GS FLX series | GS FLX | 1 | 1 |
| 454 | GS FLX series | GS FLX Titanium | 19 | 19 |
| 454 | GS FLX series | GS FLX+ | 1 | 1 |
| 454 | GS Junior | GS Junior | 1 | 1 |
| ABI SOLiD | 2 series | 2.0 | 18 | 18 |
| ABI SOLiD | 3 series | 3 Plus | 28 | 33 |
| ABI SOLiD | 3 series | 3.0 | 21 | 21 |
| ABI SOLiD | 4 series | 4 | 556 | 556 |
| ABI SOLiD | 5500 series | 5500 | 155 | 159 |
| ABI SOLiD | 5500 series | 5500xl | 349 | 349 |
| ABI SOLiD | Unspecified | Unspecified | 84 | 84 |
| BGISEQ | 2000 | 2000 | 11 | 11 |
| BGISEQ | 50 | 50 | 15 | 15 |
| BGISEQ | 500 | 500 | 2,695 | 2,793 |
| Complete Genomics | Unspecified | Unspecified | 18 | 18 |
| DNBSEQ | G400 series | G400 | 1,149 | 1,159 |
| DNBSEQ | G400 series | G400 FAST | 6 | 6 |
| DNBSEQ | G50 | G50 | 182 | 182 |
| DNBSEQ | T10×4 | T10×4 | 6 | 6 |
| DNBSEQ | T7 | T7 | 1,715 | 1,869 |
| Element | AVITI | AVITI | 549 | 549 |
| GenapSys | GS111 | GS111 | 14 | 14 |
| Helicos | HeliScope | HeliScope | 41 | 41 |
| Illumina | Genome Analyzer series | Genome Analyzer | 443 | 446 |
| Illumina | Genome Analyzer series | Genome Analyzer II | 998 | 1,009 |
| Illumina | Genome Analyzer series | Genome Analyzer IIx | 713 | 726 |
| Illumina | HiScanSQ | HiScanSQ | 185 | 188 |
| Illumina | HiSeq X series | HiSeq X | 532 | 535 |
| Illumina | HiSeq X series | HiSeq X Five | 121 | 121 |
| Illumina | HiSeq X series | HiSeq X Ten | 4,373 | 4,601 |
| Illumina | HiSeq series | HiSeq (model unspecified) | 20 | 20 |
| Illumina | HiSeq series | HiSeq 1000 | 455 | 468 |
| Illumina | HiSeq series | HiSeq 1500 | 1,516 | 1,523 |
| Illumina | HiSeq series | HiSeq 2000 | 19,573 | 19,868 |
| Illumina | HiSeq series | HiSeq 2500 | 30,082 | 30,501 |
| Illumina | HiSeq series | HiSeq 3000 | 1,261 | 1,270 |
| Illumina | HiSeq series | HiSeq 4000 | 12,814 | 13,018 |
| Illumina | MiSeq | MiSeq | 2,833 | 2,862 |
| Illumina | MiniSeq | MiniSeq | 60 | 60 |
| Illumina | NextSeq 1000 / 2000 | NextSeq 1000 | 229 | 229 |
| Illumina | NextSeq 1000 / 2000 | NextSeq 2000 | 1,992 | 2,006 |
| Illumina | NextSeq 500 / 550 | NextSeq 500 | 19,290 | 19,521 |
| Illumina | NextSeq 500 / 550 | NextSeq 550 | 4,012 | 4,026 |
| Illumina | NovaSeq X series | NovaSeq X | 2,036 | 2,080 |
| Illumina | NovaSeq X series | NovaSeq X Plus | 4,321 | 4,407 |
| Illumina | NovaSeq series | NovaSeq (model unspecified) | 139 | 159 |
| Illumina | NovaSeq series | NovaSeq 6000 | 36,512 | 38,560 |
| Illumina | Unspecified | Unspecified | 25 | 25 |
| Illumina | iSeq 100 | iSeq 100 | 7 | 7 |
| Ion Torrent | PGM | PGM | 94 | 94 |
| Ion Torrent | Proton | Proton | 508 | 508 |
| Ion Torrent | S5 series | GeneStudio S5 Prime | 73 | 73 |
| Ion Torrent | S5 series | S5 | 30 | 30 |
| Ion Torrent | S5 series | S5 XL | 22 | 22 |
| MGISEQ | 2000 series | 2000 | 15 | 48 |
| MGISEQ | 2000 series | 2000RS | 340 | 349 |
| **Total** | | | **153,272** | **157,279** |
