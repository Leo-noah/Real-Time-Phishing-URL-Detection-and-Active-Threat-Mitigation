# Phishing Detection Experiments

These notebooks document historical phishing-detection experiments.

They have not been verified as the training source of the deployed
`FINAL_HARD_RETRAINED_PHISHING_MODEL.pkl`.

## Included notebooks

| Notebook | Experiment | Saved classifier |
|---|---|---|
| URL.ipynb | Weighted XGBoost: hard false-positive weight 4.0, hard false-negative weight 5.0 | retrained_phishing_xgboost_model.pkl |
| URL_test.ipynb | Alternative XGBoost: hard false-positive weight 2.0, hard false-negative weight 2.5 | test.pkl |

`URL_test.ipynb` was originally named `URl test.ipynb`.

These are alternative experiments, not consecutive stages of one pipeline.

## Training differences

### URL.ipynb

- Combines three base datasets.
- Adds previously misclassified examples with higher sample weights.
- Removes missing URLs/labels and deduplicates by URL.
- Uses an 80/20 stratified split with random_state=42.
- Trains an XGBoost classifier with 400 estimators.
- Saves the classifier and domain-list artifact.

### URL_test.ipynb

- Uses a similar weighted-data workflow with different weights.
- Configures up to 1,000 estimators and early stopping.
- Uses the test split as its early-stopping evaluation set.

Because that split influences training, a separate untouched test dataset
is needed for final performance reporting.

Deduplication with keep="last" does not independently resolve contradictory
labels or prove that datasets are free from leakage.

## Inputs referenced by the training cells

```text
balanced_dataset.csv
final_dataset.csv
malicious_phish_binary.csv
new_test_safe_dataset_with_labels.csv
final_test_danger_dataset_with_labels.csv
top-1m.csv
```

Some files are available locally under:

```text
E:\Project\URL ML model
```

Not every referenced filename was found in the inspected folder.
Evaluation cells also reference additional CSV files.

Update paths deliberately. Do not substitute another dataset merely
because its filename is similar.

The notebooks encode legitimate URLs as 0 and phishing URLs as 1.
Verify that each source dataset follows this convention before combining it.

## Running

1. Install the project requirements.
2. Open one notebook.
3. Configure all input and output paths.
4. Read the cells before running them.
5. Run the training experiment separately from historical evaluation cells.
6. Save results under a distinct experiment directory.

Relative paths depend on the notebook kernel's working directory.

Do not run both notebooks expecting them to recreate the deployed model.
Some evaluation cells read files produced by other experiments or runs.

## Historical evaluation limitations

The evaluation cells contain different decision policies, including binary
classification and older scoring thresholds.

They do not reproduce the selected local backend policy:

- SAFE: danger score <=20.
- WARNING: danger score >20 and <80.
- DANGEROUS: danger score >=80.
- The UGC_HOST branch constrains fresh computed scores to 70–79.

Final evaluation should call the selected backend implementation instead
of maintaining a separate copy of its scoring rules.

Report clean-cache classification separately from stateful blocklist and
browser behavior.

Previously misclassified examples used for retraining must not also be
presented as an independent final test set.

## Dataset provenance

Original download URLs, dataset versions, collection dates and licensing
have not been fully recovered.

Record those details before claiming complete reproducibility.
Do not infer a dataset's original provider from its local filename.

## Notebook copies

Saved outputs and execution counts were cleared in the prepared copies.
Code cells were preserved.

No clean-kernel execution or reproduction of the reported final metrics
has been established.
