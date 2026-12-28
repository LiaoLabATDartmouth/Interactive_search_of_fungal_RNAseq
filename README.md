# Fungal short-read RNA-seq

**[Open the browser](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261228-74)** · [Field guide](COLUMN_AUDIT.md) · [Download for offline use](https://github.com/LiaoLabATDartmouth/Interactive_search_of_fungal_RNAseq/raw/refs/heads/main/Explore_Fungal_RNAseq.html)

Updated December 28, 2026. The browser covers fungal **short-read RNA sequencing**, including single-end and paired-end runs, bulk and single-cell libraries, and mixed samples. Fungal taxonomy does not establish sample purity.

There are **156,912 runs**. The default view shows **152,536**. Use the checkbox below the table to include redundant copies and supplementary ENA records. Each run accession appears once. Different runs can come from the same sample.

## Find a run

- Choose one of eight sections to move across the table. The run accession stays visible. Click a value for its details or a header to sort.
- Search across the catalog, or pick a field. For example, try `sample_strain=SC5314 AND species:"Candida albicans"` or `author:Cramer AND species:"Aspergillus fumigatus"`. Search also accepts OR, parenthesized groups and quoted phrases.
- Choose **Add filters** to select more categories, including **Scientific name – Strain**. Choices in one filter are alternatives. A run must match each filter you use.
- Open **Explanations** to search the rules for all 47 fields. Select **Export CSV** for the filtered table or open **Explanations** for the detailed evidence CSV.

## Read the badges

| Badge | Meaning |
|---|---|
| **P** | Paper, supplement or citation metadata |
| **A** | Archive record, including submitted metadata and NCBI taxonomy |
| **I** | Inferred from the cited information or calculated from records |

Badges apply to individual values and can appear together. They describe provenance. They do not grade confidence. Missing and undetermined values have no badge. A paper linked to a study can inform one field without supporting the others.

Run cards retain differing original values, source links, direct excerpts for conflicts and the reason a value was used. See [an instrument discrepancy](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261228-74&run=SRR5533656) or [a split species and strain](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261228-74&run=SRR21460048). When another reference lacks an exact excerpt, its link appears separately.

## Where did the work happen?

[Open SRR1548331](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261228-74&run=SRR1548331) to see how one run can have three places. Select a value to see the sources in its run card.

| Field | What it tells you | Example |
|---|---|---|
| Isolate origin | Where the fungus was first obtained | Paris, France. The archive describes a hospital isolate collected in 1989. |
| Experiment location | Where researchers grew, treated or harvested the material for RNA | United States, **P + I**. This country estimate comes from corresponding author Robert A. Cramer’s Dartmouth affiliation. The exact site is unknown. |
| Sequencing facility | The laboratory or service provider that sequenced the library | OHSU’s Massively Parallel Sequencing Shared Resource. TGEN-NORTH submitted the data. |

Each field has a search option and a filter. Try `isolate_origin:"France: Paris" AND experiment_location:"United States" AND sequencing_facility:OHSU`. The detailed CSV includes badges and sources for each of the three fields. Use the I badge to distinguish estimates before analyzing sites.

## Table sections

| Section | Fields in order |
|---|---|
| Sample | Run accession, Scientific name – Species, Scientific name – Strain, Isolate origin, Sample composition, Fungal sample source, Composition evidence, Experiment location |
| RNA & library | Cellular resolution, Assay type, Strandedness, RNA enrichment, cDNA priming, Library source, Library selection, Library protocol |
| Sequencing | Read layout, Platform, Instrument model, Sequencing facility, Read count, Base count |
| Taxonomy | NCBI taxon ID, NCBI lineage |
| Titles & descriptions | Study title, Study description, Sample title, Sample description, Experiment title |
| Accessions & study | Study accession, Sample accession, Experiment accession, Main study ID, Study aliases, Study source, Run archive, Submitting center, Study country code, First public, Last updated |
| Publications | Linked papers, Authors, Journal, PubMed ID, DOI |
| Duplicates | Duplicate status, Duplicate run IDs |

The cards also retain names used by submitters, host details, other sample and study identifiers, distinct SRA counting units, additional evidence and duplicate checks. A field can be blank even when a paper is linked. A list of fungi in the study does not establish which ones were present in every library.

## Compare duplicate runs

A duplicate group has one representative and at least one redundant record. The other run IDs open a comparison. “No duplicate detected” means the available archive records did not identify matching sequencing data in this catalog. “Unverified” means a possible match remains uncertain. The duplicate filter includes hidden copies so either side of a match can be found. The [historical duplicate audit](Duplicate_audit.zip) uses the earlier label “Unique” and includes records screened out of this release.

## Snapshot and updates

The [SeqOut bulk snapshot](https://seqout.org/cli/python/parquet/) is dated December 3, 2026. Retrieval took place December 23 Eastern time, December 24 from 04:19 to 04:34 UTC. Archive and paper reviews followed. The website update date and data retrieval date are separate. The catalog is a static snapshot.

For offline use, save the linked HTML file and open it in a current browser. The first load is about 50 MiB. Searches and filters work locally. Source links require internet access.

[Field rules and coverage](COLUMN_AUDIT.md) · [Instrument guide](INSTRUMENTS.md) · [Earlier release notes and audit history](https://github.com/LiaoLabATDartmouth/Interactive_search_of_fungal_RNAseq/blob/ec8b11c06e566d1fd84ad0d4a1139b0df1178bdc/README.md)
