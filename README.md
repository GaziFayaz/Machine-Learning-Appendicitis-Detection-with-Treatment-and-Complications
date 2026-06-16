# Machine Learning Appendicitis Detection with Treatment and Complications

This repository contains notebook-based machine learning work for appendicitis-related prediction tasks. It includes exploratory data analysis, preprocessing, model training, and evaluation using appendicitis datasets stored in CSV files.

## Features

- Exploratory data analysis notebook for reviewing the appendicitis dataset.
- Model notebook for training and evaluating appendicitis prediction workflows.
- Combined target-variable notebook for experiments involving multiple prediction targets.
- Local CSV datasets included for reproducible notebook execution.
- Preprocessing with column transformation and one-hot encoding.
- Train/test splitting and logistic regression modeling.
- Evaluation using ROC AUC, ROC curves, confusion matrix, and classification reports.
- Visual analysis with Matplotlib and Seaborn.

## Tech Stack

- Python, Jupyter Notebook
- pandas, NumPy
- Matplotlib, Seaborn
- scikit-learn: ColumnTransformer, OneHotEncoder, train_test_split, LogisticRegression, ROC AUC, ROC curve, confusion matrix, classification report
- CSV datasets: `appendicities.csv`, `appendicities-cleaned-data.csv`

## Getting Started

Prerequisites:

- Python 3.10 or newer
- Jupyter Notebook or JupyterLab

Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

Install notebook dependencies:

```bash
pip install jupyter pandas numpy matplotlib seaborn scikit-learn
```

Start Jupyter:

```bash
jupyter notebook
```

Open the notebooks in this order for the clearest workflow:

```text
EDA.ipynb
model.ipynb
model-target-vars-combined.ipynb
```

## Environment Variables

No environment variables are required. The notebooks use local CSV files included in this repository.
