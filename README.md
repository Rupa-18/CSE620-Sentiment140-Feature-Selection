# CSE620 Final Project — Sentiment140 Feature Selection

# Overview
This project investigates feature selection for sentiment classification using the Sentiment140 dataset. TF-IDF features are evaluated using a greedy chi-square baseline and a genetic algorithm (GA).

# Dataset
Sentiment140 dataset (Kaggle):
https://www.kaggle.com/datasets/kazanova/sentiment140

The dataset is not included. See `data/README.md` for instructions.

# Methods
- Text cleaning and normalization
- TF-IDF vectorization (5000 features)
- Greedy feature selection (chi-square)
- Genetic Algorithm with tournament selection and mutation
- Logistic Regression classifier

# Results
- Accuracy, F1 score, and runtime comparisons
- Hyperparameter analysis for GA

# How to Run
1. Download dataset from Kaggle
2. Place CSV file in `data/`
3. Install dependencies
4. Run the notebook in `notebooks/`
