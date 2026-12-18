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

## Workflow

1. **Data exploration**
   - Examine class imbalance and the information available in structured fields.
   - Inspect repeated postings and account for duplicates when splitting the data.

2. **Preprocessing**
   - Combine the job-description text fields into one text document.
   - Clean HTML artefacts and text formatting.
   - Normalize placeholders for email addresses, phone numbers, and URLs.
   - Preserve stop words because word combinations can carry useful signals.

3. **Feature engineering**
   - Convert job-posting text into TF-IDF features using word n-grams.
   - Create additional metadata indicators, including missing company logo/profile/questions, missing requirements or salary, direct email/phone information, and text-pattern indicators.

4. **Model comparison**
   - Compare metadata-only, TF-IDF-only, and hybrid feature approaches.
   - Evaluate Logistic Regression and Linear Support Vector Classification.
   - Use class weighting and cross-validation to address the minority fraud class.

5. **Evaluation and review workflow**
   - Evaluate on a held-out test set.
   - Review precision, recall, F1-score, PR-AUC, ROC-AUC, and the confusion matrix.
   - Use risk thresholds to route postings to publish, review, or block actions.

## Results

### Cross-validation

| Model / feature set | Mean PR-AUC |
|---|---:|
| Metadata only (Logistic Regression) | 0.232 ± 0.044 |
| TF-IDF only (Logistic Regression) | 0.898 ± 0.026 |
| Hybrid (Logistic Regression) | 0.909 ± 0.025 |
| Hybrid (Linear SVC) | 0.913 ± 0.024 |

The hybrid Linear SVC achieved the highest cross-validation PR-AUC in the comparison. Logistic Regression was retained for the downstream workflow because it provides probability estimates and interpretable coefficients.

### Held-out test set

| Metric | TF-IDF model | Hybrid model |
|---|---:|---:|
| PR-AUC | 0.788 | 0.790 |
| ROC-AUC | 0.960 | 0.972 |

At a 0.5 decision threshold, the hybrid model's fraud-class metrics were:

- **Precision:** 0.794
- **Recall:** 0.647
- **F1-score:** 0.713
- **Confusion matrix:** `[[3299, 29], [61, 112]]` (TN, FP, FN, TP)

The notebook also explores a three-way triage policy. Its reported outcome is that approximately 90% of postings are auto-published, while 82% of fraudulent postings are sent to review or block.

## Key Findings

- Job-posting text contains substantially more predictive information than the metadata indicators alone.
- Combining text and metadata gives a small improvement over TF-IDF alone on the held-out test set.
- Missing company information and direct contact details can provide useful warning signals.
- Because fraud is relatively rare, accuracy alone can hide poor fraud detection; PR-AUC and fraud-class recall are important measures.

## Limitations and Future Improvements

- The dataset represents postings from 2012–2014, so current scam patterns may differ.
- The data is primarily associated with the US and UK.
- The held-out test set contains 173 fraudulent postings, so evaluation metrics have uncertainty.
- TF-IDF does not fully understand meaning or long-range context and is limited in how it represents word order.
- The model should support human moderation rather than act as the only decision-maker.

Possible next steps include retraining regularly with reviewer feedback, monitoring PR-AUC and fraud recall over time, adding signals such as account age and verified domain status, and benchmarking a fine-tuned transformer such as DistilBERT.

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

## References

- Vidros, S., Kolias, C., Kambourakis, G. and Akoglu, L. (2017). “Automatic detection of online recruitment frauds: characteristics, methods, and a public dataset.” *Future Internet*, 9(1), p. 6. https://doi.org/10.3390/fi9010006
- Bansal, S. (2020). *Real / Fake Job Posting Prediction* [dataset]. Kaggle. https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction
- Pedregosa, F. et al. (2011). “Scikit-learn: Machine Learning in Python.” *Journal of Machine Learning Research*, 12, pp. 2825–2830.

## Author

**Nirjar Dipakbhai Baladha**

GitHub: [Nirjxr](https://github.com/Nirjxr)
