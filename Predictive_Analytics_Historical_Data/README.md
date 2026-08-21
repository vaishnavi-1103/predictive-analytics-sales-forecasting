# Predictive Analytics Using Historical Data

## Project Overview
This project builds a regression-based predictive analytics model to forecast future sales trends using historical monthly sales data.

## Objective
- Clean and preprocess historical data
- Analyze sales trends
- Train a Linear Regression model
- Evaluate prediction accuracy
- Forecast the next 6 months
- Visualize actual, predicted, and forecasted sales

## Dataset
The dataset contains monthly sales observations from January 2021 to December 2025.

**Columns:**
- `Date` – monthly observation date
- `Sales` – monthly sales value

## Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Methodology
1. Load historical sales data
2. Check missing values and duplicates
3. Create time-based features
4. Split data chronologically into training and testing sets
5. Train Linear Regression
6. Evaluate using MAE, RMSE, and R²
7. Forecast the next six months
8. Visualize the results

## How to Run
Install dependencies:

```bash
pip install -r requirements.txt
```

Open the notebook:

```bash
jupyter notebook predictive_analytics_sales_forecasting.ipynb
```

Run all cells from top to bottom.

## Expected Outcome
The project demonstrates practical predictive modeling, trend analysis, model evaluation, and data-driven forecasting.

## Future Improvements
- Add more business features such as marketing spend and product category
- Compare Linear Regression with Random Forest
- Use ARIMA or other time-series models
- Build an interactive Power BI or Streamlit dashboard
