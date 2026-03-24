# SentinelNet — Network Intrusion Detection System

**Binary classification IDS** (Benign vs Attack) using the **CIC-IDS-2017** dataset
Modern, production-like ML pipeline with API backend & frontend demo

[![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)](https://www.python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-green?logo=fastapi)](https://fastapi.tiangolo.com)
[![XGBoost](https://img.shields.io/badge/XGBoost-2.0+-orange)](https://xgboost.readthedocs.io)
[![Railway](https://img.shields.io/badge/Deployed%20on-Railway-purple?logo=railway)](https://railway.app)
[![Vercel](https://img.shields.io/badge/Frontend%20on-Vercel-black?logo=vercel)](https://vercel.com)
[![Kaggle](https://img.shields.io/badge/Notebook-Kaggle-20BEFF?logo=kaggle)](https://kaggle.com)

</div>

SentinelNet is an end-to-end AI-powered Network Intrusion Detection System (NIDS) built to classify real-world network traffic as **Benign** or **Attack** in real time. It was developed entirely on **Kaggle** using the publicly available **CIC-IDS-2017** dataset from the Canadian Institute for Cybersecurity, which contains ~2 million labelled network flow records across 8 attack categories including DoS, DDoS, Port Scan, Brute Force, Bot, Web Attacks, and Infiltration.

The project covers the complete ML pipeline — data ingestion, memory optimization, cleaning, feature selection, SMOTE balancing, training of multiple classifiers, hyperparameter tuning, unsupervised anomaly detection, and real-time alert generation. The best model (XGBoost) was then exported and used to deploy on streamlit.

### ✨ Key Features

- Trained on **~1.9M cleaned CIC-IDS-2017 flows** across 8 CSV files
- **99.66% Accuracy** | **99.78% Recall (attacks)** | very low false negatives — critical for IDS
- Memory-optimized loading: `float64→float32`, `int64→int32`, `MAX_ROWS` cap, `gc.collect()` after each file
- Feature selection via **ANOVA F-test → top 30 features** using `SelectKBest`
- **SMOTE** oversampling applied on training set only to fix 83%/17% class imbalance
- **Isolation Forest** for unsupervised anomaly detection (trained on benign-only traffic)
- **Hybrid ensemble**: XGBoost + Isolation Forest combined via `logical_or` for maximum recall
- **FastAPI** inference API with `/predict` endpoint and Swagger docs (production-ready)
- Simple **Next.js** frontend demo for manual flow input and live prediction
- Deployed: **Streamlit**
- Real-time **alert logging** to `alerts.log` with timestamp, probability, and flow details

---

## Technologies Used

| Category | Tools / Libraries |
|---|---|
| **Language** | Python 3.10+ |
| **ML / Data** | scikit-learn, XGBoost, imbalanced-learn (SMOTE), pandas, numpy |
| **Visualization** | matplotlib, seaborn |
| **Feature Selection** | `SelectKBest` (ANOVA F-classif) |
| **Anomaly Detection** | `IsolationForest` |
| **Hyperparameter Tuning** | `RandomizedSearchCV` |
| **Artifact Storage** | joblib, JSON |
| **Deployment** | Streamlit |
| **Platform** | Kaggle Notebooks (T4 GPU, 30GB RAM) |
| **Dataset** | CIC-IDS-2017 (Canadian Institute for Cybersecurity) |


## Project Structure

```
sentinelnet-ids/
├── notebooks/                     
│   └── sentinelnet-final.ipynb     
├── models/                        
│   ├── xgboost_model.pkl          
│   ├── standard_scaler.pkl         
│   ├── selected_features.json     
│   └── isolation_forest.pkl        
├── data/
│   └── sample_flows.csv           
├── README.md
└── .gitignore
```

## Results Summary

### Supervised Models

| Model | Accuracy | Precision (Attack) | Recall (Attack) | F1 (Attack) | Train Time |
|---|---|---|---|---|---|
| **XGBoost (best)**  | **99.66%** | 97.49% | **99.78%** | **98.62%** | ~23s |
| Random Forest | 99.52% | 96.81% | 99.41% | 98.10% | ~45s |
| Decision Tree | 99.12% | 95.60% | 98.90% | 97.22% | ~12s |
| Logistic Regression | 97.10% | 93.20% | 96.80% | 94.97% | ~8s |
| LinearSVC | 96.80% | 92.40% | 96.10% | 94.21% | ~15s |

### Unsupervised (Isolation Forest)

| Model | Recall (Attack) | Train Time | Notes |
|---|---|---|---|
| Isolation Forest | 35.3% | ~14s | Trained on benign-only; no labels used |

> **Why Recall matters most for IDS:** A missed attack (false negative) is far more costly than a false alarm. XGBoost achieves **99.78% attack recall**, meaning it catches nearly all intrusions with very few misses.

### Hyperparameter Tuning (XGBoost)

Tuning was performed using `RandomizedSearchCV` with 25 iterations, 3-fold CV, F1 scoring, on 40% of the SMOTE-balanced training set for speed.

**Best parameters found:**

| Parameter | Value |
|---|---|
| `n_estimators` | 300 |
| `max_depth` | 8 |
| `learning_rate` | 0.1 |
| `subsample` | 0.9 |
| `colsample_bytree` | 0.8 |
| Best CV F1 | **0.9994** |



## Roles and Responsibilities

As the sole developer of this project, I was responsible for the complete end-to-end pipeline:

- **Data Engineering** — Loaded and concatenated 8 CICIDS2017 CSV files on Kaggle; implemented `reduce_mem_usage()` for dtype downcasting; applied `MAX_ROWS` cap and `gc.collect()` for memory safety
- **Data Cleaning** — Handled infinite values, NaN imputation (median for rate columns), duplicate removal, label encoding
- **Feature Engineering** — Applied `SelectKBest` (ANOVA F-test, k=30); built new ratio features (`Fwd_Bwd_Ratio`, `Bytes_Ratio`, `Avg_Fwd_IAT`)
- **Imbalance Handling** — Analyzed 83%/17% class split; applied SMOTE on training data only; used `class_weight='balanced'` across all sklearn models
- **Model Training** — Trained 5 supervised classifiers (DT, RF, LinearSVC, LR, XGBoost) and evaluated with classification reports, confusion matrices, ROC-AUC
- **Anomaly Detection** — Implemented Isolation Forest on benign-only traffic; built hybrid XGBoost + IsoForest ensemble using `logical_or`
- **Hyperparameter Tuning** — Ran `RandomizedSearchCV` (25 iter, 3-fold, F1) on XGBoost with 8-parameter grid
- **Alert System** — Built `generate_alert()` function for real-time intrusion logging with timestamps and probability scores
- **Artifact Management** — Saved all model artifacts (`best_xgboost_tuned.pkl`, `standard_scaler.pkl`, `selected_features.json`, `isolation_forest.pkl`)
- **Backend Deployment** — Built FastAPI `/predict` endpoint; deployed on Railway
- **Frontend Deployment** — Built Next.js demo UI; deployed on Vercel


## Local Development
- Clone Repository
    bash
    ```
    git clone https://github.com/lp-0406/Network_Intrusion_Detection_System.git
    cd Network_Intrusion_Detection_System
    ```
- create virtual environment
  bash
  ```
  python -m venv .venv
  .venv\Scripts\activate
  ```
- install dependencies
        bash
        ```
        pip install -r requirements.txt
        ```      
- run application
  bash
  ```
  streamlit run app.py
  ```
