\# NovaPay Fraud Detection



\## 1. Project Overview



NovaPay is a cross-border digital money transfer platform. Fraud is rare but costly.

The goal of this project is to build a machine learning system that assigns a fraud risk

score to each transaction and provides clear explanations so Fraud Operations and Compliance

teams can make better decisions.



Key objectives:

\- Improve fraud detection performance compared to the existing rules-based process.

\- Reduce manual review workload while keeping false positives manageable.

\- Provide transparent, regulator-friendly explanations (via SHAP).

\- Deploy the model as an API for real-time scoring.



---



\## 2. Data



We use two main datasets:



\- `data/raw/nova\\\_pay\\\_transactions.csv` – main transactional dataset.

\- `data/raw/nova\\\_pay\\\_fraud\\\_boost.csv` – booster dataset to increase the representation of fraud cases.



After loading and merging, intermediate and cleaned files are saved as:

\- `data/interim/nova\\\_pay\\\_merged.csv` – merged main + booster.

\- `data/processed/nova\\\_pay\\\_clean.csv` – cleaned dataset ready for feature engineering.

\- `data/processed/nova\\\_pay\\\_features.csv` – final feature set for modelling.



---



\## 3. Project Structure



\- `notebooks/` – step-by-step workflow notebooks (data, EDA, models, explainability, deployment).

\- `src/` – reusable Python scripts for data processing, feature engineering, model training and prediction.

\- `models/` – saved model artifacts.

\- `api/` – FastAPI application for serving the model.

\- `reports/` – analysis summaries, figures and final report.



---



\## 4. ML Workflow



1\. Data loading \& merging

2\. Data cleaning \& quality checks

3\. Exploratory data analysis (EDA) \& feature engineering

4\. Baseline models

5\. Advanced models (e.g. XGBoost) with imbalance handling

6\. Model explainability (SHAP)

7\. API deployment (FastAPI)

8\. Monitoring \& model maintenance



---



\## 5. How to Run (local)



```bash

\\# create and activate your environment (example)

conda create -n fraud\\\_detection python=3.10

conda activate fraud\\\_detection



\\# install dependencies

pip install -r requirements.txt



\\# open notebooks

jupyter lab




