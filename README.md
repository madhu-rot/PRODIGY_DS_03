# PRODIGY_DS_03 – Bank Marketing Prediction

## Prodigy InfoTech Data Science Internship – Task 03

### Project Overview
This project focuses on building a **Decision Tree Classifier** to predict whether a customer will subscribe to a bank term deposit based on their demographic and behavioural information.

The project uses Python for data cleaning, exploratory data analysis (EDA), data visualization and machine learning.

### Objective
- Analyse the Bank Marketing dataset.
- Perform data inspection and preprocessing.
- Explore customer characteristics through visualizations.
- Build a Decision Tree Classification model.
- Predict whether a customer will subscribe to a term deposit.
- Evaluate model performance using classification metrics.

### Dataset
**Dataset Name:** Bank Marketing Dataset  
**Source:** UCI Machine Learning Repository  
**File Used:** `bank-full.csv`

The dataset contains customer information, including:
- Age
- Job
- Marital Status
- Education
- Account Balance
- Housing Loan
- Personal Loan
- Contact Method
- Campaign Information
- Previous Campaign Outcome
- Subscription Status (`y`)

### Data Cleaning and Preprocessing
The following operations were performed:
- Inspected dataset structure and dimensions.
- Checked data types and statistical summaries.
- Checked missing values and duplicate records.
- Removed duplicate records.
- Examined unique categorical values.
- Created additional features such as Age Group and Balance Category.
- Encoded categorical variables for machine learning.

### Exploratory Data Analysis (EDA)
The analysis includes:
- Customer subscription distribution.
- Age distribution.
- Subscription by job type.
- Subscription by marital status.
- Subscription by education level.
- Customer balance distribution.
- Subscription by housing and personal loans.
- Subscription by contact method.
- Monthly subscription analysis.
- Call duration distribution.
- Previous campaign outcome analysis.
- Correlation heatmap.

### Machine Learning Model

**Algorithm:** Decision Tree Classifier

The model was developed using Scikit-learn.

Steps involved:
1. Feature selection.
2. Encoding categorical variables using One-Hot Encoding.
3. Splitting the dataset into training and testing sets (80:20).
4. Training the Decision Tree Classifier.
5. Predicting customer subscription outcomes.
6. Evaluating model performance.

The call duration feature was excluded from the prediction model because it is not available before a marketing call takes place.

### Model Evaluation
The model was evaluated using:
- Accuracy Score
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC Curve
- ROC-AUC Score

Feature importance was also analysed to identify influential prediction variables.

### Technologies Used
Python | Pandas | NumPy | Matplotlib | Seaborn | Scikit-learn | Jupyter Notebook




### Learning Outcomes
- Understanding data preprocessing and EDA.
- Working with categorical and numerical data.
- Creating meaningful data visualizations.
- Understanding Decision Tree Classification.
- Evaluating machine learning models.
- Gaining practical experience with Scikit-learn.

**Internship:** Prodigy InfoTech  
**Task:** Task 03 – Bank Marketing Prediction  
**Domain:** Data Science
