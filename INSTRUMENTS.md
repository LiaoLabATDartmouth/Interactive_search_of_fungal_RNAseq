# Platform and instrument reference

[Open the browser](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261224-9) · December 24, 2026

Select **Platform** to narrow the instrument menu. Switch between **Families** and **Exact models** to choose a group or a specific model. The standardized names beneath **Additional information** drive the filters. The archive label can differ.

The default view shows 153,646 RNA-seq runs with fungal material indicated and confirmed duplicates hidden. The full inventory includes all 160,226 accessions, including duplicates and review records. Every run has one platform, one family and one model label. An unspecified entry keeps a run in its platform total when the version is unknown.

## Platform totals

| Platform | Default runs | All accessions |
|---|---:|---:|
| Illumina | 144,883 | 151,117 |
| DNBSEQ | 3,075 | 3,258 |
| BGISEQ | 2,733 | 2,819 |
| ABI SOLiD | 1,211 | 1,231 |
| Ion Torrent | 727 | 727 |
| Element | 549 | 549 |
| MGISEQ | 359 | 401 |
| Helicos | 41 | 41 |
| 454 | 36 | 37 |
| Complete Genomics | 18 | 20 |
| GenapSys | 14 | 14 |
| GeneMind | 0 | 12 |
| **Total** | **153,646** | **160,226** |

## How to interpret the labels

- **Illumina NovaSeq.** [Illumina’s 2017 update, page 2](https://www.illumina.com/content/dam/illumina-marketing/documents/company/investor-relations/Q317_Illumina_Summary_of_PreparedRemarks.pdf#page=2) records the decision to cancel the planned 5000. Among 195 affected GSA records, 36 have a direct DDBJ link for both run and experiment with a NovaSeq 6000 assignment. For example, [DRR1031202](https://ddbj.nig.ac.jp/search/entry/sra-run/DRR1031202) links CRR2163873 to [DRX1007659](https://www.ncbi.nlm.nih.gov/sra/DRX1007659). These 36 are duplicates. All 139 default records with the problematic label retain the reported family with model unspecified, as do 20 additional records in the full inventory.
- **ABI SOLiD.** The [5500xl succeeded the 4](https://cumming.ucalgary.ca/research/cat/health-genomics/instrumentation). [The manufacturer lists 5500 and 5500xl](https://documents.thermofisher.com/TFS-Assets%2FLSG%2Fbrochures%2F5500-discontinuance-letter.pdf) as model names. Family numbers follow the manufacturer’s names. The 3 series includes 3.0 and 3 Plus. Of 34 generic system records, 13 have evidence for version 4 in [GSE80349](https://pmc.ncbi.nlm.nih.gov/articles/PMC4988921/) or [E-MTAB-1126](https://pmc.ncbi.nlm.nih.gov/articles/PMC3825213/). Another 63 conflicting version assignments are unresolved. For example, [GSM838010](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM838010) refers to more than one version.
- **MGISEQ.** The [ENA schema](https://github.com/enasequence/webin-xml/blob/master/src/main/resources/uk/ac/ebi/ena/sra/schema/SRA.common.xsd#L981-L985) accepts MGISEQ-2000RS under BGISEQ. The browser groups the model by its [MGI product name](https://en.mgi-tech.com/Uploads/Temp/file/20200226/5e5635337a159.pdf#page=6). In the default view, 337 records under BGISEQ and three under MGISEQ now share one model. The full inventory has 343 explicit MGISEQ-2000RS labels and six additional GSA duplicates resolved through matching DDBJ run and experiment links. Eleven other BGISEQ-2000 records retain their submitted label with a caution. The name alone cannot establish the exact product.
- **Other families.** The [archive instrument definitions](https://github.com/enasequence/webin-xml/blob/master/src/main/resources/uk/ac/ebi/ena/sra/schema/SRA.common.xsd#L910-L1040) distinguish multiple generations and configurations. The browser keeps HiSeq X separate from HiSeq and NovaSeq X separate from NovaSeq. It groups the 454 FLX variants and the Ion Torrent S5 variants while preserving individual model names. The separate BGISEQ, MGISEQ and DNBSEQ groups reflect product labels. The groups do not imply distinct sequencing chemistries.

## Evidence and limitations

The audit compared the archive labels with available ENA, SRA and GSA metadata, duplicate links, run protocols and selected study methods. A model named for another experiment in the same paper does not establish the platform of a particular run. An ⓘ beside a model identifies an instrument note. Open the run for its evidence. If an archive and a paper disagree, the note records the discrepancy. Some conflicts leave the archive label in place. An unflagged model can still be inaccurate. No raw FASTQ files were examined.

Examples of evidence used for the standardized display include the following.

- For [SRX25255691](https://www.ncbi.nlm.nih.gov/sra/SRX25255691), the experiment description and [RNA sequencing methods](https://pmc.ncbi.nlm.nih.gov/articles/PMC11975087/) specify NovaSeq X Plus. The archive model field says HiSeq 2000.
- For [GSE199895](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE199895), the [article](https://pmc.ncbi.nlm.nih.gov/articles/PMC9082995/) distinguishes genome sequencing on HiSeq 2000 from RNA sequencing on BGISEQ-500.
- For SRP217458, [the RNA methods](https://pmc.ncbi.nlm.nih.gov/articles/PMC6978751/) name HiSeq 4000 for the study archived under Complete Genomics. The standardized label follows the paper, with the archive discrepancy noted. The original read layout remains as submitted.

The **CSV** retains the original SeqOut fields, including each supplied platform and model. **Added platform** and **Added instrument** retain the earlier archive groupings. Use **Standardized platform**, **Standardized instrument model**, **Instrument family** and **Instrument note** to reproduce the current filters. Confirmed source corrections have a separate **SeqOut corrections** field. Other standardized assignments do not overwrite the original values.

## All instrument groups

| Platform | Family | Model label | Default runs | All accessions |
|---|---|---|---:|---:|
| 454 | GS | GS | 6 | 6 |
| 454 | GS 20 | GS 20 | 8 | 8 |
| 454 | GS FLX series | GS FLX | 1 | 1 |
| 454 | GS FLX series | GS FLX Titanium | 19 | 20 |
| 454 | GS FLX series | GS FLX+ | 1 | 1 |
| 454 | GS Junior | GS Junior | 1 | 1 |
| ABI SOLiD | 2 series | 2.0 | 18 | 18 |
| ABI SOLiD | 3 series | 3 Plus | 28 | 33 |
| ABI SOLiD | 3 series | 3.0 | 21 | 21 |
| ABI SOLiD | 4 series | 4 | 556 | 556 |
| ABI SOLiD | 5500 series | 5500 | 155 | 168 |
| ABI SOLiD | 5500 series | 5500xl | 349 | 351 |
| ABI SOLiD | Unspecified | Unspecified | 84 | 84 |
| BGISEQ | 2000 | 2000 | 11 | 11 |
| BGISEQ | 50 | 50 | 15 | 15 |
| BGISEQ | 500 | 500 | 2,707 | 2,793 |
| Complete Genomics | Unspecified | Unspecified | 18 | 20 |
| DNBSEQ | G400 series | G400 | 1,149 | 1,177 |
| DNBSEQ | G400 series | G400 FAST | 6 | 6 |
| DNBSEQ | G50 | G50 | 182 | 182 |
| DNBSEQ | T10×4 | T10×4 | 6 | 6 |
| DNBSEQ | T7 | T7 | 1,732 | 1,887 |
| Element | AVITI | AVITI | 549 | 549 |
| GenapSys | GS111 | GS111 | 14 | 14 |
| GeneMind | FASTASeq 300 | FASTASeq 300 | 0 | 12 |
| Helicos | HeliScope | HeliScope | 41 | 41 |
| Illumina | Genome Analyzer series | Genome Analyzer | 443 | 446 |
| Illumina | Genome Analyzer series | Genome Analyzer II | 998 | 1,009 |
| Illumina | Genome Analyzer series | Genome Analyzer IIx | 713 | 726 |
| Illumina | HiScanSQ | HiScanSQ | 185 | 188 |
| Illumina | HiSeq X series | HiSeq X | 532 | 537 |
| Illumina | HiSeq X series | HiSeq X Five | 121 | 121 |
| Illumina | HiSeq X series | HiSeq X Ten | 4,391 | 4,602 |
| Illumina | HiSeq series | HiSeq (model unspecified) | 20 | 20 |
| Illumina | HiSeq series | HiSeq 1000 | 456 | 564 |
| Illumina | HiSeq series | HiSeq 1500 | 1,516 | 1,553 |
| Illumina | HiSeq series | HiSeq 2000 | 19,619 | 19,961 |
| Illumina | HiSeq series | HiSeq 2500 | 30,164 | 30,918 |
| Illumina | HiSeq series | HiSeq 3000 | 1,261 | 1,601 |
| Illumina | HiSeq series | HiSeq 4000 | 12,808 | 13,193 |
| Illumina | MiSeq | MiSeq | 2,841 | 4,123 |
| Illumina | MiniSeq | MiniSeq | 60 | 186 |
| Illumina | NextSeq 1000 / 2000 | NextSeq 1000 | 229 | 229 |
| Illumina | NextSeq 1000 / 2000 | NextSeq 2000 | 1,992 | 2,014 |
| Illumina | NextSeq 500 / 550 | NextSeq 500 | 19,289 | 19,549 |
| Illumina | NextSeq 500 / 550 | NextSeq 550 | 4,012 | 4,057 |
| Illumina | NovaSeq X series | NovaSeq X | 2,066 | 2,089 |
| Illumina | NovaSeq X series | NovaSeq X Plus | 4,347 | 4,414 |
| Illumina | NovaSeq series | NovaSeq (model unspecified) | 139 | 159 |
| Illumina | NovaSeq series | NovaSeq 6000 | 36,649 | 38,826 |
| Illumina | Unspecified | Unspecified | 25 | 25 |
| Illumina | iSeq 100 | iSeq 100 | 7 | 7 |
| Ion Torrent | PGM | PGM | 94 | 94 |
| Ion Torrent | Proton | Proton | 508 | 508 |
| Ion Torrent | S5 series | GeneStudio S5 Prime | 73 | 73 |
| Ion Torrent | S5 series | S5 | 30 | 30 |
| Ion Torrent | S5 series | S5 XL | 22 | 22 |
| MGISEQ | 2000 series | 2000 | 19 | 52 |
| MGISEQ | 2000 series | 2000RS | 340 | 349 |
| **Total** | | | **153,646** | **160,226** |
