## Model Selection

To decide what predictors to be include in the linear regression model to avoid underfit (too simple) and overfit (too complex), which in both cases undermines the predictive and explanatory power of the model.  There are two major categories of method of model selection:

* Testing based methods(F-test,t-test): backward elimination, forward selection and stepwise regression

* Criterion-based methods: AIC, BIC, adjusted $R^2$

### Testing based methods
Testing based methods based on [hypothesis test (t-test,F-test of linear regression)](https://github.com/chanchishing/Linear-Regression/wiki/03-Hypothesis-Tests-of-Least-Square-Parameter-and-Model)

**a. Backward Elimination**

1. Start with the full model, and remove the predictor with the hightest t-test p-value greater than $\alpha_0$.

2. Refit the model with the remaining predictors and repeat until all predictors are significant (less than $\alpha_0$).

Testing based methods are not great methods as these method does not actually balance between overfit and underfit.  However they are often used due to it is simple to use



### Criterion-based methods: AIC, BIC, adjusted $R^2$

