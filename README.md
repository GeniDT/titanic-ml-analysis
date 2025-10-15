# Titanic Survival Prediction and Data Analysis

A statistical and machine learning project analyzing the Titanic dataset to uncover survival patterns and build a predictive model using Python.

## Overview

This project performs Exploratory Data Analysis (EDA) and Predictive Modeling on the Titanic passenger dataset to understand the key factors influencing survival and to build a mathematical model for survival prediction. The workflow includes data cleaning, statistical exploration, and logistic regression modeling using Python and its data science libraries.

### Key Python Libraries Used

- pandas, numpy – data manipulation and transformation
- seaborn, matplotlib, plotly – data visualization
- scikit-learn – model training and evaluation

## Project Objectives

1. Clean and preprocess the Titanic dataset for analysis.
2. Explore survival trends across age, gender, and passenger class.
3. Build a logistic regression model to predict passenger survival.
4. Evaluate model accuracy using statistical metrics.

## Data Description

The dataset (`Titanic Dataset.csv`) contains demographic and travel information for passengers aboard the Titanic, including:

- **Numerical features**: Age, Fare, Passenger Class (Pclass)
- **Categorical features**: Sex, Embarked
- **Target variable**: Survived (1 = Yes, 0 = No)

## Methodology

### 1. Data Cleaning (`data_cleaning.py`)

- Removed duplicates and irrelevant columns (`name`, `cabin`, `ticket`, etc.)
- Handled missing values for `age` and `fare` using mean imputation.
- Encoded categorical variable `sex` as numeric (0 = male, 1 = female).
- Rounded `fare` values to two decimal places.
- Saved the cleaned dataset as `cleaned_titanic2.csv`.

### 2. Exploratory Data Analysis (`eda.py`)

- Handled missing `embarked` values using mode imputation.
- Generated descriptive statistics for numerical variables.
- Visualized survival distributions by age, fare, and passenger class; gender and survival status; and correlations using a heatmap.
- Created interactive Plotly charts for deeper insights.
- **Key Finding**: Females and first-class passengers had higher survival probabilities.

### 3. Predictive Modeling (`model_training.py`)

- Reprocessed data for modeling using one-hot encoding.
- Implemented a Logistic Regression classifier with scikit-learn.
- Split dataset into training (70%) and testing (30%) sets.
- Evaluated the model using accuracy score (≈ 79%), confusion matrix, and classification report (Precision, Recall, F1-score).
- Identified Gender, Passenger Class, and Fare as significant predictors.

## Results

| Metric | Score |
|--------|-------|
| Accuracy | 0.79 |
| Precision (Did Not Survive) | 0.81 |
| Recall (Survived) | 0.69 |
| F1-Score | 0.78 |

The logistic regression model achieved an overall accuracy of 79%, effectively predicting survival outcomes. The results validate the logistic function's ability to model binary outcomes, with key insights aligning with historical survival trends.

## Project Structure

```
titanic_ml_project/
│
├── data/
│   └── Titanic Dataset.csv
│
├── scripts/
│   ├── data_cleaning.py
│   ├── eda.py
│   └── model_training.py
│
├── outputs/
│   └── cleaned_titanic2.csv
│
├── README.md
└── requirements.txt
```

## How to Run This Project

### 1. Clone the Repository

```
git clone https://github.com/<your-username>/titanic-survival-prediction.git
cd titanic-survival-prediction
```

### 2. Set Up Environment

Create a virtual environment and install dependencies:

```
pip install -r requirements.txt
```

### 3. Run Scripts in Order

Run the following scripts sequentially from the root directory:

```
python scripts/data_cleaning.py
python scripts/eda.py
python scripts/model_training.py
```

Each script will clean and export data, generate EDA plots and insights, and train and evaluate the predictive model.

## Insights Summary

- **Gender Impact**: Females had a significantly higher survival rate.
- **Class Influence**: Higher-class passengers had better survival chances.
- **Age Correlation**: Younger passengers showed slightly higher survival probabilities.
- **Model Result**: Logistic regression effectively captured survival likelihood with approximately 79% accuracy.

## Visual Summary

- **Age Distribution**: Most passengers were aged 20–40.
- **Survival by Gender**: Females had significantly higher survival rates.
- **Survival by Class**: First-class passengers had the greatest survival advantage.
- **Correlation Analysis**: Strong correlation between gender, class, and survival.

## Tools and Technologies

- **Language**: Python
- **Libraries**: pandas, numpy, seaborn, matplotlib, plotly, scikit-learn
- **Environment**: Jupyter Notebook / VS Code

## Conclusion

This project demonstrates the integration of data preprocessing, exploratory data visualization, and statistical modeling in predicting real-world outcomes. The logistic regression model captures survival tendencies through interpretable coefficients, bridging statistical reasoning with machine learning implementation.