# Causal Effect-Based Prioritization of Customer Churn Interventions

Research code and experimental results accompanying the manuscript **Causal Effect-Based Prioritization of Customer Churn Interventions: A Comparative Study of Structural and Predictive Ranking Strategies**.

## Overview

This study investigates the prioritization of customer retention interventions using three complementary ranking strategies:

- **Structural Ranking (SR):** a proposed structural score (SS) combining direct and indirect weighted pathways to churn in a DAG learned using a target-sink adaptation of DAG-NoCurl.
- **Causal Effect Ranking (CER):** intervention-specific causal effect scores (CES), based on DoWhy-based identification and regression adjustment.
- **Predictive Ranking (PR):** predictive scores (PS) obtained by aggregating normalized SHAP feature importance across LightGBM and Balanced Random Forest (BRF).

The strategies are compared using a common catalogue of ten admissible interventions and cumulative intervention budgets from one to ten. The evaluation uses frozen predictive models and classification thresholds on an independent test dataset. The outcomes represent simulated reductions in predicted churn risk, not experimentally validated retention effects.

## Dataset

The experiments use the IBM Telco Customer Churn dataset (7,043 customer records). The repository includes the original dataset and supplied training (4,930), validation (1,056), and test (1,057) partitions in original-variable and one-hot-encoded/min-max-normalized representations.

Training data are used for causal discovery, causal effect estimation, model optimization and calibration, and SHAP-based ranking. Validation data are used for classification threshold selection. Test data are reserved for predictive performance assessment and intervention evaluation.

## Repository structure

```text
.
├── README.md
├── 1. Datasets/
├── 2. Causal Analysis/
│   ├── code/
│   ├── models/
│   └── results/
├── 3. Predictive Modeling/
│   ├── code/
│   ├── models/
│   └── results/
└── 4. Intervention Evaluation/
    ├── code/
    ├── images/
    ├── models/
    └── results/
```

## Experimental workflow

### 1. Causal analysis

| Notebook | Purpose |
| --- | --- |
| `DAG_NoCurl_Constrained_Sink.ipynb` | Learn a weighted causal DAG with churn constrained to be a sink; compute structural scores. |
| `DAG_NoCurl_SS_Bootstrap.ipynb` | Assess structural score uncertainty and ranking stability through bootstrap DAG reconstruction. |
| `DAG_NoCurl_ATC_CER.ipynb` | Identify adjustment sets and estimate intervention-specific causal effects. |
| `DAG_NoCurl_CES_Uncertainty.ipynb` | Estimate CES uncertainty and ranking stability under a fixed graph and adjustment sets. |

The `results/` directory contains the intervention catalogue, structural and causal effect estimates, and bootstrap results. The final CER uses the reference CES estimates in the CES uncertainty workbook.

### 2. Predictive modeling

| Notebook | Purpose |
| --- | --- |
| `Telco_LGBM_BRF_Optuna_Predictive_Modeling.ipynb` | Optimize LightGBM and BRF using Optuna, calibrate probabilities, select thresholds on validation data, and assess test performance. |
| `Telco_SHAP_Importance.ipynb` | Estimate training-only SHAP importance and construct the predictive ranking. |

Serialized predictive models and Excel results are provided in the corresponding `models/` and `results/` directories.

### 3. Intervention evaluation

| Notebook | Purpose |
| --- | --- |
| `Intervention_Simulation_LGBM_BRF_SR_CER_PR.ipynb` | Simulate cumulative interventions under SR, CER and PR. |
| `Statistical_Evaluation_LGBM_BRF_SR_CER_PR.ipynb` | Perform paired statistical comparisons and bootstrap uncertainty analysis. |
| `Statistical_Analysis_Figures_SR_CER_PR.ipynb` | Generate publication figures from statistical evaluation results. |

Evaluation includes predicted churn probability reduction (ΔP), threshold crossing rate (TR), effectiveness rate (ER), and the number of applied interventions. Statistical comparisons use paired bootstrap intervals, Wilcoxon signed-rank and exact McNemar tests, with Holm correction.

## Software requirements

The notebooks use Python and Jupyter. Principal dependencies include:

- NumPy, pandas, SciPy, openpyxl
- NetworkX, CausalNex, DoWhy, statsmodels
- scikit-learn, imbalanced-learn, LightGBM, Optuna, joblib
- Matplotlib, IPython

Use compatible package versions, particularly when loading serialized models. CausalNex may require a separate compatible Python environment. Exact dependency versions are not pinned in this repository snapshot.

## Running the notebooks

Open the notebooks in JupyterLab and follow the workflow above. Before execution, inspect the input and output path definitions in each notebook and adapt them to your local directory layout. Several notebooks use relative paths or expect files in their working directory rather than the repository's organized subdirectories.

The supplied partitions should be retained to preserve the experimental split. Intermediate intervention catalogues require the actionability assessment and ranking assembly described in the manuscript; the notebooks do not constitute a fully automated end-to-end pipeline.

The ATC/CER notebook additionally references `Recommended Interventions.xlsx`, which is not included in this repository snapshot. Restore this input from the original experiment before rerunning that notebook. Predictive model training generates `experiment_metadata.json` and `split_manifest.csv`, which are required by downstream notebooks but are not included in the supplied archive. Retain these files together with the corresponding trained models. Use the final combined SR/CER/PR ranking workbook as the intervention simulation input.

Existing Excel results and figures can be inspected without retraining the models or rerunning the bootstrap analyses.

## Citation and data provenance

Please cite the accompanying manuscript when using this research code or experimental results. Publication details and DOI will be added when available.

The underlying dataset is the IBM Telco Customer Churn sample dataset: https://github.com/IBM/telco-customer-churn-on-icp4d/blob/master/data/Telco-Customer-Churn.csv

## License

A repository license has not yet been specified. The original dataset and third-party software remain subject to their respective terms and licenses.
