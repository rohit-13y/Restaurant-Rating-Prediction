# 🍽️ Restaurant Rating Prediction – Machine Learning Project

## 📌 Project Overview

This project focuses on predicting restaurant ratings using Machine Learning classification algorithms as part of a Kaggle competition.

The objective is to analyze restaurant-related data, perform data preprocessing, explore important patterns, train multiple classification models, and identify a suitable model for predicting restaurant ratings.

## 🎯 Objectives

- Perform data cleaning and preprocessing.
- Handle missing values and duplicate records.
- Conduct Exploratory Data Analysis (EDA).
- Analyze numerical and categorical features.
- Build and evaluate multiple Machine Learning models.
- Perform hyperparameter tuning.
- Compare model performance using evaluation metrics.
- Generate predictions and prepare a Kaggle submission.

## 🛠️ Technologies & Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- Kaggle

## 📊 Project Workflow

1. **Data Collection:** Load training, testing, and sample submission datasets.
2. **Data Exploration:** Examine dataset structure, descriptive statistics, and feature distributions.
3. **Data Cleaning:** Handle missing values, duplicate records, and inconsistent data formats.
4. **Feature Engineering:** Identify numerical, categorical, and text features.
5. **Data Preprocessing:** Apply median imputation, standard scaling, one-hot encoding, and TF-IDF vectorization.
6. **Model Building:** Train multiple classification algorithms.
7. **Model Evaluation:** Compare accuracy and weighted F1-score.
8. **Hyperparameter Tuning:** Optimize selected models using RandomizedSearchCV.
9. **Prediction:** Train the selected model on the complete training dataset.
10. **Kaggle Submission:** Generate and validate the final submission.csv file.

## 🤖 Machine Learning Models

The project explores the following classification algorithms:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. Extra Trees Classifier
5. Linear Support Vector Classifier (Linear SVC)
6. SGD Classifier
7. Ridge Classifier
8. K-Nearest Neighbors (KNN)
9. AdaBoost Classifier (Hyperparameter Tuned)

Additional hyperparameter tuning is performed for Linear SVC.

## 📈 Evaluation Metrics

- Accuracy Score
- Weighted F1-Score
- Classification Report

## 📂 Repository Structure

```text
Restaurant-Rating-Prediction/
│
├── mlp-project3-sept-notebook.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## ⚙️ Installation & Usage

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/Restaurant-Rating-Prediction.git
```

Navigate to the project directory:

```bash
cd Restaurant-Rating-Prediction
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Open the notebook:

```bash
jupyter notebook
```

**Dataset:** Download the competition datasets from Kaggle and configure the dataset path in the notebook before execution.

## 🏆 Competition

Platform: Kaggle

Competition: MLP September 2026 – Project 3

Problem Type: Multi-class Classification

Target Variable: `rating`

## 👨‍💻 Author

Machine Learning & Data Science Enthusiast

Interested in Machine Learning, Data Analytics, Artificial Intelligence, and Quantitative Research.

---

⭐ If you find this project interesting, feel free to star the repository!
