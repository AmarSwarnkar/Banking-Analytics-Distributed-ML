# Financial Forecasting Frontier: Banking Analytics & Distributed Machine Learning

An end-to-end banking analytics and machine learning project using Apache Spark and PySpark. The project explores customer demographics, financial behaviour, marketing campaign effectiveness, and predictive modelling to identify customers likely to subscribe to term deposits.

## Project Overview

This project demonstrates how distributed data processing and machine learning can be applied to banking analytics.

Using the Bank Marketing dataset (`bank.csv`), the notebook explores customer characteristics, identifies patterns in marketing campaign outcomes, performs statistical analysis, and develops predictive classification models.

The primary objective is to predict whether a banking customer will subscribe to a term deposit based on demographic information, account balance, loan status, and previous marketing interactions.

The project uses Apache Spark and PySpark MLlib to demonstrate scalable data processing, feature engineering, machine learning, and model evaluation.

## Workflow

- **Data Collection & Exploration:** Load and inspect the banking dataset, understand its structure, and examine numerical and categorical variables.
- **Data Quality Assessment:** Identify missing values, duplicate records, inconsistent entries, and potential data quality issues.
- **Exploratory Data Analysis:** Investigate customer demographics, account balances, loan distribution, marketing campaign performance, and term deposit subscription patterns.
- **Data Visualization:** Develop 15 analytical visualizations using univariate, bivariate, and multivariate analysis.
- **Statistical Hypothesis Testing:** Formulate and test statistical hypotheses to validate relationships between banking variables.
- **Feature Engineering:** Prepare numerical and categorical features for machine learning.
- **Data Preprocessing:** Apply categorical encoding, feature selection, scaling, and dimensionality reduction using Principal Component Analysis (PCA).
- **Distributed Machine Learning:** Develop and evaluate multiple classification models using PySpark MLlib.
- **Hyperparameter Optimization:** Apply Grid Search with 3-Fold Cross-Validation to optimize model parameters.
- **Model Evaluation:** Compare classification performance using Accuracy, Precision, Recall, F1-score, ROC-AUC, and PR-AUC.
- **Model Persistence:** Save the trained Gradient-Boosted Tree model, reload it, and generate predictions on unseen test data.

## Machine Learning Models

The project implements three supervised classification algorithms:

| Model | Algorithm | Purpose |
|---|---|---|
| Logistic Regression | Linear Classification | Establish a baseline predictive model |
| Random Forest | Ensemble Learning | Capture nonlinear relationships and feature interactions |
| Gradient-Boosted Trees (GBT) | Boosting Ensemble | Improve predictive performance through sequential tree learning |

### Evaluation Metrics

The models are evaluated using:

- Accuracy
- Weighted Precision
- Weighted Recall
- F1-score
- ROC-AUC
- PR-AUC

Grid Search and 3-Fold Cross-Validation are used to investigate suitable hyperparameter combinations.

## Dataset

**Dataset:** Bank Marketing Dataset (`bank.csv`)

The dataset contains information about banking customers and their interactions with marketing campaigns.

| Attribute | Description |
|---|---|
| Records | 4,521 customers |
| Features | 17 attributes |
| Numerical Features | 7 |
| Categorical Features | 10 |
| Target Variable | `y` |
| Prediction Task | Binary Classification |

The target variable `y` indicates whether a customer subscribed to a term deposit (`yes` or `no`).

The dataset includes customer demographics, occupation, marital status, education, account balance, loan information, contact details, and previous campaign outcomes.

## Model Development & Results

The notebook explores baseline and optimized versions of Logistic Regression, Random Forest, and Gradient-Boosted Trees.

The following results are taken from the executed notebook:

| Model | Accuracy | F1-score | ROC-AUC | PR-AUC |
|---|---:|---:|---:|---:|
| Logistic Regression | 0.7258 | 0.7711 | 0.6867 | 0.3146 |
| Optimized Logistic Regression | 0.7213 | 0.7678 | 0.6852 | 0.3038 |
| Random Forest | 0.7581 | 0.7931 | 0.6793 | 0.3188 |
| Gradient-Boosted Trees | 0.7748 | 0.8008 | 0.6452 | 0.2595 |
| Optimized Gradient-Boosted Trees | 0.7469 | 0.7873 | 0.7124 | 0.3331 |

**Important:** These are the notebook's recorded test results. The optimized GBT achieved the highest ROC-AUC and PR-AUC among the reported model results, while the baseline GBT achieved the highest accuracy and F1-score.

The results demonstrate why model selection should consider multiple evaluation metrics rather than accuracy alone, particularly when working with an imbalanced classification dataset.

## Technologies & Tools

- **Programming Language:** Python
- **Distributed Processing:** Apache Spark, PySpark
- **Machine Learning:** PySpark MLlib
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Statistical Analysis:** SciPy
- **Machine Learning Techniques:** Logistic Regression, Random Forest, Gradient-Boosted Trees, Grid Search, Cross-Validation, PCA
- **Development Environment:** Google Colab, Jupyter Notebook

## Notebook

Explore the complete project through the Jupyter Notebook:

[Open the Financial Forecasting & Distributed ML Notebook](https://github.com/AmarSwarnkar/Banking-Analytics-Distributed-ML/blob/main/Financial_Forecasting_Frontier_Distributed_ML.ipynb)

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AmarSwarnkar/Banking-Analytics-Distributed-ML/blob/main/Financial_Forecasting_Frontier_Distributed_ML.ipynb)

## How to Run

1. Open the notebook using Google Colab.
2. Connect your Google account.
3. Mount Google Drive when prompted.
4. Ensure that `bank.csv` is available in your Google Drive.
5. Run the notebook cells sequentially.

The notebook installs PySpark 3.5.6 and initializes a local Spark session using `local[*]`.

**Dataset Requirement:** The notebook expects `bank.csv` in Google Drive. An internet connection and access to the dataset are required.

## Key Learning Outcomes

- Practical experience with Apache Spark and PySpark.
- Distributed data processing and Spark DataFrame operations.
- Exploratory data analysis and statistical hypothesis testing.
- Feature engineering and dimensionality reduction.
- Implementation of classification algorithms using Spark MLlib.
- Hyperparameter tuning and cross-validation.
- Evaluation of imbalanced classification problems.
- Model persistence and prediction using a reloaded model.

## Future Improvements

- Integrate a complete Hadoop HDFS and Apache Hive data management workflow.
- Implement customer segmentation using K-Means clustering.
- Develop a fully executable Spark Structured Streaming pipeline for transaction monitoring.
- Introduce MLflow for experiment tracking and model management.
- Deploy the trained model through a REST API.
- Develop interactive banking analytics dashboards.

## Author

**Amar Swarnkar**

Data Science | Machine Learning | Big Data Analytics

[GitHub Profile](https://github.com/AmarSwarnkar)

---

*This project was developed as an individual machine learning and big data analytics project.*
