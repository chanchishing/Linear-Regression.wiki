## RSS Residual Sum of Squares

**R**esidual **S**um of **S**quares (RSS) is the squared sum of the difference between actual response value and predicted response value.  RSS measure the variability that cannot be explained by the regression model.

$$
\begin{alignat*}{4}
&&RSS &= \sum_{i=1}^n (y_i- \hat{y_i})^2 && \\
\end{alignat*}
$$

It can be shown that the variance of a linear regression module can be estimated in terms of RSS as below and it is an unbiased estimator:

$$
\begin{alignat*}{4}
&&\hat{\sigma^2} &= \frac{RSS} {n-(p+1)} && \text{where } n \text{ and }p \text{ are the number of sample and predictor variable respectively}\\
\end{alignat*}
$$



## ESS Explained Sum of Squares

**E**xplained **S**um of **S**quares (ESS) is the squared sum of the difference between the predicted response value and the average of the actual response value (Note: We can predict the response by just using the the average of actual response value without doing regression).  ESS measure the variability that explained by the by the regression model.

$$
\begin{alignat*}{4}
&&ESS &= \sum_{i=1}^n (\hat{y_i} - \overline{y})^2 && \\
\end{alignat*}
$$

## TSS Total Sum of Squares

**T**otal **S**um of **S**quares (TSS) is the squared sum of the difference between the individual observed actual response and the average of the actual response value.  TSS measure the variability of the actual data.

$$
\begin{alignat*}{4}
&&TSS &= \sum_{i=1}^n (y_i - \overline{y})^2 && \\
&&    &= ESS + RSS && \\
\end{alignat*}
$$

## Coefficient of Determination $R^2$

**Coefficient of Determination** (**$R^2$**) is defined as:

$$
\begin{alignat*}{4}
&&R^2 &= 1 - \frac{RSS} {TSS} && \\
&&    &= \frac{ESS} {TSS} \\ 
\end{alignat*}
$$

$R^2$ is between $0$ and $1$. If the model **is correct** (see "mislead" paragraph below) $R^2$ is close to 1 (meaning RSS is small), $R^2$ is interpreted as the proportion of observed variation explained by the regression model.  

<br>

$R^2$ can mislead a model's ability to explain variability of data if:
- The underling model is not actually a linear model
- The model is "over-fitted', $R^2$ tends to increase with the number of predictors even the predictor is not related to the response variable, therefore $R^2$ is not suitable to compare models with different numbers of predictors.  A model including unnecessary predictors is  refered as "over-fitted"
- $R^2$ is not an indicator of causal relationship.