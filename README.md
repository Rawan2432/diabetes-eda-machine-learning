# Diabetes EDA and Machine Learning

A course project exploring a diabetes dataset and training a multiclass Random Forest classifier using Python and scikit-learn.

> **Educational use only.** This project is not a medical device and must not be used to diagnose, screen, or make treatment decisions.

## Project overview

The notebook covers:
- Dataset inspection and data-quality checks
- Cleaning whitespace in categorical values
- Exploratory data analysis and visualizations
- Class imbalance analysis
- Creatinine outlier inspection using the IQR rule
- Random Forest multiclass classification
- Evaluation with accuracy, macro F1, and balanced accuracy
- Comparison of stratified random and patient-group splits
- HbA1c feature-ablation experiment
- Feature-importance interpretation

## Dataset

The supplied CSV contains **1,000 rows and 14 columns**. The target column is `CLASS`, with labels `N`, `P`, and `Y`.

The file supplied for this project is stored locally at:

`data/Dataset_of_Diabetes_.csv`

The exact original Kaggle page and redistribution license have not yet been independently confirmed. Before publishing the CSV in a public repository, locate the original Kaggle dataset page, cite the uploader/source, and check its license. The `.gitignore` excludes CSV files from Git by default.

### Target distribution in the supplied file

| Class | Meaning in this project | Records |
|---|---|---:|
| N | Normal | 103 |
| P | Pre-diabetic | 53 |
| Y | Diabetic | 844 |

These class descriptions should be checked against the original dataset documentation before being treated as authoritative.


## Repository structure

```text
diabetes-eda-machine-learning/
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
├── data/
│   ├── Dataset_of_Diabetes_.csv   # local copy; excluded from Git by default
│   └── README.md
├── notebooks/
│   └── diabetes_eda_ml.ipynb
└── reports/
    └── model_comparison.csv       # generated when the notebook is run
```

## Run locally

1. Install Python 3.10 or newer.
2. Create and activate a virtual environment.
3. Install the dependencies:

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
```

4. Open the notebook:

```bash
jupyter notebook notebooks/diabetes_eda_ml.ipynb
```

5. Run all cells from top to bottom.

## Reproduced results (single split)

The notebook was executed on the supplied CSV. With `random_state=42`:

| Evaluation | Accuracy | Macro F1 | Balanced accuracy |
|---|---:|---:|---:|
| Stratified random split | 0.9950 | 0.9815 | 0.9667 |
| Patient-group split | 0.9813 | 0.9457 | 0.9407 |
| Patient-group split without HbA1c | 0.9439 | 0.7917 | 0.7716 |

These are single-split educational results, not cross-validation estimates or clinical validation. The group split contains 214 test rows and zero patient-ID overlap between train and test. The dataset contains 961 unique patient identifiers; four identifiers are associated with more than one target label.

## Modeling approach

The notebook uses a scikit-learn `Pipeline` with:
- One-hot encoding for `Gender`
- A Random Forest classifier with 200 trees
- `class_weight="balanced"`
- A fixed random seed (`42`) for reproducibility

`ID` and `No_Pation` are not used as predictive features. `No_Pation` is used only as the grouping key in the patient-group split.

Two evaluation strategies are compared:
- **Stratified random split:** records are split at row level.
- **Patient-group split:** records with the same patient identifier are kept together.

The patient-group split is important because repeated records from one patient can otherwise appear in both training and test sets.

## Evaluation metrics

- **Accuracy:** overall proportion of correct predictions.
- **Macro F1:** F1 score calculated separately for each class and averaged equally.
- **Balanced accuracy:** average recall across classes.

Accuracy alone can be misleading because the target classes are imbalanced.

## Important limitations

- A small number of patient IDs have more than one target label.
- The dataset's label-generation process and exact provenance still need confirmation from its original Kaggle page.
- A single train/test split is not a complete validation study.
- The dataset may not generalize to other populations or clinical settings.
- Feature importance does not establish causation.
- Results are educational and are not evidence of clinical performance.

## Future improvements

- Confirm and cite the original Kaggle dataset page and license.
- Add repeated GroupKFold / StratifiedGroupKFold validation where appropriate.
- Investigate patient IDs associated with multiple labels.
- Compare Random Forest with simpler baseline models.
- Add calibration and per-class error analysis.
- Document the dataset's clinical definitions and label-generation rules.

## Author

**Rawan Alaa**  
Computer Science student | Aspiring Data/BI Analyst | AI & Data interest

GitHub: [@Rawan2432](https://github.com/Rawan2432)

## License

Code in this repository is released under the [MIT License](LICENSE).

Dataset: subject to the original dataset provider's license and terms. Do not assume the code license also applies to the data.
