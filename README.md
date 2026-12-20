# Survey Analysis Code: Information Sources and Adoption of Care Practices During COVID-19

## Overview

During the early COVID-19 pandemic, emergency clinicians had to make high-stakes care decisions with limited and rapidly changing evidence. This repository contains the analysis code for a national survey of more than 1,600 U.S. emergency physicians and nurses. The survey examined where clinicians turned for information during that period and how reliance on different information sources was associated with adoption of three early-pandemic practices (PPE reuse, high-flow oxygen, and ivermectin). The analysis also examined the role of clinician decision-making autonomy.

## Research questions

* Where did ED clinicians get their information early in the pandemic?
* Was reliance on particular information sources associated with adopting practices supported by later evidence?

## Key findings

The findings below, the website, and the figures in `results/` come from an earlier exploratory analysis of physicians and nurses.

Clinicians relied on distinct clusters of information sources, including professional networks and authorities, academic publications, news and social media, and blogs and podcasts.

Professional networks and academic literature were more strongly associated with adoption of practices later supported by evidence (e.g., high-flow oxygen). News and social media use was associated with higher adoption of practices that later showed limited or mixed evidence (e.g., ivermectin, PPE reuse). Greater decision-making autonomy was associated with lower adoption of PPE reuse and ivermectin and higher adoption of high-flow oxygen among physicians.

## Code overview

This code processes raw survey data from emergency department clinicians to produce an analysis-ready dataset and replicate the study’s primary findings. The pipeline first filters respondents to eligible cases and cleans and recodes demographic and geographic variables, including derivation of practice setting classifications. It then constructs composite measures of information source use and related constructs, and applies principal component analysis with varimax rotation to summarize patterns of information use and visualize factor loadings. Using these derived measures, the code fits multivariable logistic regression models to examine associations between information environments, decision-making autonomy, and adoption of early-pandemic clinical practices, restricting analyses to clinicians with at least some flexibility to make care decisions. Finally, the pipeline generates publication-ready tables and figures, including descriptive summaries, PCA visualizations, and adjusted odds ratio plots.

Pipeline (script order)

* 01_filter_data.R → filter respondents, save intermediate dataset
* 02_clean_data.R → clean/recode/join RUCA, save data/clean_data.rds
* 03_handle_scales.R → create subscale/composite averages
* 04_table_one.R → export results/table_one.docx
* 05_eda.R → descriptive plots + group comparisons
* 06_pca.R → PCA + loadings/scree/heatmap plots
* 07_logistic_models.R → adjusted logistic models + forest plots
* 08_innovation_factors.R → justification heatmaps/bars + unadjusted ORs
* 09_key_visualizations.Rmd → runs scripts 04–08 and assembles the key figures and tables shown on the website

## Outputs

View the exploratory data analysis and selected results: [christinahbr.github.io/covid-clinician-information](https://christinahbr.github.io/covid-clinician-information/) (source: [index.html](index.html), images in [results/](results/)).

Running the full pipeline will generate:
* data/clean_data.rds (analysis-ready dataset)
* results/table_one.docx (Table 1 demographics)
* figures including PCA loadings, adjusted odds ratio forest plots, and bar charts

## How to run the analysis

The raw survey data are not publicly available because of confidentiality and data use agreements, so the scripts are shared for transparency and will not run without the restricted data. With access to the data, install the required packages and run the scripts in order from the project root.

## Required Packages

All analyses were conducted in R (≥ 4.2). The scripts load the following packages, and `utils/load_packages.R` installs any that are missing.

### Data manipulation and tidying
```
tidyverse  dplyr  tidyr  tibble  purrr  stringr  forcats  rlang  data.table  labelled
```

### Statistical analysis
```
psych        # PCA with varimax rotation
missMDA      # imputation before PCA
broom  broom.mixed  emmeans  effectsize  mediation
tableone  gtsummary   # descriptive tables
```

### Visualization
```
ggplot2  ggrepel  ggtext  ggh4x  ggsignif  ggVennDiagram  patchwork  scales  RColorBrewer  showtext  sf
```

### Tables and reporting
```
gt  flextable  officer  kableExtra  knitr  rmarkdown
```

### File I/O
```
haven  readr  readxl  openxlsx  here
```

You can install all required packages with:

```
install.packages(c(
  "tidyverse", "dplyr", "tidyr", "tibble", "purrr", "stringr", "forcats", "rlang",
  "data.table", "labelled", "psych", "missMDA", "broom", "broom.mixed", "emmeans",
  "effectsize", "mediation", "tableone", "gtsummary", "ggplot2", "ggrepel", "ggtext",
  "ggh4x", "ggsignif", "ggVennDiagram", "patchwork", "scales", "RColorBrewer",
  "showtext", "sf", "gt", "flextable", "officer", "kableExtra", "knitr", "rmarkdown",
  "haven", "readr", "readxl", "openxlsx", "here"
))
```

## Citation

If you use this code, please cite:

Huber C, Hassler G, Cohen CC, Qureshi N, Vazquez E, Huilgol SS, Berdahl CT, Mendel P, Fischer SH.  
*Information Sources and Adoption of Emerging Care Practices Among Emergency Clinicians During the COVID-19 Pandemic.*  
Manuscript in preparation.

## License

This repository is shared under the MIT License.
