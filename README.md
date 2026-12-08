# CENG 463 Take-Home Midterm: Machine Learning Workflow on Bank Marketing and Ames Housing

Author: Tuna HORT, 300104017

This repository contains the code and results of the CENG 463 take-home midterm (Q1-Q5).
Datasets: Bank Marketing (UCI id 222; Q1, Q2, Q4, Q5) and Ames Housing (Q3).

## Folder structure
- `data/` : downloaded datasets (created by `00_download_data`)
- `notebooks/` : one notebook per question
- `results/` : saved tables, predictions, best parameters, environment summary
- `report/` : LaTeX report (`main.tex`), `figures/`, `tables/`
- `requirements.txt` : package versions

## How to reproduce
1. Create and activate a virtual environment, then install packagespython -m venv venv
venv\Scripts\activate
pip install -r requirements.txt

2. Start Jupyter (`jupyter notebook`) and run the notebooks in this order,
   each one from top to bottom:
   `00_download_data` -> `q1_data` -> `q2_data` -> `q3_data` -> `q4_data` -> `q5_data` -> `06_report_assets`
3. Every notebook starts with its own setup cell (loads data, makes the split with seed 42,
   builds the preprocessing pipeline), so run that cell first.

## Settings
- Seed 42 everywhere. Bank Marketing: stratified 60/20/20 split. Ames Housing: random 60/20/20 split.
- 5-fold cross-validation on the training set only; the test set is used once, in Q5.
- Environment: Python 3.14.6, scikit-learn 1.9.1, pandas 3.1.2, numpy 2.5.5.

## LLM usage
Claude (Anthropic) and Gemini (Google) were used for coding help, explanations, and writing
support. Details are in Section 8 of the report.