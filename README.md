# MKI67 Expression and Overall Survival in Breast Cancer (GEPIA2)

An exploratory, beginner-friendly bioinformatics project using free public data (TCGA and GTEx) through the GEPIA2 web platform.

> **Educational use only. Not medical advice.** This is an exploratory analysis of existing data. It is not a clinical test and cannot show that MKI67 causes any outcome.

## Research question

Is *MKI67* expression higher in breast tumour samples than in normal breast tissue, and is higher expression associated with overall survival in breast cancer?

## Summary of findings

| Analysis | Cohort | Samples | Result |
|---|---|---|---|
| Tumour vs normal expression | TCGA-BRCA vs matched TCGA normal + GTEx | Tumour n = 1085, normal n = 291 | MKI67 higher in tumour (significant at the p < 0.01 cutoff; median about 3.6 vs about 0.55 log2(TPM + 1), read from the plot) |
| Overall survival (median cutoff) | BRCA | High n = 534, low n = 535 | HR(high) = 1.1, log-rank p = 0.51, not significant |

- MKI67 mRNA was clearly higher in tumours than in normal tissue.
- High and low MKI67 groups did not differ significantly in overall survival; the curves overlap and cross.
- GEPIA2 did not report an exact p-value for the expression comparison or a confidence interval for the hazard ratio, so none is given.
- These results do not establish causality or independent prognostic value.

## Figures

| Figure 1: tumour vs normal | Figure 2: overall survival |
|---|---|
| ![Figure 1](figures/Figure1_MKI67_BRCA_Boxplot.png) | ![Figure 2](figures/Figure2_MKI67_Survival.png) |

## Repository structure

```
MKI67-BRCA-GEPIA2/
├── README.md
├── LICENSE
├── .gitignore
├── report/
│   ├── MKI67_BRCA_Mini_Report.docx   # full mini-report (editable)
│   └── MKI67_BRCA_Mini_Report.pdf    # same report as PDF
├── figures/
│   ├── Figure1_MKI67_BRCA_Boxplot.png
│   └── Figure2_MKI67_Survival.png
└── results/
    └── results_table.csv             # settings and key statistics
```

## How to reproduce

Accessed on **19 December 2026**. Menu labels on GEPIA2 may change; check its current documentation.

1. Open <http://gepia2.cancer-pku.cn/>.
2. **Expression DIY > Box Plots**: gene = `MKI67`, dataset = `BRCA`, match TCGA normal and GTEx data, default thresholds (|log2FC| cutoff = 1, p-value cutoff = 0.01), expression in log2(TPM + 1).
3. **Survival Plots**: gene = `MKI67`, dataset = `BRCA`, endpoint = overall survival, group cutoff = median, plot in months.
4. Record the settings, sample numbers, HR and log-rank p-value, and save the plots.

## Limitations

- Previously collected datasets; no patients were recruited by the author.
- TCGA and GTEx samples differ in collection and processing, so tumour vs normal is not a perfectly matched comparison.
- The high/low survival split depends on the median cutoff; other cutoffs or cohorts may give different results.
- Unadjusted Kaplan-Meier comparison: age, stage, subtype and treatment are not accounted for, and subtypes are pooled.
- MKI67 mRNA is not the same as the Ki-67 immunohistochemistry index used in most clinical studies.
- Association does not demonstrate causation.

## Data sources and citation

- GEPIA2: Tang Z, Kang B, Li C, Chen T, Zhang Z. *Nucleic Acids Research* 2019;47(W1):W556-W560. <http://gepia2.cancer-pku.cn/>
- TCGA: Cancer Genome Atlas Network. *Nature* 2012;490:61-70.
- GTEx: GTEx Consortium. *Science* 2020;369(6509):1318-1330.

The full reference list (30 references) is in the report.

## Possible extensions

- Repeat the analysis in an independent breast cancer dataset.
- Stratify by subtype and model MKI67 as a continuous variable.
- Adjust for clinical variables (for example in a Cox model).

## Author

Rubab Ishaq

## License

See `LICENSE`. Data are from public resources (TCGA, GTEx) and remain subject to their own terms of use.
