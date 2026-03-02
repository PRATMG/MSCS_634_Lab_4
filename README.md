# MSCS 634 -- Lab 4

## Regression Analysis with Regularization Techniques

### Overview

This lab explores different regression techniques using the Diabetes
dataset from sklearn.datasets. The goal was to understand how model
complexity and regularization affect prediction performance.

The lab includes:

-   Simple Linear Regression\
-   Multiple Linear Regression\
-   Polynomial Regression\
-   Ridge Regression\
-   Lasso Regression

Each model was evaluated using MAE, MSE, RMSE, and R².

------------------------------------------------------------------------

### Dataset

The Diabetes dataset contains 442 observations and 10 numerical
health-related features. The target variable represents disease
progression.

The dataset contains no missing values and all features are numeric.

------------------------------------------------------------------------

### Models Implemented

#### 1. Simple Linear Regression

Used BMI as the only predictor.\
Performance was limited, with R² around 0.23.

#### 2. Multiple Linear Regression

Used all available features.\
Performance improved significantly, with R² around 0.45.

#### 3. Polynomial Regression

Tested degree 2 and degree 3 using BMI.\
No meaningful improvement was observed compared to simple linear
regression.

#### 4. Ridge Regression

Applied regularization to reduce coefficient size.\
Moderate alpha values slightly improved generalization.

#### 5. Lasso Regression

Performed coefficient shrinkage and feature selection.\
This model achieved the best performance, with the highest R² and lowest
RMSE.

------------------------------------------------------------------------

### Key Insights

-   Using multiple predictors significantly improves performance.
-   Increasing polynomial degree does not always improve accuracy.
-   Regularization helps control model complexity.
-   Lasso regression provided the best balance between bias and
    variance.
-   Some features contribute more strongly to disease progression than
    others.

------------------------------------------------------------------------

### Performance Summary

Lasso Regression achieved the best overall results among all tested
models.

------------------------------------------------------------------------

### Challenges and Decisions

-   Selecting appropriate alpha values required experimentation.
-   Comparing models required consistent evaluation metrics.
-   Visual comparisons helped clearly understand performance
    differences.

------------------------------------------------------------------------

### Conclusion

This lab demonstrates how regression techniques and regularization
methods affect predictive performance. It shows that combining multiple
predictors with appropriate regularization leads to more reliable and
stable models.

