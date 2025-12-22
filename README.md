# anat40040-gene-expression-analysis-and-interpretation
# ANAT40040 Assignment 2: Gene Expression Analysis (ERBB2/HER2+ Breast Cancer)

This notebook performs an end-to-end gene expression analysis of the HER2/ERBB2-amplified breast cancer subtype using TCGA Breast Invasive Carcinoma (Pan-Cancer Atlas 2018) data obtained from cBioPortal. The workflow integrates RNA-seq expression, copy-number alteration (CNA) data (to call ERBB2 amplification), and clinical survival metadata, then identifies differentially expressed genes, performs pathway enrichment, and evaluates a prognostic signature using a Lasso-Cox model.

---

## What the notebook does

### 1) Data ingestion + harmonization
- Reads RNA-seq, clinical patient data, and CNA data from a local dataset folder.
- Cleans clinical column names and matches patient IDs across sources to create a “clean cohort”.
- Produces a matched cohort of **1068** patients/samples (after ID intersection). 

### 2) Define ERBB2 amplification status from CNA
- Extracts the CNA row for ERBB2 and defines:
  - `Amplified` if ERBB2 CNA value `> 0`
  - `Non_Amplified` otherwise
- Builds a metadata table used as the DE design variable. 

### 3) Differential expression (DESeq2)
- Builds a `DESeqDataSet` with design: `~ ERBB2_amplified`
- Performs filtering of low-expression genes (keeps genes with sufficient counts)
- Runs DESeq2 normalization + testing and produces ranked DE results. 

### 4) Visualization
- Example outputs include:
  - tables of top DE genes (ranked by effect size or significance)
  - heatmap of top significant DE genes (via `pheatmap`) 

### 5) Functional enrichment (GO/KEGG/Reactome)
- Splits significant DE genes into upregulated and downregulated sets.
- Runs enrichment analyses using:
  - GO Biological Process (clusterProfiler)
  - KEGG pathways (+ visualizations via enrichplot/pathview)
  - Reactome pathways (ReactomePA)

### 6) Prognostic modeling (survival)
- Uses `survival` + `glmnet` to fit a penalized Cox (Lasso-Cox) model and assess whether DE genes form a predictive survival signature.

---

## Project structure (expected)

The notebook assumes an R-project style working directory and a local data folder like: <br>
├── ANAT40040-Gene-Expression-Analysis.Rmd <br>
├── ANAT40040-Gene-Expression-Analysis.html <br>
└── brca_tcga_pan_can_atlas_2018/ <br>
├── data_mrna_seq_v2_rsem.txt <br>
├── data_clinical_patient.txt <br>
└── data_cna.txt


The notebook uses these paths (relative to project root): 
- `brca_tcga_pan_can_atlas_2018/data_mrna_seq_v2_rsem.txt`
- `brca_tcga_pan_can_atlas_2018/data_clinical_patient.txt`
- `brca_tcga_pan_can_atlas_2018/data_cna.txt`

---

## Requirements

### R
- A recent R installation (the report was generated in an R + Bioconductor environment).

### Key R packages used
- **Differential expression:** `DESeq2`
- **Annotation/mapping:** `org.Hs.eg.db`
- **Plots:** `ggplot2`, `pheatmap`
- **Enrichment:** `clusterProfiler`, `enrichplot`, `pathview`, `ReactomePA`
- **Reporting:** `knitr`
- **Modeling:** `glmnet`, `survival`

> Note: The notebook includes installation snippets (e.g., using `BiocManager`) and ends with generation of a package bibliography via `knitr::write_bib()`.

---

## How to run

1) **Download / prepare the dataset**
- Obtain the **TCGA BRCA Pan-Cancer Atlas 2018** dataset from cBioPortal and export:
  - RNA-seq expression file
  - CNA file
  - clinical patient file
- Place them into the folder: `brca_tcga_pan_can_atlas_2018/` with the filenames listed above.

2) **Open the R Markdown notebook**
- Open `ANAT40040-Gene-Expression-Analysis.Rmd` in RStudio.

3) **Install dependencies**
- Run the setup chunk(s) or install packages manually (recommended once per environment).

4) **Knit**
- Knit to HTML to reproduce `ANAT40040-Gene-Expression-Analysis.html` (or run interactively chunk-by-chunk).

---

## Outputs you should expect

Depending on your local setup and whether you knit or run interactively, you will typically generate:
- Summary tables (e.g., ERBB2 amplified vs non-amplified counts, top DE genes)
- QC/diagnostic plots and heatmaps
- GO/KEGG/Reactome enrichment visualizations (dotplots, treeplots, etc.)
- Survival modeling outputs (Lasso-selected features / model summaries) 

---

## Reproducibility tips

- Keep the raw cBioPortal export files unchanged (header quirks matter, the notebook removes the first 4 rows of the clinical patient file).
- Consider using:
  - `renv` for package locking, or
  - a container/conda environment (if your course allows it)
- Use the same gene ID conventions as the notebook (Entrez IDs are used for mapping and enrichment). 

---

## Data notes / assumptions

- ERBB2 amplification is inferred directly from CNA values (`> 0` treated as amplified). 
- Patient/sample IDs are harmonized by truncating to the first 12 characters for intersection across files. 

---

## Citation / credits

- TCGA BRCA (Pan-Cancer Atlas 2018) via cBioPortal.
- The notebook includes an automatically generated bibliography for R packages used (`knitr::write_bib()`). 


