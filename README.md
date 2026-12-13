# Sales_Advertising_LinearRegression
# Sales Prediction from Advertising Spend (Simple Linear Regression)

A mini project from my AIML & Data Science internship. It studies the linear relationship between advertising spend and sales for a dietary weight control product, and predicts sales using Simple Linear Regression.

## Overview
- **Problem type:** Regression (predicting a continuous number)
- **Input:** Advertising spend
- **Output:** Sales
- **Model:** Linear Regression (Scikit-learn)

## Dataset
The dataset is **simulated**, generated in Python (random seed 42) with 50 records:
`Sales = 50 + 0.75 × Advertising + random noise`
Because the true rule is known, we can check that the model learns values close to it.

## Steps
1. Import libraries
2. Load and explore the dataset (scatter plot, summary statistics)
3. Split into training (80%) and testing (20%) sets
4. Train the Linear Regression model
5. Predict sales on the test data
6. Evaluate the model

## Results
| Metric | Value |
|---|---|
| Slope | 0.7357 (true value: 0.75) |
| Intercept | 51.9995 (true value: 50) |
| R² score (test) | 0.9293 |
| RMSE | 13.39 |
| MAE | 10.26 |

Meaning: each extra unit of advertising is linked with about 0.74 extra units of sales, and about 93% of the variation in sales is explained by advertising spend.

## Tech Stack
Python, Pandas, NumPy, Matplotlib, Scikit-learn, Google Colab

## How to Run
1. Open the notebook in Google Colab (or Jupyter).
2. Run all cells from top to bottom.

## Files
- `Sales_Advertising_LinearRegression.ipynb` – notebook with code and outputs
- `advertising.csv` – the dataset
- `README.md` – project description

## Author
Mahak – B.Tech CSE
