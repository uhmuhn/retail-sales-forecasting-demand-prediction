# Retail Sales Forecasting and Demand Prediction

## Project Overview
This project analyzes historical retail sales data from the Kaggle Store Sales – Time Series Forecasting competition, based on grocery stores in Ecuador.

The objective is to explore retail sales patterns, identify important sales drivers, compare machine learning models, and predict future sales across stores and product families.

## Dataset
- Source: Kaggle – Store Sales: Time Series Forecasting
- Historical modelling dataset: 320,760 observations
- Coverage: February–August 2017 (180-day modelling period)
- Stores: 54
- Product families: 33

## Tools and Technologies
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook
- Microsoft Excel

## Project Workflow

### 1. Data Understanding and Preparation
- Explored the dataset and its structure.
- Handled duplicate records and missing values.
- Combined sales data with store, oil-price and holiday information.
- Prepared the modelling dataset.

### 2. Exploratory Data Analysis
- Analyzed monthly sales patterns.
- Examined product-family and store-level performance.
- Compared sales across cities, states and store types.
- Investigated promotional and holiday-related sales patterns.

### 3. Feature Engineering
Created calendar-based features, including:
- Year and month
- Day of week and day of month
- Weekend indicator
- Quarter
- Promotion and holiday indicators

### 4. Machine Learning
Trained and compared multiple regression models:
- Dummy Regressor
- Random Forest Regressor
- Gradient Boosting Regressor
- Extra Trees Regressor

Used GridSearchCV to tune the Random Forest model.

### 5. Model Evaluation
The tuned Random Forest achieved the following validation results:

| Metric | Result |
|---|---:|
| MAE | 100.57 |
| RMSE | 282.59 |
| R² | 0.9488 |

These results are from the project's validation split. The split was random, so performance may be optimistic for forecasting future time periods.

### 6. Kaggle Predictions and Competition Results

- Prepared the competition test dataset.
- Generated sales predictions for 28,512 observations.
- Exported predictions into `submission.csv`.
- Submitted the prediction file to the Kaggle Store Sales – Time Series Forecasting competition.

**Kaggle Competition Result**

| Metric | Result |
|---|---:|
| Kaggle Score (RMSLE) | 1.49553 |

The Kaggle score is evaluated separately from the model's validation metrics. A lower RMSLE indicates better predictive performance.

**Competition:** [Store Sales – Time Series Forecasting](https://www.kaggle.com/competitions/store-sales-time-series-forecasting)

### 7. Excel Dashboard
Created an interactive Excel dashboard featuring:
- 8 PivotTable-based charts
- 4 KPI cards
- Store Type slicer
- City slicer
- Product Family slicer

## Project Structure

```text
Project_2_Retail_Sales_Forecasting/
│
├── data/
├── notebooks/
├── models/
├── submissions/
├── excel/
├── reports/
├── visualisations/
└── README.md
```

## Key Outcomes
- Identified major contributors to retail sales.
- Compared multiple machine learning regression models.
- Improved model performance through hyperparameter tuning.
- Generated predictions for the Kaggle competition test dataset.
- Built an interactive Excel dashboard for business-oriented analysis.

## Future Improvements
- Implement chronological validation for more reliable time-series evaluation.
- Explore advanced forecasting techniques.
- Extend the analysis using Power BI.

## Author
Applied Statistics and Data Analytics Student
