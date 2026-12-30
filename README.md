# Explainable Machine Learning for Regional Load-Shedding Severity Classification

**Bangladesh · 2019–2026 · Energy analytics and explainable AI**

Research implementation for three-class regional load-shedding severity classification using supply-side constraints, temporal features and ensemble learning.

[View research on AIUB Student Research Portal](https://vpc.aiub.edu/Files/student-research/Explainable_Machine_Learning_for_Regional_Load-Shedding_Severity_Classification_Using_Supply-Side_Co.html)

## Research objectives

1. Classify regional load shedding as no, low or high severity.
2. Identify model-associated severity drivers using SHAP.
3. Examine regional vulnerability and inform policy recommendations.

## Methodology

![Research workflow](figures/methodology.svg)

The notebook uses region-specific medians of positive load-shedding values to distinguish low from high severity. Features include gas/liquid-fuel constraints, coal supply, Kaptai water levels, plant shutdowns, generation shortfall, temperature, calendar variables, regional interactions, and lagged and rolling supply constraints.

## Dataset

| Property | Value |
|---|---:|
| Original daily records | 2,428 |
| Original columns | 45 |
| Cleaned daily records | 2,420 |
| Regional series | 9 |
| Region-day samples | 21,780 |
| Training / test samples | 17,424 / 4,356 |

Dataset: *Extended Bangladesh Electricity Dataset: Daily Demand, Generation, Load Shedding, and Supply Constraints (2019–2026)*. The notebook expects `updated_dataset_2019_2026.xlsx`. The data are not bundled here; see [dataset setup](data/README.md) for notebook input instructions.

**Published dataset:** [Mendeley Data DOI: 10.17632/yp5y4thtfm.1](https://doi.org/10.17632/yp5y4thtfm.1) — Md. Musfiqur Rahman and Md Ramim Islam (2026), CC BY 4.0. Additional records were collected from the [Bangladesh Power Development Board (BPDB) Daily Generation Archive](https://misc.bpdb.gov.bd/daily-generation-archive). Full source attribution and reproduction details are documented in the published dataset record.

## Recorded experimental results

| Metric | Voting ensemble |
|---|---:|
| Accuracy | 92.24% |
| Macro-F1 | 0.7766 |
| Macro ROC-AUC | 0.9715 |
| Macro average precision | 0.8183 |

![Model comparison](figures/model_comparison.svg)

Results are transcribed from the saved notebook outputs, not from a new run. See [model metrics](results/model_comparison.csv). The ensemble averages probabilities from LightGBM, Random Forest, SMOTE-XGBoost and XGBoost. LightGBM is used for the saved SHAP analysis.

## Repository structure

```text
.
├── README.md
├── notebooks/
│   └── load_shedding_severity.ipynb
├── requirements.txt
├── .gitignore
├── data/
│   └── README.md
├── figures/
│   ├── methodology.svg
│   └── model_comparison.svg
└── results/
    └── model_comparison.csv
```

## Reproduction

The original [notebook](notebooks/load_shedding_severity.ipynb) is preserved byte-for-byte, including saved outputs. Kaggle is the recommended execution environment because the notebook uses Kaggle-specific input and output paths. Attach the dataset above and run cells in order. For local exploration, install dependencies with `pip install -r requirements.txt`, launch Jupyter and place the workbook in the notebook working directory. Local full execution requires accommodating the existing Kaggle output paths. Dependency versions are not pinned because the original environment lockfile is unavailable.

## Interpretation and limitations

The original experiment uses a stratified random region-day split, not a chronological or grouped-date holdout. Label thresholds and some preprocessing statistics are computed before splitting, and ensemble selection uses test-set scores. Reported metrics are therefore descriptive of the original experiment and should not be interpreted as independent prospective forecasting performance. SHAP describes model associations rather than causal effects. No research logic has been modified in this documentation update.

## Research reference

*Explainable Machine Learning for Regional Load-Shedding Severity Classification Using Supply-Side Constraints in Bangladesh*, I-COStE 2026. 

**Student authors:** Md. Musfiqur Rahman, Md. Ramim Islam, Mahmudur Rahman Mitul, and Tawfiqul Hasan.

**Supervisors:** Sultanul Arifeen Hamim and Muhammad Firoz Mridha.

Repository maintained by Md. Musfiqur Rahman. See the [AIUB research listing](https://vpc.aiub.edu/Files/student-research/Explainable_Machine_Learning_for_Regional_Load-Shedding_Severity_Classification_Using_Supply-Side_Co.html). Cite the formal paper when using this work; publication DOI is not verified here.

## License

The original source code written by Md. Musfiqur Rahman in `notebooks/load_shedding_severity.ipynb`, and the author-owned dependency specification in `requirements.txt`, are available under the [MIT License](LICENSE). This grant applies only to the author's code, not to the paper, its co-authors' contributions, notebook outputs, figures, reported results, or third-party software.

The separately published electricity dataset remains under its existing [CC BY 4.0 license](https://creativecommons.org/licenses/by/4.0/) and must be cited according to its own terms. Please also cite the research publication when using the implementation.
