# Fungal short-read RNA-seq

**[Open the browser](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261228-77)** · [Field guide](COLUMN_AUDIT.md) · [Download for offline use](https://github.com/LiaoLabATDartmouth/Interactive_search_of_fungal_RNAseq/raw/refs/heads/main/Explore_Fungal_RNAseq.html)

Updated December 28, 2026. The browser covers fungal **short-read RNA sequencing**, including single-end and paired-end runs, bulk and single-cell libraries, and mixed samples. Fungal taxonomy does not establish sample purity.

There are **156,912 runs**. The default view shows **152,536**. Use the checkbox below the table to include redundant copies and supplementary ENA records. Each run accession appears once. Different runs can come from the same sample.

## Find a run

- Choose one of eight sections to move across the table. The run accession stays visible. Click a value for its details or a header to sort.
- Search across the catalog, or pick a field. For example, try `sample_strain=SC5314 AND species:"Candida albicans"` or `author:Cramer AND species:"Aspergillus fumigatus"`. Search also accepts OR, parenthesized groups and quoted phrases.
- Choose **Add filters** to select more categories, including **Scientific name – Strain**. Choices in one filter are alternatives. A run must match each filter you use.
- Open **Explanations** to search the rules for all 46 fields. Select **Export CSV** for the filtered table or open **Explanations** for the detailed evidence CSV.

## Find a species or strain

**Taxonomy → Species** uses the same names as **Scientific name – Species**. A mixed sample can appear under each of its listed fungi. The total counts each run once.

**Scientific name – Strain** includes clinical isolate IDs and names assigned by researchers. Try \`sample_strain=YOH001\` to find six runs, including [SRR20666405](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261228-77&run=SRR20666405). Its [GEO sample](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM6402545) lists YOH001. The [NCBI taxon](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=4932) identifies the species.

**NCBI strain** lists only names at that rank in the submitted lineage. Use **Search Scientific name – Strain** inside that menu to carry your search over to the sample labels. Open a run to see how the two names compare.

## Read the badges

| Badge | Meaning |
|---|---|
| **P** | Paper, supplement or citation metadata |
| **A** | Archive record, including submitted metadata and NCBI taxonomy |
| **I** | Inferred from the cited information or calculated from records |

Badges apply to individual values and can appear together. They describe provenance. They do not grade confidence. Missing and undetermined values have no badge. A paper linked to a study can inform one field without supporting the others.

Run cards retain differing original values, source links, direct excerpts for conflicts and the reason a value was used. See [an instrument discrepancy](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261228-77&run=SRR5533656) or [a split species and strain](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261228-77&run=SRR21460048). When another reference lacks an exact excerpt, its link appears separately.

## Where did the work happen?

[Open SRR1548331](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261228-77&run=SRR1548331) to see where the experiment and sequencing took place. Select a value to see the sources in its run card.

| Field | What it tells you | Example |
|---|---|---|
| Experiment location | Where researchers grew, treated or harvested the material for RNA | United States, **P + I**. This country estimate comes from corresponding author Robert A. Cramer’s Dartmouth affiliation. The exact site is unknown. |
| Sequencing facility | The laboratory or service provider that sequenced the library | OHSU’s Massively Parallel Sequencing Shared Resource. TGEN-NORTH submitted the data. |

Each field has a search option and a filter. Try `experiment_location:"United States" AND sequencing_facility:OHSU`. The detailed CSV includes badges and sources for both fields. Use the I badge to distinguish estimates before analyzing sites.

An **I** beside the experiment location can mean the country was estimated from author affiliations. An **I** beside a sequencing facility can mean the run was matched to a group of libraries in a paper. Open the card to see which evidence applies.

## Table sections

| Section | Fields in order |
|---|---|
| Sample | Run accession, Scientific name – Species, Scientific name – Strain, Sample composition, Fungal sample source, Composition evidence, Experiment location |
| RNA & library | Cellular resolution, Assay type, Strandedness, RNA enrichment, cDNA priming, Library source, Library selection, Library protocol |
| Sequencing | Read layout, Platform, Instrument model, Sequencing facility, Read count, Base count |
| Taxonomy | NCBI taxon ID, NCBI lineage |
| Titles & descriptions | Study title, Study description, Sample title, Sample description, Experiment title |
| Accessions & study | Study accession, Sample accession, Experiment accession, Main study ID, Study aliases, Study source, Run archive, Submitting center, Study country code, First public, Last updated |
| Publications | Linked papers, Authors, Journal, PubMed ID, DOI |
| Duplicates | Duplicate detected, Duplicate run IDs |

The cards also retain names used by submitters, host details, other sample and study identifiers, distinct SRA counting units, additional evidence and duplicate checks. A field can be blank even when a paper is linked. A list of fungi in the study does not establish which ones were present in every library.

## Duplicate detected

Choose **Add filters → Duplicate detected**. Select **Yes** to see every matching run, including the copies hidden in the default view. Click a run to see the evidence or select its duplicate IDs to compare the group. Clearing the filter restores the previous visibility setting.

| Result | Runs | Meaning |
|---|---:|---|
| Yes · A | 7,205 | An archive explicitly connects the IDs, the complete sequencing files match, or both NCBI fingerprints and counts match. |
| Yes · A + I | 470 | The read fingerprint and detailed statistics support inferred reuse. [Example](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261228-77&run=SRR1015595) |
| No · A | 149,237 | No match met these criteria. This includes 180 runs with inconclusive comparisons. [Example](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261228-77&run=SRR1587697) |

The 7,675 Yes runs belong to 3,710 groups. Both the representative and its copies are Yes. To keep one run per group, use the default view. Filtering to No excludes representatives as well. A No means no qualifying match was detected in this snapshot. It cannot establish that the data are unique.

The [earlier duplicate audit](Duplicate_audit.zip) preserves the archive evidence, previous group roles and possible matches. Its historical snapshot includes some accessions excluded from this release.

## Snapshot and updates

The [SeqOut bulk snapshot](https://seqout.org/cli/python/parquet/) is dated December 3, 2026. Retrieval took place December 23 Eastern time, December 24 from 04:19 to 04:34 UTC. Archive and paper reviews followed. The website update date and data retrieval date are separate. The catalog is a static snapshot.

For offline use, save the linked HTML file and open it in a current browser. The first load is about 50 MiB. Searches and filters work locally. Source links require internet access.

[Field rules and coverage](COLUMN_AUDIT.md) · [Instrument guide](INSTRUMENTS.md) · [Earlier release notes and audit history](https://github.com/LiaoLabATDartmouth/Interactive_search_of_fungal_RNAseq/blob/ec8b11c06e566d1fd84ad0d4a1139b0df1178bdc/README.md)
