# House Price Prediction Model

This project is a simple machine learning workflow for predicting house prices from tabular housing data.

The goal was to build a basic regression pipeline, handle categorical and missing data, and compare a standard Linear Regression model with a Ridge Regression model.

## Dataset

The dataset contains different features describing each house, such as lot size, overall quality, year built, garage information, basement area, neighborhood, and sale condition.

The target variable is:

```text
SalePrice
```

The test dataset does not contain `SalePrice`, so the model evaluation was done by splitting the original training dataset into a training set and a validation set.

## Preprocessing

The main preprocessing steps were:

1. Separate `SalePrice` from the training data.
2. Remove the `Id` column from the model features.
3. Convert categorical variables using one-hot encoding.
4. Make sure the train and test datasets have the same encoded columns.
5. Fill missing numerical values.
6. Scale the input features before fitting the regression models.

## Models

I tested two regression models.

### Linear Regression

Linear Regression was used as the baseline model. It is simple and easy to understand, but it can struggle when there are many correlated features, especially after one-hot encoding.

### Ridge Regression

Ridge Regression is similar to Linear Regression, but it adds a penalty on large coefficients. This helps make the model more stable and reduces overfitting.

In this project, Ridge Regression performed better than the basic Linear Regression model.

## Results

The models were evaluated on a validation split from the training data.

| Model | MAE | RMSE | R² | Relative MAE |
|---|---:|---:|---:|---:|
| Linear Regression | 20,485.45 | 49,257.88 | 0.6837 | 0.1145 |
| Ridge Regression | 19,811.37 | 33,887.49 | 0.8503 | 0.1108 |

The Linear Regression model had an average error of around `$20,485`.

The Ridge Regression model reduced the error to around `$19,811` and improved the R² score from `0.68` to `0.85`.

This means that Ridge Regression explained more of the variation in house prices and produced more stable predictions.

## Observations

The Ridge model worked better mainly because regularization helped control the effect of many encoded features.

The predicted-vs-actual plot showed that the model performs reasonably well for average-priced houses. However, very expensive houses are harder to predict accurately, which is common in house price prediction problems.

## Technologies Used

- Python
- pandas
- NumPy
- scikit-learn
- Matplotlib

## How to Run

Install the required packages:

```bash
pip install -r requirements.txt
```

Then run the notebook or Python script.

## Future Improvements

Possible improvements include:

- using `log(SalePrice)` instead of raw prices
- tuning the Ridge `alpha` parameter more carefully
- trying Lasso or ElasticNet
- adding better feature engineering
- comparing with Random Forest or Gradient Boosting models