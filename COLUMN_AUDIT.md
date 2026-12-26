# Fungal RNA-seq column audit

25 December 2026 · [Open the browser](https://liaolabatdartmouth.github.io/Interactive_search_of_fungal_RNAseq/Explore_Fungal_RNAseq.html?v=20261225-51) · [Additional column map](Additional_columns_audit.csv) · [54 source fields](SeqOut_fields.csv) · [All 8,722 field comparisons](Column_pairs.tsv)

The **Additional information** menu went from **89 fields to 19**. The browser still opens with the same 14 columns. The change affects how you view and export existing information. Sample assessments and original SeqOut values are preserved. The Run archive field now lists every matching archive.

| Decision | Original fields | Menu options now |
|---|---:|---:|
| Keep individually, including one clearer name | 15 | 15 |
| Combine related information | 30 | 4 |
| Show supporting material in run details and detailed exports | 41 | 0 |
| Show a warning in the run only if needed | 3 | 0 |
| **Total** | **89** | **19** |

## Choosing a view

- **Compare runs** with the two column menus and **Export CSV**. Select Run accession if you plan to join files.
- **Check a finding** by opening a run and expanding the section shown below. The record includes source links, intermediate checks and separate taxonomy ranks.
- **Export the supporting fields** using **Explanations → Export detailed CSV**. This exports the run accession and 86 additional fields, under their original headings, for the current search and filters. The column checkboxes do not limit this file. Join files by `run_accession`. A full export is large, so try one study first.

## Why these fields changed

| New column | What it combines | How to interpret it |
|---|---|---|
| NCBI lineage | 22 ranks and named clades | The submitted taxon’s lineage, with ranks labeled. All 22 filters stay available. Use Reported fungal species for members of a mixture. |
| Linked papers | Composition and library references, cross-checked against the existing citation index | Each citation appears once, in the same order as Authors. A link may apply to the study as a whole. Open the run to check which paper supports each claim. |
| Other study IDs | BioProject, archive study and GEO series | Distinct additional accessions for the study. |
| Other sample IDs | BioSample and archive sample | Distinct additional accessions for the sample. |

### When a run shows a warning

Open a run for any differences in reported base totals and unexplained differences between ENA reads and SRA spots. The browser accounts for the number of spots with mates, including partially paired runs. It also flags unusually long estimated reads or a description that mentions long reads for a short-read instrument. A missing count alone does not trigger a warning.

The current snapshot has 818 runs with at least one warning. Three original fields now supply these notices. They no longer appear as columns, search fields or filters. The original data and historical comparisons remain available for the audit.

In the default view, 94,312 runs had both paper URLs. Of 10,964 pairs with different URLs, 6,961 referred to the same citation and 4,003 referred to distinct citations. The new column retains all 111,094 original run–citation pairs and includes 4,766 additional links already present in the catalog’s PMID and DOI index. A total of 8,738 runs have more than one citation. We used identifiers because separate publications can have identical titles.

### Similar fields that answer different questions

- **Sample composition** tells you how many species and strains the evidence supports. **Reported fungal species** names the identified fungi. There are 3,417 runs listing multiple names. A single listed name alone cannot establish purity.
- **Sample strain** comes from the submitter. The formal NCBI strain appears in the lineage. Of 10,449 runs with an NCBI strain, 4,370 lack a submitted strain value. The species list and the submitted species rank differ in 7,383 runs, including blanks, mixtures and differences in naming. The audit preserves those differences.
- **Library selection** can refer to more than one step of library preparation. **RNA enrichment** identifies the selected RNA fraction. **cDNA priming** describes how copying began. Each of the 34 selection labels has a fixed explanation and amplification description in this catalog. Those descriptions remain on hover and in run details.
- **SRA spots** and the SeqOut read count differ in 6,361 of the 144,243 runs with positive counts in both fields. Another 5,384 have positive spots without a positive displayed read count. **SRA spots with mates** gives a separate count. Keep the three measurements separate when estimating depth.
- **Duplicate status** describes the decision. **Duplicate run IDs** links confirmed matches. Possible matches remain under Review links in the run details.

## What the 54 SeqOut fields mean

This catalog’s original export joins 29 run, sample and experiment fields, 15 study and publication fields, and 10 linked archive and study fields. The total of 54 describes this joined export. Individual SeqOut tables and other queries can have different schemas. [See the exact headers and browser labels](SeqOut_fields.csv), including the empty `disease` column.

The full audit covers 157,116 distinct run accessions. Of these, 156,701 are from SeqOut and 415 are supplementary ENA records. The latter use the same storage layout and remain labeled separately. The default view contains 153,109 SeqOut runs after hiding duplicate copies and the ENA supplement. Distinct accession numbers can still represent copies of the same sequencing data.

## Run archive update

The table and both exports now report all matching archives for an accession. We matched `sra_runs.accession`, `ena_experiments.run_accession`, `dra_runs.accession` and `gsa_experiments.run_accession` in the saved SeqOut tables. This includes 134 default runs with an SRA accession but no matching SRA experiment. The single metadata source previously shown as Run archive can still be found in the run details.

There are five distinct combinations in the default view and eight in the expanded view. The archive menu counts each accession once per archive. In the expanded view, 23 of the 415 supplementary records have an SRA accession. The other 392 carry the separate ENA supplement label. We checked all 157,116 assignments against the evidence register and recalculated the 142 pairwise comparisons that involve this field.

## How we checked the original menu change

We compared the saved raw export with the browser’s underlying data, including empty cells. All 8,484,264 values matched. We also compared all 22,467,588 displayed or exportable values for the 54 source fields and 89 original additional fields before and after the menu change, including the existing supported corrections. They matched across all 157,116 accessions. This checks data preservation. It does not establish that every original archive submission is accurate.

The [pairwise file](Column_pairs.tsv) covers 4,806 comparisons against SeqOut and 3,916 among the additional fields. We compared text values after trimming outer whitespace, preserving case and punctuation. The counts refer to all runs except **identical_default**, which uses the default view. **both_nonblank** counts pairs where both values are present. **identical_nonblank** counts equal, present values. **only_one_filled** counts runs with exactly one value present. Explicit labels such as Unknown count as filled. Two fields can match frequently because both say Unknown, so we checked the meanings and the underlying relationships as well.

## All 89 original fields

Each heading below also names the section to expand in a run. **Filled** counts default runs with a nonempty value, including explicit unknowns. **Details** means the field remains in the run and the detailed CSV. The [column map](Additional_columns_audit.csv) includes distinct counts and coverage for both the default view and all accessions.

### Composition

| # | Original field | Filled | Decision | Reason |
|---:|---|---:|---|---|
| 1 | Sample composition | 153,109 | Keep | Shows how many fungal species and strains the evidence supports. A name alone cannot establish this. |
| 2 | Species counted | 147,801 | Rename as Reported fungal species | Names the fungi used for filtering. In 3,417 runs the list contains more than one fungus. A submitted scientific name can omit members of a mixture. |
| 3 | Fungal sample source | 153,109 | Keep | Describes the material used for RNA extraction. The original isolate’s host can differ from that material. |
| 4 | Sample source evidence | 153,109 | Details | The text and source links explain the sample source assignment. They are most useful beside the run. |
| 5 | Composition evidence | 153,109 | Details | The supporting passage explains the composition label. The table retains the evidence badges and the evidence filter stays available. |
| 6 | Species evidence | 22,120 | Details | Keeps justification for the species list and any nonfungal context together with the run. |

### Library preparation

| # | Original field | Filled | Decision | Reason |
|---:|---|---:|---|---|
| 7 | Run cellular resolution | 153,109 | Keep | Distinguishes cell-level and pooled measurements for this run. The SeqOut single-cell fields describe the study. |
| 8 | Strandedness | 153,109 | Keep | Strand information is independent of the assay name and can affect reuse. |
| 9 | Library selection explained | 153,109 | Details | All 34 selection labels have one explanation apiece. Hover over Library selection or open the run. |
| 10 | RNA enrichment | 153,109 | Keep | Describes the RNA fraction selected. Library selection can instead describe copying RNA or amplifying DNA. |
| 11 | Enrichment source | 153,109 | Details | Identifies the evidence for the enrichment decision and belongs beside the explanation. |
| 12 | cDNA priming | 153,109 | Keep | The first-strand primer is documented for 21,295 runs, including 9,208 labeled simply cDNA. [Review the evidence](./cDNA_priming_audit.zip). |
| 13 | Amplification | 153,109 | Details | Each of the 34 selection labels maps to one amplification description. Hover over Library selection for that description. |
| 14 | Run assay evidence | 153,109 | Details | Provides the basis for the cellular resolution call. Keep the underlying wording with the run. |
| 15 | Strandedness evidence | 153,109 | Details | Explains the strand assignment, including uncertainty, alongside the result. |
| 16 | Enrichment evidence | 153,109 | Details | Supplies the reasoning and links behind RNA enrichment. |
| 17 | Selection evidence | 1,764 | Details | Documents how the archive’s broad selection label was interpreted for 1,764 runs. |
| 18 | Prep clues in archive | 153,109 | Details | An archive clue is an intermediate observation. The enrichment assessment considers all available sources. |
| 19 | Archive evidence | 61,682 | Details | Identifies the record supporting the archive clue. |
| 20 | Library protocol | 76,958 | Keep | Protocol wording can identify kits or steps that the short method labels omit. |

### Publications

| # | Original field | Filled | Decision | Reason |
|---:|---|---:|---|---|
| 21 | Authors | 107,091 | Keep | A byline identifies contributors and supports author search. SeqOut’s journal and article IDs serve different purposes. |
| 22 | Composition publication | 107,091 | Merge into Linked papers | Show each linked citation once. The original URL used for composition stays in the detailed record. |
| 23 | Composition article accession | 96,326 | Details | Records the accession used to connect a paper with the sample. It helps check the link. |
| 24 | Article assessment | 153,109 | Details | Describes how the article was assessed for this run. A linked paper alone does not verify the sample. |
| 25 | Methods check | 153,109 | Details | Reports the status of the methods review, separate from the biological result. |
| 26 | Methods comparison | 82,151 | Details | Text matches can refer to other samples in a study. Keep them available for inspection. |
| 27 | Prior library review | 153,109 | Details | Preserves the earlier assessment for comparison with the current one. |
| 28 | Reviewed library prep | 10,397 | Details | A paper-based assessment can apply to one study arm. The current enrichment column incorporates the applicable evidence. |
| 29 | Library paper notes | 35,982 | Details | Review notes explain the interpretation of the library methods. |
| 30 | Library paper section | 33,365 | Details | Identifies the location of a methods passage in the linked article. |
| 31 | Library article | 94,312 | Merge into Linked papers | Keep a different library paper when it has a distinct identifier. Preserve the original URL and role in the detailed record. |
| 32 | Library article accession | 80,229 | Details | Records which accession links the library paper to the study or sample. |
| 33 | Library platform evidence | 58,830 | Details | Documents the platform mentioned in the paper. The instrument and platform columns show the run-level result. |
| 34 | Paper vs. archive | 19,691 | Details | Preserves the comparison of the paper and archive, including disagreements. |
| 35 | Library study signal | 22,968 | Details | A phrase in study methods may describe a different library. Keep the clue in context. |

### Archive links

| # | Original field | Filled | Decision | Reason |
|---:|---|---:|---|---|
| 36 | Linked BioProject | 13,756 | Merge into Other study IDs | Collect extra BioProject accessions with other study IDs. Each distinct identifier remains available. |
| 37 | Linked archive study | 56,404 | Merge into Other study IDs | Group archive study accessions with related project IDs. Repeated IDs appear once. |
| 38 | Linked BioSample | 10,921 | Merge into Other sample IDs | Group additional BioSample accessions with archive sample IDs. Keep study and sample identifiers separate. |
| 39 | Linked archive sample | 139,115 | Merge into Other sample IDs | Retain archive sample accessions even when the run already has a different BioSample ID. |
| 40 | Linked GEO series | 1,201 | Merge into Other study IDs | Include distinct GEO series IDs with project and study IDs. Only 1,201 default runs use this field. |
| 41 | Sample strain | 98,764 | Keep | The submitter’s strain designation may be absent from the formal taxonomy. Both sources remain available. |
| 42 | Run archive | 153,109 | Keep | Lists every SeqOut archive that indexes the accession. The primary metadata source remains in the run details. |
| 43 | Metadata sources | 153,109 | Details | Lists other databases consulted for verification. They need not be the primary run archive. |
| 44 | Review notes | 13,403 | Details | Keeps exceptions and review comments with the record. |
| 45 | Correction basis | 16,048 | Details | Explains supported corrections. Original values and reasons also remain available in the run view. |

### Instrument and counts

| # | Original field | Filled | Decision | Reason |
|---:|---|---:|---|---|
| 46 | Instrument family | 153,109 | Details | Each of 58 instrument labels maps to one of 36 families. Use the Instrument filter for families or the SeqOut model for detail. |
| 47 | Instrument note | 1,182 | Details | Explains model exceptions for 1,182 runs. The table retains the model itself. |
| 48 | Read check | 153,109 | Warning only | Show a warning in the run only if the estimated length or read description needs review. |
| 49 | Read evidence | 153,109 | Warning only | Explain the issue next to the warning. Omit routine confirmations. |
| 50 | Depth source | 149,992 | Details | Keep the archive name alongside the original measurements. |
| 51 | Depth unit | 149,992 | Details | Identify whether the archive reports ENA reads or SRA spots. |
| 52 | SRA spots | 149,915 | Keep | SRA spots can differ from read counts. They can also be available when the SeqOut count is missing. |
| 53 | SRA spots with mates | 149,915 | Keep | Identifies how many spots have mates. Layout alone cannot give this number. |
| 54 | Depth comparison | 153,109 | Warning only | Show any unexplained difference in the run with the archive counts and units. |
| 55 | Date source | 153,109 | Details | Describes the origin of the release date. The date itself stays in SeqOut. |

### Taxonomy

| # | Original field | Filled | Decision | Reason |
|---:|---|---:|---|---|
| 56 | Kingdom | 153,109 | Merge into NCBI lineage | All default records have the same kingdom. The lineage still identifies it. |
| 57 | Subkingdom | 149,151 | Merge into NCBI lineage | Only one subkingdom appears where assigned. Missing ranks stay blank in detailed exports. |
| 58 | NCBI phylum | 152,802 | Merge into NCBI lineage | Place the phylum in the lineage with the other named ancestors. The phylum filter remains available. |
| 59 | Subphylum | 151,268 | Merge into NCBI lineage | Show subphylum only where NCBI assigns one. |
| 60 | Class | 152,256 | Merge into NCBI lineage | Keep class in rank order within the lineage. |
| 61 | Subclass | 48,318 | Merge into NCBI lineage | Use the rank label to distinguish subclass from class wherever available. |
| 62 | Order | 152,011 | Merge into NCBI lineage | Retain order as a named level of the lineage. |
| 63 | Suborder | 9,817 | Merge into NCBI lineage | Suborder applies to a subset of runs and fits between order and family. |
| 64 | Superfamily | 86 | Merge into NCBI lineage | Only 86 runs have a superfamily. Keep it in the lineage where supplied. |
| 65 | Family | 150,929 | Merge into NCBI lineage | Keep family with the other named ancestors. |
| 66 | Subfamily | 122 | Merge into NCBI lineage | Only 122 runs have a subfamily. Include the rank where supplied. |
| 67 | NCBI genus | 152,370 | Merge into NCBI lineage | Keep the genus assigned by NCBI alongside the species or broader taxon. |
| 68 | Subgenus | 9,743 | Merge into NCBI lineage | Show subgenus only where the record supplies one. |
| 69 | Section | 1,634 | Merge into NCBI lineage | Section provides intermediate detail for some genera. |
| 70 | Species group | 12,226 | Merge into NCBI lineage | A species group is broader than a species. Label its rank explicitly. |
| 71 | NCBI species | 151,203 | Merge into NCBI lineage | Keep the submitted species-rank ancestor. Reported fungal species can include several taxa or reflect different names. |
| 72 | Subspecies | 80 | Merge into NCBI lineage | Retain the subspecies rank for the 80 runs where it is available. |
| 73 | Variety | 156 | Merge into NCBI lineage | Retain the variety rank for the 156 runs where it is available. |
| 74 | Form | 103 | Merge into NCBI lineage | One form occurs across 103 runs. Preserve that value with its rank. |
| 75 | Forma specialis | 1,995 | Merge into NCBI lineage | Label this specialized rank separately from form within the lineage. |
| 76 | NCBI strain | 10,449 | Merge into NCBI lineage | Preserve the NCBI strain even when the submitter’s strain label is absent or different. |
| 77 | Isolate | 1 | Merge into NCBI lineage | Only one default run has an NCBI isolate. Keep its rank in the lineage. |
| 78 | Named clades | 153,109 | Merge into NCBI lineage | Show named clades together at the end of the lineage, separate from the ranked ancestors. |

### Duplicates

| # | Original field | Filled | Decision | Reason |
|---:|---|---:|---|---|
| 79 | Duplicate run IDs | 3,372 | Keep | Names other runs in the same confirmed data group, including copies hidden by default. |
| 80 | Duplicate status | 153,109 | Keep | Distinguishes representatives, copies, unresolved checks and confirmed status. IDs alone cannot distinguish all outcomes. |
| 81 | Representative | 3,372 | Details | Identifies the accession chosen for a duplicate group. The comparison view also shows it. |
| 82 | Group size | 3,372 | Details | Confirmed group size is the number of other IDs plus this run. It remains explicit in the detailed file. |
| 83 | Match evidence | 153,109 | Details | Specifies what the duplicate check used. A match decision and its evidence answer different questions. |
| 84 | Audit notes | 2,750 | Details | Documents exceptions in the duplicate review. |
| 85 | Review links | 770 | Details | Possible matches require review. Keep them separate from confirmed duplicate IDs. |
| 86 | NCBI RunHash | 149,609 | Details | A technical fingerprint supports duplicate checks. Retain the exact value for reproducibility. |
| 87 | NCBI ReadHash | 149,609 | Details | The read fingerprint serves a different check from RunHash. Both remain available for verification. |
| 88 | submitted MD5 | 19,544 | Details | Submitted file checksums identify specific files. Keep them together with the file information. |
| 89 | submitted bytes | 20,316 | Details | Submitted file sizes measure storage in bytes. SeqOut base counts measure sequence length. |
