# Model Development – Baseline (TF-IDF + Logistic Regression)

Notebook: `notebooks/05_baseline_tfidf_lr.ipynb`
Environment: `requirements-model.txt` (Python 3.11–3.13; scikit-learn, scipy, pandas, numpy, matplotlib)
Outputs: `outputs/baseline/`

## Setup

- The notebook reads `../data/processed/hamos_mapped_opinions.csv` and `../data/processed/hamos_english_opinions.csv` (read-only) and writes to `../outputs/baseline/`.
- Local: `python -m venv .venv-model && source .venv-model/bin/activate && pip install -r requirements-model.txt`, then run all cells (~7 min on CPU).
- Colab: set `REPO` in the first cell (default `IremUysal/Capstone`; for a private repo add a Colab secret `GH_TOKEN`, classic token with `repo` scope), open the notebook from GitHub and run all cells. The first cell clones the repository and asks for the two CSVs if `data/processed` is not in the repository. Nothing is pip-installed in Colab: the preinstalled packages are enough, and installing pinned versions caused conflicts with `google-colab` and `numba`. `requirements-model.txt` uses version ranges for local setups.

## Method

- Segment-level models; input is `segment_text` only (`aspect_term` / `opinion_term` are not used).
- Criterion detection: one binary Logistic Regression per criterion (multi-label), word 1–2-gram + char 2–5-gram TF-IDF, balanced class weights.
- Criterion-based sentiment: one shared model with text features, criterion one-hot and text × criterion interactions.
- The code → criterion links used for masking are built from **train only**, so dev does not leak into label construction.
- `C` and decision thresholds are selected with hotel-grouped 5-fold cross-validation on train. Dev is used only for reporting. The HAMOS test split is not used.

## Dev results (v1.1, run with Colab package versions)

| Task | Dev macro F1 | Target |
|---|---|---|
| Criterion detection | 0.862 | ≥ 0.70 |
| Criterion-based sentiment, gold criterion given | 0.851 | ≥ 0.75 |
| Sentiment, end-to-end (detection + sentiment) | 0.732 | – |

End-to-end: for every unmasked dev (segment, criterion) cell the gold label is `none` or a sentiment and the prediction is `none` (not detected) or a sentiment; macro F1 is averaged over negative / neutral / positive. Most of the drop comes from false detections (139 `none` cells predicted positive), partly caused by weak criterion labels. See `end_to_end_dev_metrics_by_criterion.csv` and `end_to_end_confusion_dev.csv`.

v1 → v1.1: code → criterion links from train only (SER_OPERATION is now a safe "not mentioned" code; EXP_OVERALL no longer masks Sea/Beach), Colab dependency fix, end-to-end evaluation added. v1 dev scores were 0.866 / 0.849.

## Assumptions (confirmed by Ilgın, 2026-12-02)

- The 137 conflicting (segment, criterion) pairs are dropped for now (`CONFLICT_RULE = "drop"`). List: `outputs/baseline/conflicting_pairs.csv`.
- A segment with an unmapped opinion whose taxonomy code can lead to a criterion is masked for that criterion, not treated as a negative example. Only codes with no link to any criterion (AM_POOL, AM_WIFI, LOY_*, BRA_*, …) count as "not mentioned".

## Limitations

- Criterion labels are weak (rule-based), so high detection scores partly reflect agreement with the mapping rules. Final evaluation needs independently labelled Lara data.
- Location and Sea/Beach sentiment scores are unstable: dev has only 5–7 negative/neutral examples for these criteria.
- `dev_hotel_criterion_scores_demo.csv` only demonstrates the hotel × criterion export format for Fuzzy TOPSIS (HAMOS dev hotels, not Lara).

## Data

`data/processed/*.csv` is not in the repository yet; it will be added to the private repository after the HAMOS license check.
