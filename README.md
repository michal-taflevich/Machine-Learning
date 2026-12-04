# Emotion Classification in Text using Naive Bayes

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/michaltap2003-sketch/Machine-Learning/blob/main/Project.ipynb)

A supervised machine learning project that classifies short texts into six emotions:
**joy, sadness, anger, fear, love and surprise**.

## Dataset
[Emotions dataset for NLP](https://www.kaggle.com/) from Kaggle — thousands of labeled text samples, each tagged with one of six emotions.

## Approach
- **Model:** Multinomial Naive Bayes classifier
- **Laplace Smoothing** to handle words that never appear in a given class
- **Log-Likelihood** calculations to avoid numerical underflow when multiplying many small probabilities
- **Feature Engineering:** stop-word filtering and N-grams to capture short phrases, not just single words
- **Model Selection:** Grid Search with 5-Fold Cross-Validation to find the best hyperparameters

## Results
| Metric | Score |
|--------|-------|
| Accuracy | XX% |

## How to Run
1. Click the **Open in Colab** badge above
2. Download the dataset from Kaggle and upload it to the notebook
3. Run all cells (**Runtime → Run all**)

## Tech Stack
Python · Jupyter Notebook · Google Colab

## Team
- Michal T.
- Rom A.
- Shai A.

*Holon Institute of Technology (HIT) — Computer Science*
