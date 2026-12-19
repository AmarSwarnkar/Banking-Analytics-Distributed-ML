# Banking Analytics & Distributed Machine Learning

### Financial Forecasting Frontier | Predictive Analytics | Apache Spark MLlib

An end-to-end banking analytics and machine learning project focused on analysing customer behaviour and predicting whether a customer will subscribe to a bank term deposit. The project combines exploratory data analysis, statistical hypothesis testing, feature engineering, dimensionality reduction, and machine learning using **Apache Spark and PySpark MLlib**.

The primary objective is to build, evaluate, and optimise classification models while demonstrating practical skills in data analysis, machine learning, and scalable data-processing technologies.

---

## Project Overview

Banks conduct marketing campaigns to acquire customers and promote financial products. However, contacting every customer without understanding their likelihood of subscribing can result in inefficient resource utilisation.

This project analyses historical banking campaign data to identify customer patterns and develop predictive models that estimate the likelihood of a customer subscribing to a term deposit.

### Business Objectives

- Understand customer demographics and banking campaign behaviour.
- Identify patterns associated with term-deposit subscriptions.
- Perform statistical analysis to validate business assumptions.
- Develop predictive classification models using Spark MLlib.
- Optimise model performance through hyperparameter tuning and cross-validation.
- Evaluate models using multiple classification metrics.
- Identify the trade-offs between prediction accuracy and the ability to identify potential subscribers.

---

## Dataset Information

**Dataset:** Bank Marketing Dataset

| Attribute | Details |
|---|---|
| Records | 4,521 |
| Features | 16 input attributes |
| Total Columns | 17, including target |
| Target Variable | `y` |
| Problem Type | Binary Classification |
| Target Classes | Yes / No |

The target variable `y` indicates whether a customer subscribed to a term deposit.

The dataset contains customer demographic information, financial attributes, and details related to marketing campaigns.

---

## Project Workflow

### 1. Data Understanding & Exploration

- Loaded and examined the banking dataset.
- Analysed dataset dimensions, data types, and variable distributions.
- Identified missing values and duplicate records.
- Examined unique values and categorical variables.
- Studied relationships between customer attributes and subscription behaviour.

### 2. Exploratory Data Analysis (EDA)

Performed exploratory analysis using statistical summaries and visualisations.

Key activities included:

- Univariate and multivariate analysis.
- Correlation heatmaps.
- Pair plots.
- Customer age-group analysis.
- Subscription-rate comparisons.
- Analysis of categorical and numerical variables.
- Visual investigation of relationships between customer characteristics and subscription outcomes.

**Visualisation tools:** Matplotlib and Seaborn.

### 3. Statistical Hypothesis Testing

Conducted three hypothesis tests to investigate relationships and validate assumptions within the banking dataset.

This stage helped develop an evidence-based understanding of customer behaviour rather than relying only on visual observations.

### 4. Data Preprocessing & Feature Engineering

Prepared the dataset for machine learning through:

- Missing-value handling.
- Outlier analysis and treatment.
- Categorical feature encoding.
- Feature manipulation and selection.
- Numerical feature scaling.
- Class-imbalance handling through weighting.
- Principal Component Analysis (PCA).

**Dimensionality Reduction:** Reduced the feature representation from 59 encoded features to 10 principal components.

The dataset was subsequently divided into training and testing subsets using an 80:20 split.

### 5. Machine Learning Model Development

Implemented three classification algorithms using Apache Spark MLlib:

| Algorithm | Purpose |
|---|---|
| Logistic Regression | Establishing a baseline classification model |
| Random Forest Classifier | Capturing non-linear relationships through ensemble learning |
| Gradient-Boosted Tree Classifier | Improving predictive performance through boosting |

### 6. Model Evaluation

Evaluated models using multiple performance metrics:

- Accuracy
- Weighted Precision
- Weighted Recall
- Weighted F1-Score
- ROC-AUC
- PR-AUC
- Subscriber Precision
- Subscriber Recall

Using multiple evaluation metrics helped assess model performance beyond accuracy, particularly for an imbalanced classification problem.

### 7. Hyperparameter Optimisation

Applied Grid Search with 3-Fold Cross-Validation to optimise model parameters.

The optimisation process included:

- Comparing different parameter combinations.
- Evaluating average cross-validation ROC-AUC.
- Identifying optimal model configurations.
- Comparing baseline and tuned model performance.

### 8. Model Persistence & Prediction

- Saved the optimised Gradient-Boosted Tree model using Spark MLlib's model persistence functionality.
- Reloaded the saved model.
- Generated predictions using the test dataset.

This demonstrated the model-saving and model-reloading workflow required for reproducible machine learning applications.

---

## Model Performance & Results

The following results were obtained from the executed notebook.

| Model | Accuracy | Weighted Precision | Weighted Recall | F1-Score | ROC-AUC | PR-AUC |
|---|---:|---:|---:|---:|---:|---:|
| Logistic Regression | 72.58% | 84.92% | 72.58% | 77.11% | 0.6867 | 0.3146 |
| Optimised Logistic Regression | 72.13% | 84.85% | 72.13% | 76.78% | 0.6852 | 0.3038 |
| Random Forest | 75.81% | 84.80% | 75.81% | 79.31% | 0.6793 | 0.3188 |
| Baseline GBT | **77.48%** | 83.61% | **77.48%** | **80.08%** | 0.6452 | 0.2595 |
| Optimised GBT | 74.69% | **85.72%** | 74.69% | 78.73% | **0.7124** | **0.3331** |

### Hyperparameter Optimisation Results

| Model | Best Cross-Validation ROC-AUC | Selected Parameters |
|---|---:|---|
| Logistic Regression | 0.7363 | Best configuration selected through Grid Search |
| Random Forest | 0.7394 | 100 Trees, Max Depth 5, Feature Subset Strategy: log2 |
| Gradient-Boosted Trees | 0.7194 | 50 Iterations, Max Depth 3, Step Size 0.05 |

### Key Model Insights

- The baseline Gradient-Boosted Tree model achieved the highest test accuracy and F1-score among the reported models.
- The optimised Gradient-Boosted Tree model achieved the highest test ROC-AUC and PR-AUC.
- The optimised GBT model also achieved the highest weighted precision.
- Hyperparameter tuning did not improve every evaluation metric, highlighting the importance of evaluating models using multiple performance measures.
- The results demonstrate that model selection depends on the business objective, not simply the highest accuracy.

**Business interpretation:** In a banking marketing campaign, identifying likely subscribers and reducing unnecessary customer contacts may be more valuable than maximising overall classification accuracy alone.

---

## Technology Stack & Tools Used

### Programming Language
- Python

### Big Data & Distributed Processing
- Apache Spark
- PySpark
- Spark SQL
- Spark MLlib

### Data Manipulation & Numerical Computing
- Pandas
- NumPy

### Data Visualisation
- Matplotlib
- Seaborn

### Statistical Analysis
- SciPy
- Statistical Hypothesis Testing

### Machine Learning
- Logistic Regression
- Random Forest
- Gradient-Boosted Trees
- Principal Component Analysis (PCA)
- Feature Engineering
- Feature Scaling
- Grid Search
- Cross-Validation
- Classification Metrics

### Development Environment
- Google Colab
- Jupyter Notebook
- Google Drive

### Version Control & Project Hosting
- Git
- GitHub

---

## Key Skills Demonstrated

This project demonstrates practical experience in:

**Data Analytics**
- Data cleaning and preprocessing.
- Exploratory Data Analysis.
- Statistical analysis and hypothesis testing.
- Data visualisation and interpretation.
- Identifying meaningful patterns from business data.

**Machine Learning**
- Supervised learning.
- Binary classification.
- Feature engineering and selection.
- Dimensionality reduction.
- Ensemble learning.
- Hyperparameter optimisation.
- Model evaluation and comparison.

**Big Data Technologies**
- Apache Spark fundamentals.
- PySpark DataFrame operations.
- Spark MLlib machine learning pipelines.
- Model persistence and reloading.
- Spark execution using multiple available CPU cores through `local[*]`.

**Business & Analytical Thinking**
- Translating a business problem into a machine learning problem.
- Understanding class imbalance.
- Evaluating precision-recall trade-offs.
- Selecting models based on business objectives.
- Interpreting model results for potential business applications.

---

## Key Knowledge & Learning Outcomes

Through this project, I developed practical understanding of the following concepts:

1. **Big Data Processing:** Understanding Apache Spark and how PySpark supports distributed data-processing and machine learning workflows.

2. **Data Preparation:** Learning how to transform raw banking data into a structured format suitable for machine learning.

3. **Exploratory Analysis:** Understanding how customer demographics and campaign-related attributes can influence subscription behaviour.

4. **Statistical Reasoning:** Applying hypothesis testing to investigate relationships and validate analytical assumptions.

5. **Feature Engineering:** Understanding categorical encoding, feature scaling, feature selection, and dimensionality reduction.

6. **Machine Learning Algorithms:** Implementing and comparing Logistic Regression, Random Forest, and Gradient-Boosted Trees.

7. **Model Optimisation:** Applying Grid Search and K-Fold Cross-Validation to identify suitable model hyperparameters.

8. **Model Evaluation:** Understanding why accuracy alone is insufficient and how ROC-AUC, PR-AUC, precision, recall, and F1-score provide additional insights.

9. **Model Persistence:** Saving and reloading trained Spark MLlib models for subsequent predictions.

10. **Business Interpretation:** Connecting predictive modelling results with practical banking marketing decisions.

---

## How to Run the Project

The project is developed in a Google Colab-compatible Jupyter Notebook environment.

### Step 1: Clone the Repository

```bash
git clone https://github.com/AmarSwarnkar/Banking-Analytics-Distributed-ML.git
```

### Step 2: Open the Notebook

Open:

`Financial_Forecasting_Frontier_Distributed_ML.ipynb`

You can run the notebook using Google Colab or a compatible Jupyter environment.

### Step 3: Prepare the Dataset

Place `bank.csv` in your Google Drive at the location expected by the notebook.

### Step 4: Install / Configure Dependencies

The notebook uses PySpark 3.5.6 and the Python libraries listed in the Technology Stack section.

### Step 5: Execute the Notebook

Run the notebook cells sequentially to reproduce the data analysis, preprocessing, model training, evaluation, hyperparameter optimisation, and model persistence workflow.

---

## Project Structure

```text
Banking-Analytics-Distributed-ML/
│
├── Financial_Forecasting_Frontier_Distributed_ML.ipynb
│   └── Complete data analytics and machine learning workflow
│
└── README.md
    └── Project documentation
```

---

## Future Improvements

Potential extensions to this project include:

- Deploying the trained model through a Flask or FastAPI application.
- Building an interactive banking analytics dashboard using Power BI or Streamlit.
- Experimenting with additional classification algorithms.
- Applying advanced feature selection techniques.
- Improving minority-class detection through additional imbalance-handling methods.
- Testing the workflow on a multi-node Spark cluster.
- Integrating HDFS and Hive for a more complete Hadoop ecosystem implementation.
- Exploring customer segmentation using clustering algorithms.
- Developing a real-time prediction pipeline using Spark Structured Streaming.

*These are proposed extensions and are not presented as completed components of the current notebook.*

---

## Repository & Notebook

**GitHub Repository:**  
https://github.com/AmarSwarnkar/Banking-Analytics-Distributed-ML

**Project Notebook:**  
https://github.com/AmarSwarnkar/Banking-Analytics-Distributed-ML/blob/main/Financial_Forecasting_Frontier_Distributed_ML.ipynb

---

## About Me

**Amar Swarnkar**  
Aspiring Data Analyst | Data Science & Machine Learning Enthusiast

I am interested in transforming raw data into meaningful business insights through data analytics, statistical analysis, machine learning, and data visualisation.

My technical interests include Python, SQL, Excel, Power BI, Tableau, Machine Learning, and Big Data technologies.

**GitHub:** https://github.com/AmarSwarnkar

**LinkedIn:** https://www.linkedin.com/in/amar-swarnkar/

---

*If you find this project useful, feel free to explore the repository and connect with me.*
