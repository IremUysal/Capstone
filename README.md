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

### 05_baseline_tfidf_lr.ipynb

Segment-level TF-IDF + Logistic Regression baseline for criterion detection (multi-label) and criterion-based sentiment.
Hyperparameters and thresholds are selected with hotel-grouped 5-fold cross-validation on train; dev is used only for reporting; test is not used.

| Task | Dev macro F1 | Target |
|---|---|---|
| Criterion detection | 0.866 | ≥ 0.70 |
| Criterion-based sentiment (gold criterion) | 0.849 | ≥ 0.75 |

Assumptions pending team confirmation:

- The 137 conflicting (segment, criterion) pairs are dropped (`CONFLICT_RULE = "drop"`).
- A segment with an unmapped opinion whose taxonomy code can lead to a criterion is masked for that criterion, not treated as a negative example.

Criterion labels are weak (rule-based), so high detection scores partly reflect agreement with the rules.

Outputs: `outputs/baseline/`. Model environment: `requirements-model.txt`.

### Running in Google Colab

1. Open the notebook from GitHub (File → Open notebook → GitHub → `IremUysal/capstone`) and run all cells. The first cell clones the repository and installs the model requirements; no token is needed because the repository is public.
2. To push results back from Colab, add Colab secrets `GH_USER` and `GH_TOKEN` (fine-grained token, Contents read/write on this repository), or download `outputs/` and push locally.

Note: the repository is public. Do not commit collected Lara/Booking.com reviews or any personal data here.
