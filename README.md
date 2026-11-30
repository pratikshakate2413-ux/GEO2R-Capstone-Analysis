GEO2R Capstone Analysis

Project Overview

Differential gene expression analysis using the GEO2R tool and the public GEO dataset GSE10072.

Biological Question

Which genes show different expression levels between lung adenocarcinoma tumor samples and normal lung tissue samples?

Dataset Information

- GEO Accession: GSE10072
- Organism: Homo sapiens
- Disease: Lung adenocarcinoma
- Comparison: Tumor vs Normal

Methodology

1. Selected the GSE10072 dataset from NCBI GEO.
2. Divided samples into two groups: Tumor and Normal.
3. Used GEO2R to compare gene expression between the groups.
4. Generated a differential expression results table.
5. Applied multiple-testing correction using the GEO2R analysis settings.

Statistical Analysis

The analysis includes:

- Adjusted P-value (adj.P.Val)
- P-value
- Log Fold Change (logFC)
- t-statistic
- B-statistic

Genes were ranked according to statistical significance.

Results and Interpretation

The GEO2R analysis generated a ranked table of differentially expressed genes between tumor and normal samples.

The top results include genes such as FAM107A, CD36, GRK5 and CA4.

These results suggest differences in gene expression between the two sample groups. Further validation is required before drawing biological conclusions.

Limitations and Confounders

- Differences in age and gender may influence gene expression.
- Smoking status may act as a confounding factor.
- Sample size and dataset characteristics may affect the results.
- Gene expression findings require independent validation.

Files

- GSE10072.top.table.tsv – GEO2R differential expression results.

Tool Used

NCBI GEO2R: https://www.ncbi.nlm.nih.gov/geo/geo2r/

Conclusion

This project demonstrates differential gene expression analysis using a public gene expression dataset and GEO2R.
