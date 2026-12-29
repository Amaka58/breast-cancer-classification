# Breast cancer classification: a biomedical Python learning project

An AI-assisted, reproducible learning exercise using a public dataset, exploring logistic regression for distinguishing malignant and benign breast mass samples.

## Contents
- `breast_cancer_analysis.ipynb`: executed notebook with data checks, cross-validation, metrics and figures.
- `evaluation.png`: held-out evaluation chart.
- `requirements.txt`: tested package versions.

## Results
| Metric | Held-out result |
|---|---:|
| Accuracy | 0.965 |
| Sensitivity | 0.929 |
| Specificity | 0.986 |
| Precision (malignant) | 0.975 |
| ROC AUC | 0.996 |
| Baseline accuracy | 0.632 |

![Confusion matrix and ROC curve](evaluation.png)

## Run
Open the notebook in Google Colab or Jupyter and run all cells in order. For a local environment, install packages with `python -m pip install -r requirements.txt`.

## Data and limitations
[Wisconsin Diagnostic Breast Cancer dataset](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic), loaded through scikit-learn. No private clinical data is used. This benchmark exercise is not clinically validated. It is not intended for individual medical decision-making.

## AI assistance and learning status
The initial code and explanations were generated with AI assistance and executed to check reproducibility. This is a practice project for learning Python, not evidence of prior independent Python employment. Review and modify the notebook before representing your own contributions.
