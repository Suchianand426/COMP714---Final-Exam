# Fraud Detection Under Temporal Drift and Age Fairness (BAF Dataset)

COMP714 Machine Learning, final project. Author: Suchitra Anand Gunisetty.

This repository trains and evaluates fraud classifiers on the Base variant of the Bank Account Fraud (BAF) dataset (Jesus et al., 2022), using a time-ordered split (train on months 0 to 5, test on months 6 and 7), recall at a 5% false positive rate as the main metric, and an audit of false positive rates for applicants under 50 and aged 50 or older.

## Files

| File | Contents |
|---|---|
| `BAF_EDA.ipynb` | Midterm exploratory data analysis |
| `BAF_Final_Project.ipynb` | Final project: EDA summary, model building, evaluation, fairness audit |
| `BAF_Final_Project.pdf` | Printout of the executed final notebook |
| `requirements.txt` | Python packages used |

## How to run

Open `BAF_Final_Project.ipynb` in Google Colab and choose *Runtime > Run all*. The notebook downloads the data from Kaggle with `kagglehub` (no account needed). If the download fails, download `Base.csv` from the Kaggle page of the dataset (sgpjesus/bank-account-fraud-dataset-neurips-2022) and upload it next to the notebook. The data file is not stored in this repository because of its size.

## Reference

Jesus, S., Pombal, J., Alves, D., Cruz, A., Saleiro, P., Ribeiro, R. P., Gama, J., & Bizarro, P. (2022). Turning the tables: Biased, imbalanced, dynamic tabular datasets for ML evaluation. *Advances in Neural Information Processing Systems, 35*.
