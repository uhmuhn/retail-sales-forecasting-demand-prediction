# Retail Sales Forecasting and Demand Prediction

## Project Overview
This project analyzes historical retail sales data from the Kaggle Store Sales – Time Series Forecasting competition, based on grocery stores in Ecuador.

The objective is to explore retail sales patterns, identify important sales drivers, compare machine learning models, predict future sales across stores and product families, and generate business-oriented insights through forecasting and Excel dashboards.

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
- Statsmodels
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

### 8. Product Family Growth Forecasting
Developed a separate forecasting analysis to estimate short-term demand for all 33 product families.

- Aggregated daily sales across 54 stores for each product family.
- Analyzed historical sales trends, daily variability and weekly seasonality.
- Evaluated forecasting models using chronological validation, with the first 150 days for training and the final 30 days for testing.
- Compared three forecasting approaches:
  - 7-Day Average
  - Weekly Seasonal
  - Holt-Winters Exponential Smoothing
- Selected the best-performing model separately for each product family based on validation MAE.
- Generated 30-day forecasts for all 33 product families, covering 16 August–14 September 2017.
- Compared forecast sales against the preceding 30 days of historical sales (17 July–15 August 2017).
- Classified product families as growing, declining or stable based on projected sales changes.

### 9. Product Family Forecasting Dashboard
Created a separate Excel dashboard to communicate forecasting results and business insights.

Dashboard components include:
- Historical sales, forecast sales and overall growth KPI cards.
- Growing and declining product-family comparisons.
- Historical versus forecast sales comparison for the top 10 product families.
- Growth status table covering all 33 product families.
- Selected forecasting model for each product family.
- Forecast disclaimer highlighting the limitations of model-based estimates.

## Project Structure

```text
Project_2_Retail_Sales_Forecasting/
│
├── data/
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   └── 02_product_family_growth_forecasting.ipynb
│
├── models/
├── submissions/
├── excel/
│   ├── product_family_growth_forecasting.xlsx
│   └── [Original Excel dashboard and historical sales files]
│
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
- Developed short-term forecasts for all 33 product families.
- Identified 9 product families with projected growth and 24 with projected declines.
- Estimated an overall sales decline of 7.25% for the forecast period compared with the preceding 30 days.
- Created a separate Excel dashboard to communicate product-family growth, decline and forecasting insights.

## Forecasting Limitations
- Forecasts are based on 180 days of historical sales data.
- The forecasting horizon is limited to 30 days.
- Forecasts represent model-based estimates, not confirmed future sales.
- Future promotions and holiday information were not available as forecasting inputs.
- Short-term growth projections should not be interpreted as long-term demand trends.

## Future Improvements
- Explore advanced forecasting techniques.
- Incorporate future promotion and holiday information.
- Extend the analysis using Power BI.
- Evaluate forecasting performance over additional historical periods.

## Author
Applied Statistics and Data Analytics Student
