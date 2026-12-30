# Fungal short-read RNA-seq

**[Open the browser](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261229-87)** · [Field guide](COLUMN_AUDIT.md) · [Download for offline use](https://github.com/LiaoLabATDartmouth/Interactive_search_of_fungal_RNAseq/raw/refs/heads/main/Explore_Fungal_RNAseq.html)

Updated December 29, 2026. The browser covers fungal **short-read RNA sequencing**, including single-end and paired-end runs, bulk and single-cell libraries, and mixed samples. Fungal taxonomy does not establish sample purity.

There are **156,121 runs**. The default view shows **151,760**. Use the checkbox below the table to include redundant copies and supplementary ENA records. Each run accession appears once. Different runs can come from the same sample.

We excluded 192 likely out-of-scope records and withheld another 599 with inadequate or conflicting evidence. The [RNA-seq review](COLUMN_AUDIT.md#rna-seq-review) explains the decisions. We include profiles of small and noncoding RNAs. The records describe the assays, and individual libraries can cover only part of the transcriptome.

## Find a run

To find runs first released in a given year, use Advanced search. For 2024, enter `first_public>=2024-01-01 AND first_public<2025-01-01`. This uses the archive release date of the run.

- Choose one of eight sections to move across the table. The run accession stays visible. Click a value for its details or a header to sort.
- Search across the catalog, or pick a field. For example, try `sample_strain=SC5314 AND species:"Candida albicans"` or `author:Cramer AND species:"Aspergillus fumigatus"`. Search also accepts OR, parenthesized groups and quoted phrases.
- The 21 filters follow the table order in **Taxonomy**, **Sample**, **RNA & library**, **Sequencing** and **Duplicates**. Choose **Customize filters** to change which ones appear. A run can match any selected option within a filter and must match every active filter.
- Read count and Base count accept a minimum, maximum, or both. You can also find runs with missing counts. Use search for run accessions, NCBI taxon IDs, lineages, protocols, titles, descriptions, study and publication details, and duplicate IDs.
- Open **Explanations** to search the rules for all 41 fields. Select **Export CSV** for the filtered table or open **Explanations** for the detailed evidence CSV.

## Find runs by read type

Use **Sequencing → Read type** or search for `read_type="Short-read"`. **Read layout** separately distinguishes single-end and paired-end runs. The current collection includes 156,120 inferred short-read runs and one uncertain deposit. No long-read runs were identified. The filter shows only categories with matching runs.

## Find a species or strain

**Taxonomy → Species** uses the same names as **Scientific name – Species**. A mixed sample can appear under each of its listed fungi. The total counts each run once.

Search **Scientific name – Strain** by strain or species. For example, you can select **H99 · Cryptococcus neoformans** and **H99 · Macrocybe gigantea** separately. When a run includes several fungi, its species list describes the entire sample. The menu groups spellings that differ only in capitalization. The table retains the strain label on its own.

**Scientific name – Strain** includes clinical isolate IDs and names assigned by researchers. Try `sample_strain=YOH001` to find six runs, including [SRR20666405](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261229-87&run=SRR20666405). Its [GEO sample](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM6402545) lists YOH001. The [NCBI taxon](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=4932) identifies the species.

**NCBI strain** lists only names at that rank in the submitted lineage. Use **Search Scientific name – Strain** inside that menu to carry your search over to the sample labels. Open a run to see how the two names compare.

For missing strain IDs, we check the paper and supplements against the sample name, genotype, experiment or project. For [ERR11819510](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261229-87&run=ERR11819510), the sample ID and both parents match the authors’ hybrid cross **AA25** in [Supplementary Table S2](https://pmc.ncbi.nlm.nih.gov/articles/PMC10401925/). For [SRR23634246](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261229-87&run=SRR23634246), the card explains how we inferred **KN99α** using the wild-type sample record and the study methods. We leave the field blank when only a parent or reference strain is known.

## Find a mutation type or culture medium

The table starts with **Accessions & study**, followed by **Taxonomy** and **Sample**. The run ID stays in view as you scroll.

- **Taxonomy → Mutation type** describes the reported change. WT means wild type. **WT with only I is a default assumption** when the records checked for that run gave no indication of a mutation. Open the run to see how we assigned the value. Use the badge column in the detailed CSV to exclude assumptions.
- **Sample → Culture medium** identifies the medium linked to the sample culture. The card explains whether it came from a growth record or a paper and whether its relevance to the sampled group was inferred.

Try the search `mutation_type=WT AND culture_medium=YPD`. It includes inferred WT. [SRR20666405](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261229-87&run=SRR20666405) shows how the two fields can have different levels of support. [SRR5799377](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261229-87&run=SRR5799377) shows a disagreement between the methods and results in one paper.

## Read the badges

| Badge | Meaning |
|---|---|
| **P** | Supported by paper |
| **A** | Supported by data archive |
| **I** | Inferred |

P includes supplements and citation records. A includes submitted metadata and NCBI taxonomy. I includes calculations and estimates.

Badges apply to individual values and can appear together. They describe provenance. They do not grade confidence. Missing and undetermined values have no badge. A paper linked to a study can inform one field without supporting the others.

Run cards retain differing original values, source links, direct excerpts for conflicts and the reason a value was used. See [an instrument discrepancy](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261229-87&run=SRR5533656) or [a split species and strain](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261229-87&run=SRR21460048). When another reference lacks an exact excerpt, its link appears separately.

## Reading the sample and library fields

**Sample composition** counts fungi. The P and A badges show which sources support the count. **Fungal sample source** describes the material used for RNA extraction. For example, **Host sample containing fungi** means the researchers extracted RNA from host material that included fungi.

| To find out | Use | Why the distinction matters |
|---|---|---|
| Whether cells were measured separately | Cellular resolution | This distinguishes bulk measurements, individual fungal cells and individual host cells. |
| Which RNAs were selected or removed | RNA enrichment | Researchers may use oligo(dT) to capture RNA with a poly(A) tail. |
| Which primer started the first DNA copy | cDNA priming | Researchers can use random primers after poly(A) selection. A cDNA label alone gives no primer information. |
| How researchers made more copies of DNA | Library amplification | The archive may report PCR without identifying the first primer or the RNA fraction. |

Open **RNA & library** in the run card for **Library selection (archive)**. This single label can describe different steps. You can still search it using the field menu. The detailed evidence CSV preserves the submitted label in **Library selection (original)**.

## Where did the work happen?

In [SRR28051651](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261229-87&run=SRR28051651), the [sample record](https://www.ebi.ac.uk/ena/browser/api/xml/SAMN39860122) lists Ethiopia. The [study’s run list](https://doi.org/10.1371/journal.pbio.3002480.s029) identifies strain IMI 375908. An [earlier paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC8176585/#Tab1) documents its collection in Ethiopia in 1997. The UK experiment location is **inferred** from the [corresponding author’s affiliations](https://journals.plos.org/plosbiology/article?id=10.1371/journal.pbio.3002480). The paper does not identify the laboratory where the RNA samples were grown.

[Open SRR1548331](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261229-87&run=SRR1548331) to compare the experiment location estimate with the reported sequencing facility. Select a value to see the sources in its run card.

| Field | What it tells you | Example |
|---|---|---|
| Experiment location | Where researchers grew, treated or harvested the material for RNA | United States, **P + I**. This country estimate comes from corresponding author Robert A. Cramer’s Dartmouth affiliation. The exact site is unknown. |
| Sequencing facility | The laboratory or service provider that sequenced the library | OHSU’s Massively Parallel Sequencing Shared Resource. |

Both Experiment location and Sequencing facility have a search option and a filter. Try `experiment_location:"United States" AND sequencing_facility:OHSU`. The detailed CSV includes badges and sources for both fields. Use the I badge to distinguish estimates before analyzing sites.

An **I** beside Experiment location can mean that we estimated the country from an author’s affiliation. The sequencing facility can be in a different country. We use a facility name only when a record ties it to sequencing. If a paper names the facility for a group of RNA libraries, **P + I** marks the connection to an individual run. A submitter name, sequencing instrument or author affiliation alone cannot identify the provider.

## Finding a study or a run

**Study accession** shows one ID per run. We use the BioProject when the archives link it to the run. Otherwise, we keep the sequencing study ID. The study count above the table counts distinct values in this column.

For [SRR35284107](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261229-87&run=SRR35284107), the table shows [PRJNA1303337](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1303337). The [archive record](https://www.ncbi.nlm.nih.gov/sra/SRR35284107) also gives the SRA study ID SRP609391. Search for either ID. To see the original identifier and links, open the run and expand **Accessions & study**.

Open **Run accession** to see where the individual run is listed. For example, [SRR20666405](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261229-87&run=SRR20666405) appears in SRA and ENA, while GEO supplied its study description. Try `study_source:geo AND study_aliases:SRP388373`. The run links stay available even when the study has no archive ID.

## Table sections

| Section | Fields in order |
|---|---|
| Accessions & study | Run accession, Study accession, Sample accession, Experiment accession, First public, Last updated |
| Taxonomy | Scientific name – Species, Scientific name – Strain, Mutation type, NCBI taxon ID, NCBI lineage |
| Sample | Sample composition, Fungal sample source, Culture medium, Experiment location |
| RNA & library | Assay type, Cellular resolution, Strandedness, RNA enrichment, cDNA priming, Library amplification, Library protocol |
| Sequencing | Read layout, Platform, Instrument model, Sequencing facility, Read count, Base count |
| Titles & descriptions | Study title, Study description, Sample title, Sample description, Experiment title |
| Publications | Linked papers, Authors, Journal, PubMed ID, DOI |
| Duplicates | Duplicate detected, Duplicate run IDs |

The cards also retain names used by submitters, host details, other sample and study identifiers, distinct SRA counting units, additional evidence and duplicate checks. A field can be blank even when a paper is linked. A list of fungi in the study does not establish which ones were present in every library.

## Duplicate detected

Open **Duplicates → Duplicate detected**. Select **Yes** to see every matching run, including the copies hidden in the default view. Click a run to see the evidence or select its duplicate IDs to compare the group. Clearing the filter restores the previous visibility setting.

| Result | Runs | Meaning |
|---|---:|---|
| Yes · A | 7,188 | An archive explicitly connects the IDs, the complete sequencing files match, or both NCBI fingerprints and counts match. |
| Yes · A + I | 470 | The read fingerprint and detailed statistics support inferred reuse. [Example](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261229-87&run=SRR1015595) |
| No · A | 148,463 | No match met these criteria. [Example](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261229-87&run=SRR1587697) |

The 7,658 Yes runs belong to 3,703 groups. Both the representative and its copies are Yes. To keep one run per group, use the default view. Filtering to No excludes representatives as well. A No means no qualifying match was detected in this snapshot. It cannot establish that the data are unique.

The [earlier duplicate audit](Duplicate_audit.zip) preserves the archive evidence, previous group roles and possible matches. Its historical snapshot includes some accessions excluded from this release.

## Snapshot and updates

The [SeqOut bulk snapshot](https://seqout.org/cli/python/parquet/) is dated December 3, 2026. Retrieval took place December 23 Eastern time, December 24 from 04:19 to 04:34 UTC. Archive and paper reviews followed. The website update date and data retrieval date are separate. The catalog is a static snapshot.

For offline use, save the linked HTML file and open it in a current browser. The first load is about 50 MiB. Searches and filters work locally. Source links require internet access.

[Field rules and coverage](COLUMN_AUDIT.md) · [Instrument guide](INSTRUMENTS.md) · [Earlier release notes and audit history](https://github.com/LiaoLabATDartmouth/Interactive_search_of_fungal_RNAseq/blob/ec8b11c06e566d1fd84ad0d4a1139b0df1178bdc/README.md)
