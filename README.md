![Network traffic classification banner](assets/banner.svg)

# AI-Powered Network Intrusion Detection

**Machine Learning for Network Traffic Classification**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![XGBoost](https://img.shields.io/badge/XGBoost-2563EB) ![Network security](https://img.shields.io/badge/Network-Security-008C95)

[Dataset](#dataset) · [ML pipeline](#ml-pipeline) · [Results](#experimental-results) · [Getting started](#getting-started)

## Overview

An academic study of supervised multiclass classification of network traffic using TII-SSRC-23. The notebook explores flow-level data, prepares features, and compares Random Forest with XGBoost. It is an offline experiment, not a real-time IDS or a production-ready system.

The project covers data exploration, class imbalance, preprocessing, model evaluation and feature importance. The original notebook outputs and French presentation are preserved as historical evidence.

## Dataset

TII-SSRC-23 was introduced by Dania Herzalla, Willian T. Lunardi and Martin Andreoni Lopez of the Technology Innovation Institute's Secure Systems Research Center in 2023. See the [original paper](https://arxiv.org/abs/2310.10661) and the [TII publication record](https://www.tii.ae/publications/tii-ssrc-23-dataset-typological-exploration-diverse-traffic-patterns-intrusion). The paper links to the [Kaggle dataset](https://www.kaggle.com/datasets/daniaherzalla/tii-ssrc-23), which includes CSV features and packet captures. Consult the dataset page for current access, attribution and reuse conditions; the dataset license could not be independently confirmed here. No dataset is redistributed in this repository.

| Scope | Recorded value |
|---|---:|
| Loaded CSV | 8,656,767 rows, 86 columns |
| Original class distribution | 1,301 benign and 8,655,466 malicious flows |
| Traffic subtypes | 32: 6 benign, 26 malicious |
| After rounding and duplicate removal | 7,252,154 rows |
| Model inputs before / after preprocessing | 77 features / 79 transformed columns |
| Training / test rows | 5,801,723 / 1,450,431 |

These counts describe the CSV loaded in this experiment, not a claim about every distribution of the dataset. The original README estimated the download at around 5 GB; download and extracted sizes may differ. Class proportions above refer to the original loaded CSV, before deduplication.

## ML pipeline

The diagram follows the notebook's executed sequence. The fitted feature transformations use the training partition only.

```mermaid
flowchart LR
    A[CSV flow data] --> B[Drop identifiers and ports]
    B --> C[Round values and remove duplicates]
    C --> D[Remove other labels and encode subtype]
    D --> E[Stratified 80 / 20 split]
    E --> F[Fit imputation, scaling and protocol encoding on train]
    F --> G[Transform train and test]
    G --> H[Train Random Forest and XGBoost]
    H --> I[Predict and evaluate on test]
```

The notebook drops flow ID, IP addresses, ports and timestamp, rounds remaining values to three decimals, then removes duplicate rows while labels are still present. `Traffic Subtype` is the target; `Label` and `Traffic Type` are excluded from model inputs. A stratified split uses `random_state=42`. Numeric features are mean-imputed and standardized; `Protocol` is most-frequent-imputed and one-hot encoded. The transformer is fitted on training data and applied to both partitions. There is no explicit replacement of infinite values; a fresh run may require checking and handling them.

## Models and experimental protocol

- **Random Forest:** 100 estimators, `random_state=42`, `n_jobs=-1`.
- **XGBoost:** 300 estimators, depth 6, learning rate 0.1, subsample and column sample 0.8, `min_child_weight=3`, `reg_alpha=0.1`, `tree_method='hist'`, multiclass soft probabilities, 32 classes and `random_state=42`.

Both models are evaluated against the same held-out random split. The notebook compares them on that test set; using the comparison to choose a model makes the reported test result selection-biased. No separate final validation is recorded.

## Experimental results

Saved notebook outputs report:

| Model | Accuracy | Macro F1 |
|---|---:|---:|
| Random Forest | 99.73% | **93.30%** |
| XGBoost | **99.79%** | 90.18% |

XGBoost has the higher accuracy by 0.06 percentage points; Random Forest has the higher macro F1 among these two models. Accuracy is dominated by common classes, whereas macro F1 gives each subtype equal weight. Rare-class scores are uncertain: for example, the test set contains only 8 GREETH and 14 Mirai UDP examples. The notebook records about 22 minutes for Random Forest; the presentation states about 60 minutes for XGBoost, without a recorded timer in its notebook output. These are historical observations, not portable benchmarks.

![Model comparison and per-class F1](comparaison_modeles.png)

*Historical model comparison and per-class F1. The aggregate chart's vertical axis starts at 85%, which visually magnifies differences.*

## Data visualization and feature importance

![Original dataset balance](camembert_benin_malveillant.png)

*Original loaded data before cleaning: benign flows are a very small minority. The pie chart's rounded count is subject to rounding.*

![Random Forest feature importance](top10_features.png)

*Random Forest impurity-based feature importance in this experiment. TCP flag counts dominate; importance is not causal evidence or proof that ten features alone achieve the reported score.*

The [per-class precision and recall figure](precision_recall.png) and [subtype distribution](subtype_distribution.png) provide additional detail. The historical [learning curve](courbe_apprentissage.png) uses a 100,000-row resample, a different 50-tree forest and accuracy; a warning reports a class with only one sample for three folds. It does not establish generalization or absence of overfitting.

## Limitations and future work

- The split is random at flow level. Related flows from the same capture or scenario can appear on both sides; a capture-, host-, scenario- or time-separated evaluation and external dataset would better test generalization.
- Deduplication before splitting uses the complete labeled dataset. Label encoding also observes all target names before splitting. Input imputation, scaling and one-hot encoding are fitted on train only. Evaluate deduplication and split boundaries carefully in future experiments.
- The target and other label columns are removed from inputs, but traffic characteristics such as TCP flags can closely reflect attack construction or capture conditions. Audit feature provenance and possible shortcuts; this is a risk, not proof of direct target leakage.
- Strong class imbalance and very small minority supports make per-class metrics unstable. Report confusion matrices, support and uncertainty, and use a separate validation set for model selection.
- The original slide deck includes claims of production readiness and generalization that the saved experiment does not establish. It also gives different academic years on its first and last slides. It is retained unmodified as an academic artifact.

## Technology stack

Python, Jupyter, pandas, NumPy, scikit-learn, XGBoost, Matplotlib, seaborn and joblib. The notebook metadata records Python 3.13.5; the full original environment and compatibility of current package releases have not been reproduced. Dependencies are intentionally unpinned.

## Getting started

The saved outputs can be inspected without downloading data or retraining. A full run is resource intensive: the notebook reports 5.5+ GB for the initial DataFrame alone, before copies, transformation and models. On a 16 GB machine, memory exhaustion is possible; allow substantially more memory and disk space than the CSV size, and potentially hours of compute. No full training was rerun for this documentation update.

1. Create and activate a virtual environment, then install dependencies:

   ```powershell
   py -m venv .venv
   .\.venv\Scripts\Activate.ps1
   python -m pip install -r requirements.txt
   ```

2. Obtain the CSV from the linked dataset, subject to its terms. Keep it outside Git. The historical load cell points to `C:\Users\aghar\Downloads\security\csv\data.csv`; change that path locally to your downloaded `data.csv`. Several later save paths also need to be changed to writable local paths.
3. Run `jupyter notebook IDS.ipynb` and review cells in order. The notebook is preserved as recorded, and a clean top-to-bottom run requires local corrections: the first line of the XGBoost prediction cell has unexpected indentation, and later plotting cells refer to `df_original` without defining it. If recreating plots, retain a copy of the original data before modifying `df`, subject to memory limits. The initial `pip install` cell is optional after installing requirements.
4. Model and encoder exports are local outputs and are not included. Avoid loading serialized models from untrusted sources.

Exact reproduction is not guaranteed: source data/version, full environment, hardware and nondeterminism are not fully captured. Fixes made for a rerun should be recorded separately from the historical outputs.

## Repository structure

```text
IDS.ipynb                  Historical notebook and saved outputs
IDS_IA_Presentation.pptx   Original French academic presentation
assets/banner.svg          Portfolio banner
requirements.txt           Unpinned direct dependencies
*.png                      Original experiment figures
```

## Contributors and academic documentation

Aymen Gharbi, Safa Marzouk and Salma Maraoui are credited in the [original presentation](IDS_IA_Presentation.pptx). Its title slide says 2024/2025 and its final slide says 2025/2026; the academic year needs confirmation. Rights to publish the shared presentation should be confirmed with all authors and the relevant institution. The deck was already public and remains unchanged.

## Security and ethical use

Use the dataset and models for authorized research and defensive analysis, respect dataset terms and privacy, and do not treat historical classification scores as evidence of operational detection capability.
