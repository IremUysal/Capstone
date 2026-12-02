# Personalized Hotel Recommendation System

## 1. Project Overview

This capstone project aims to develop a personalized hotel recommendation system for Lara, Antalya, by combining aspect-based sentiment analysis (ABSA) and Fuzzy TOPSIS.

The system will analyze hotel reviews, evaluate hotels according to seven criteria, and generate personalized recommendations based on user preferences.

## 2. Evaluation Criteria

1. Cleanliness
2. Room Comfort
3. Location and Transportation
4. Price-Performance Ratio
5. Food Quality and Variety
6. Staff and Service Quality
7. Sea Quality and Beach Attractiveness

## 3. Technologies

### Data Processing

- Python 3.13.3
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- OpenPyXL
- Apify Client
- Python-dotenv

### Planned Model Development

- Scikit-learn
- TF-IDF
- Logistic Regression
- PyTorch
- Hugging Face Transformers
- BERT

### Planned Application Development

- FastAPI
- React
- SQLite

## 4. Datasets

### HAMOS Dataset

HAMOS is used as the source dataset for aspect-based sentiment analysis model development.

The preprocessing pipeline filters English-language opinions and maps the original taxonomy to the seven project-specific criteria.

The original hotel-level train, development, and test separation is preserved.

### Antalya Hotel Reviews

The target dataset will contain English-language hotel reviews from Lara, Antalya.

| Parameter | Target |
|---|---|
| Number of hotels | 20 |
| Total reviews | 4,000 |
| Target reviews per hotel | 200 |
| Minimum reviews per hotel | 100 |
| Start date | January 1, 2024 |
| Language | English |
| Fallback hotel count | 10–15 |

Live data collection is currently disabled pending verification of data access permissions.

## 5. Notebook Structure

### 01_dataset_exploration.ipynb

Explores the HAMOS dataset, including its structure, taxonomy, language distribution, sentiment distribution, and data splits.

### 02_data_preprocessing.ipynb

Combines the original dataset records, filters English-language opinions, and performs data quality checks.

Output:

`data/processed/hamos_english_opinions.csv`

### 03_antalya_data_collection.ipynb

Prepares the target data collection configuration, secure API integration, review standardization, and data validation functions.

The pipeline has been tested using synthetic data.

Output:

`data/processed/antalya_reviews_sample.csv`

### 04_criterion_mapping.ipynb

Maps HAMOS taxonomy categories to the seven project-specific criteria using rule-based and keyword-based methods.

Includes AI-assisted preliminary mapping validation and preparation of mapped training and development data.

Outputs:

- `data/processed/mapping_validation_sample.csv`
- `data/processed/hamos_mapped_opinions.csv`

The reviewed validation file is maintained separately:

- `data/processed/mapping_validation_reviewed.csv`

## 6. Installation

Create a Python virtual environment:

`python3 -m venv .venv`

Activate the environment on macOS or Linux:

`source .venv/bin/activate`

Install the required packages:

`python -m pip install -r requirements.txt`

Verify the installation:

`python -m pip check`

Select the virtual environment as the notebook kernel in VS Code.

The current data processing environment uses Python 3.13.3. Model development dependencies and Python compatibility will be evaluated separately.

## 7. Execution Order

For HAMOS data preparation:

1. Place the original HAMOS dataset under `data/raw/HAMOS/`.
2. Run `01_dataset_exploration.ipynb`.
3. Run `02_data_preprocessing.ipynb`.
4. Run `04_criterion_mapping.ipynb`.

The reviewed mapping validation CSV must be available before running the final mapping and export cells.

The Antalya data collection notebook can be executed separately using synthetic data without an API token.

## 8. Environment Variables

The Apify API token must be stored in a local `.env` file.

API tokens and personal credentials must not be committed to version control or shared with team members.

An `.env.example` file will provide the required environment variable structure.

## 9. Sentiment Scoring

The following numerical sentiment representation is used:

| Sentiment | Score |
|---|---|
| Negative | 0.0 |
| Neutral | 0.5 |
| Positive | 1.0 |

These scores will support hotel-level criterion aggregation and subsequent multi-criteria decision-making.

## 10. Model Development Handoff

The mapped HAMOS dataset is intended for preliminary model development.

Important considerations:

- Preserve the original hotel-level data splits.
- Do not use the test split for model tuning.
- Do not use annotated aspect or opinion terms as model inputs if they will be unavailable during inference.
- Treat rule-based criterion labels as weak labels.
- Resolve conflicting sentiment labels before training.
- Do not automatically interpret unmapped criteria as negative examples.
- Evaluate the final model using independently annotated data.

AI-assisted mapping validation does not constitute independent human validation or final model performance evaluation.

## 11. Current Project Status

- Dataset exploration: Completed
- English-language preprocessing: Completed
- Preliminary criterion mapping: Implemented
- AI-assisted mapping validation: Completed
- Mapped dataset export: Pending final verification
- Antalya data collection pipeline: Tested with synthetic data
- Real hotel review collection: Pending permission verification
- NLP model training: Planned
- Fuzzy TOPSIS integration: Planned
- Web application development: Planned

## 12. Data Privacy and Ethical Considerations

The project will use hotel review data only in accordance with applicable dataset licenses, platform terms, and data protection requirements.

Personal information and API credentials must not be included in shared project files.

## 13. Contributors

Interdisciplinary Capstone Project Team

- Computer Engineering: Data processing, NLP model development, and application development.
- Industrial Engineering: Multi-criteria decision-making, Fuzzy TOPSIS, and recommendation evaluation.
## 14. Model Development

See `docs/MODEL_BASELINE.md` for method, assumptions, Colab setup and limitations.

| Dev macro F1 | TF-IDF + LR (v1.1) | RoBERTa-base | Target |
|---|---|---|---|
| Criterion detection | 0.862 | 0.867 | ≥ 0.70 |
| Sentiment, gold criterion | 0.851 | 0.875 | ≥ 0.75 |
| Sentiment, end-to-end | 0.732 | 0.757 | – |

RoBERTa results: Colab T4, seed 42, epoch 3 selected on internal validation (`outputs/bert/`; executed notebook: `outputs/bert/06_bert_colab_run_2026-12-02.ipynb`). Sea/Beach sentiment (0.568) is unreliable: dev has only 5 negative and 1 neutral Sea/Beach example.

Note: this repository is public. Do not commit collected Lara/Booking.com reviews or any personal data here.

### 06_bert.ipynb (transformer model)

Fine-tunes `roberta-base` (or `bert-base-uncased`) with one shared encoder, a 7-way detection head and a 7 × 3 sentiment head.
Same labels, split and metrics as notebook 05, including the end-to-end score. Epochs and thresholds are selected on 10 % of the train hotels; dev is used once.
Run in Colab with a T4 GPU (Runtime → Change runtime type), about 10–15 minutes. Results go to `outputs/bert/`, including `comparison_with_baseline.csv`.
Do not commit model weights. In Colab the last cell saves the model to `MyDrive/capstone_models/roberta_v1/` (needed by notebook 07).

### 07_score_reviews.ipynb (hotel × criterion table for Fuzzy TOPSIS)

Reads reviews in the Antalya schema, keeps English reviews, splits them into sentences, scores them with the saved RoBERTa model
(from Google Drive) and aggregates per review, then per hotel and criterion. Output `outputs/scoring/hotel_criterion_scores.csv`
(+ `.xlsx` with long table, `mean_matrix` and `n_matrix` sheets): counts of positive / neutral / negative reviews, `n_reviews`,
`mean_score` (0–1), `std_score` (empty when n < 2), `mean_1to5`. Cells without mentions are empty, never 0.
Default input (`SOURCE = "kaggle_hotels_com"`): the Kaggle dataset "Antalya 2026: Early Booking & Sentiment" (mehtapkorkmaz, CC BY-NC-SA 4.0),
filtered to Lara/Kundu hotels (name or coordinates) with ≥ 10 usable reviews. Non-English reviews are machine-translated to English with NLLB-200 (600M) when `TRANSLATE = True` (default on GPU); the table records `n_translated` per cell and the notebook compares scores with and without translated reviews. Its reviews were scraped from tr.hotels.com by the
dataset author, so use it only for non-commercial academic work, cite it, mention the provenance in the report, and never commit
the review files (`data/external/` is git-ignored). `SOURCE = "sample"` runs the synthetic format check instead.
