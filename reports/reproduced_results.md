# Reproduced baseline results

Using the supplied CSV, the notebook's Random Forest configuration, and `random_state=42`:

| Evaluation | Accuracy | Macro F1 | Balanced accuracy |
|---|---:|---:|---:|
| Stratified random split | 0.9950 | 0.9815 | 0.9667 |
| Patient-group split | 0.9813 | 0.9457 | 0.9407 |

Random split: 80/20, stratified by target.
Patient-group split: GroupShuffleSplit with 20% test groups; test rows = 214.
Patient ID overlap between train and test in group split: 0.

The patient-group split is more conservative when repeated patient records exist. These are single-split results, not cross-validation estimates.

Target counts after trimming whitespace: N=103, P=53, Y=844.
Rows: 1000; columns: 14.
Unique patient identifiers: 961.
Patient identifiers with multiple records: 22.
Patient identifiers associated with multiple target labels: 4.

Do not interpret these metrics as clinical validation. The original dataset page and label-generation process should be verified.
