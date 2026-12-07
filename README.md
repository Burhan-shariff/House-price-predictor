# House Price Predictor

A machine learning project that predicts California house prices from census data.

## Dataset
California Housing dataset (17,000 districts, 9 columns), included with Google Colab.

## Method
- Explored the data with pandas (no missing values)
- Checked which features relate most to price
- Split the data 80% train, 20% test
- Trained and compared two regression models

## Results
| Model | Average error | R2 score |
|---|---|---|
| Linear Regression | $49,983 | 0.664 |
| Random Forest | $32,360 | 0.823 |

The Random Forest cut the error by about $17,600.

## Key finding
Median income (0.52) and location (latitude + longitude, 0.32) matter far more than the number of rooms or households.

## Example prediction
Predicted $148,691 for a house whose real price was $142,700.

## What I learned
- The difference between classification (spam) and regression (prices)
- Comparing models using error and R2
- Reading feature importance to understand what drives a prediction

## Tools
Python, pandas, scikit-learn, Google Colab
