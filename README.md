# Fake Job Posting Detection for an Online Recruitment Platform

An end-to-end Natural Language Processing (NLP) and machine-learning project that identifies potentially fraudulent job advertisements. The project is framed around **HireHub**, an online recruitment platform, where automated risk scoring can help reduce manual moderation and protect job seekers.

## Project Overview

Fake job advertisements can be used to collect personal information, request payments for training or visa processing, or involve candidates in other scams. Reviewing every submission manually does not scale well.

This project treats fake-job detection as a **binary classification** problem. It combines the text of a job advertisement with structured red-flag metadata and estimates the probability that a posting is fraudulent.

## Dataset

The project uses the public **Employment Scam Aegean Dataset (EMSCAD)**, distributed through Kaggle:

- **Dataset:** [Real or Fake Job Posting Prediction – Kaggle](https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction)
- **Original research:** Vidros et al. (2017), *Automatic detection of online recruitment frauds: characteristics, methods, and a public dataset*.
- The notebook describes 17,880 job postings, including 866 postings annotated as fraudulent.

The dataset is highly imbalanced: fraudulent postings represent a small minority. For that reason, the project emphasizes Precision-Recall AUC (PR-AUC), rather than relying on accuracy alone.

## Technologies

The notebook uses Python and the Scikit-learn machine-learning workflow, including text vectorization, classification, cross-validation, and evaluation metrics.

Main libraries visible in the notebook include:
- Python
- pandas
- NumPy
- scikit-learn
- Regular expressions (`re`)

## Getting Started

1. Clone this repository:

   ```bash
   git clone https://github.com/Nirjxr/Fake-Job-Posting-Detection.git
   cd Fake-Job-Posting-Detection
   ```

2. Install the libraries used by the notebook:

   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn
   ```

3. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction).

4. Place the CSV file in the location expected by the notebook, or update the dataset path in the notebook.

5. Open and run the notebook in Jupyter Notebook or JupyterLab.

> **Note:** The repository should include the notebook and any project documentation. The dataset may need to be downloaded separately from Kaggle.


GitHub: [Nirjxr](https://github.com/Nirjxr)
