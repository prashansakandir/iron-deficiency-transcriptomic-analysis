# Transcriptomic Analysis of Systemic Iron Deficiency in Chronic Heart Failure

**Status:** In progress — dataset verification and analysis workflow setup.

## Research question

Which blood gene-expression patterns and biological pathways are associated with systemic iron deficiency among people with chronic heart failure?

## Dataset

- **GEO accession:** [GSE175739](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE175739)
- **Organism:** *Homo sapiens*
- **Sample type:** Whole blood
- **Technology:** Expression profiling by microarray
- **Platform:** [GPL16686 — Affymetrix Human Gene 2.0 ST Array](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GPL16686)
- **Samples:** 14 (7 systemic iron-deficiency cases and 7 controls, according to the GEO Series record)

The study population consists of people with chronic heart failure. Findings from this dataset will therefore be interpreted in that clinical context and will not be generalised to uncomplicated iron-deficiency anaemia or the wider population.

## Planned workflow

1. Verify sample annotations, group labels, and available processed/raw data from GEO.
2. Inspect sample metadata and expression distributions; document quality-control decisions.
3. Prepare platform-specific probe annotation and an analysis-ready expression matrix.
4. Perform differential-expression analysis using an appropriate linear-model workflow (planned: **limma**), after confirming data format and preprocessing.
5. Apply multiple-testing correction and report effect sizes alongside adjusted p-values.
6. Explore relevant biological processes and pathways.
7. Interpret iron-regulation candidates only in light of the observed results; candidate genes are not assumed to be differentially expressed.

## Candidate genes for biological review

TFRC, FTH1, FTL, SLC40A1, HAMP, ALAS2, HBB, and HMOX1.

These are a literature-informed review list, not a pre-declared list of significant findings.

## Repository structure

- `data/raw/` — source data downloaded from GEO (large source files may be linked rather than committed)
- `data/processed/` — documented, analysis-ready data products
- `scripts/` — reproducible R scripts
- `results/tables/` — analysis tables
- `results/figures/` — generated figures
- `references/` — papers and data-source notes
- `notebook/` — research log and decisions

## Reproducibility

The analysis will be performed in R. Script versions, package information, data provenance, sample exclusions, and analysis parameters will be recorded. No results will be reported until the corresponding analysis has been run and checked.

## Important limitations

- Small discovery dataset (14 samples).
- Blood expression is not a direct measurement of gene expression in heart tissue or bone marrow.
- The cohort is specific to chronic heart failure with systemic iron status as the comparison.
- Microarray probe annotation and preprocessing choices can affect gene-level summaries.
- Differential expression and enrichment are exploratory associations; they do not establish causation, diagnose iron deficiency, or validate a diagnostic test.

## Data source

NCBI Gene Expression Omnibus: [GSE175739](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE175739).

## Author

MSc Biotechnology student — independent learning and research portfolio project.
