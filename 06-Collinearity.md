## Collinearity

Collinearity in linear regression arise when the predictor variable in a linear regression model is co-related.  Recall the the normal equation in [Least Square](https://github.com/chanchishing/Linear-Regression/wiki/01-Linear-Regression-Model#least-square) solution.

$$
\begin{alignat*}{4}
&& (X^TX)\widehat{\vec{\beta}}  &= X^T\vec{y}  && \text{Normal Equation}\\
&& \widehat{\vec{\beta}}  &= (X^TX)^{-1}X^T\vec{y}  &&\text{Assume inverse of }X^TX\text{ exist}\\
\end{alignat*}
$$

We assume the inverse of $(X^TX)$ exists so as we could find the solution of $\widehat{\beta}$.  If some of the columns in $X$ are dependent on (combination) of other columns in $X$, $(X^TX)$ will not have a inverse and there will be no unique solution of $\widehat{\beta}$.  

Collinearity problem also applicable to the case even columns are not strictly dependent on (combination) of others mathematically but there is a "near" dependency relationship. In this case although the inverse of $(X^TX)$ is theoretically exist, the solution of $(X^TX)^{-1}$ is (ill-conditioned) very sensitive to small change in the $X$ matrix (as elements in the inverse matrix very close to zero) making the least square solution unreliable.

If $X$ contains collinear predictor columns, we can say the model is misspecified and should be avoided. This give rise to the problem that we need to decide which of the collinear predictor we needed to removed from the model.

In some situation, collinearity can also occurred even the predictors are not dependent but we just have too few data points (lack of information), the $X$ is a wide matrix.


### Detection of Collinearity 

#### Pairwise Correlation Plot

Calculate correlation matrix between predictors and plot them in pairwise plot.  If there is a high correlation between two predictors, consider remove one of them from the model.  However, pairwise correlation plot is only useful when there is a direct correlation between two predictors, it is more difficult to detect dependency in the pairwise plot, if a predictor is correlated to combination of predictors in the model.

#### Examine the signs and standard error of $\widehat{\beta}$

Due to the mathematical instability in finding $(X^TX)^{-1}$ if there is collinearity among predictors, we may observe:

If we have exact collinearity in our model, the standard error $\widehat{\beta}$ will be infinity as we do not have $(X^TX)^{-1}$.  If we have a "near- collinearity" in our model, we will have a very large standard error.

In addition, due to $\widehat{\beta}$ will have a large standard error (variance) if there is collinearity, if the sign (+ve or -ve) of the $\widehat{\beta}$ is different from what the direction that we have a good reason (from known physical law, common sense) believed to be, this may be an indicator of collinearity exists between predictors in the model. 

#### Large Variance Inflation Factors (VIF)

From the discussion on $(X^TX)^{-1}$ above, a large variance of $\widehat{\beta}$ indicates collinearity problem of linear regression.  It can be shown that the variance of the j-th parameter $\widehat{\beta_j}$ in a linear regression model is:

$$
\begin{alignat*}{4}
&& Var(\widehat{\beta_j})  &= \dfrac {\sigma^2} {\sum_{i=1}^n (x_{i,j}-\overline{x_j})^2} \times \dfrac {1} {1-R_j^2} && \\
\\
&&                         &\text{where $j$ is the index of a predictor in the model i.e. $j=1,\cdots,p$} && \\
&&                         &\text{The term $\dfrac {1} {1-R_j^2}$ of $Var(\widehat{\beta_j})$ is called the Variance Inflation Factor(VIF) of $j$.} && \\
&&                         &\text{The $R_j^2$ in the VIR denominator is the $R^2$ of the linear regression of model $x_j$} &&  \\
&&                         &\text{based on all predictors in the model except $x_j$.  Therefore, if $x_j$ has a highly}  && \\
&&                         &\text{correlated to other predictors, $R_j^2$ will be close to 1, making the VIF large}  && \\
&&                         &\text{and hence inflate the value of $Var(\widehat{\beta_j})$.}  && \\
\end{alignat*}
$$

We could just calculate VIF, instead of the whole $Var(\widehat{\beta_j})$, to determine if there is collinearity in $X$.  In general if $VIF_j$ is bigger than 5~10, we would need to look into the j-th predicator to do something to handle the collinearity in data.

There is a ``vif()`` function in  the ``car`` library of ``R`` to help to calculate the vif's of predictors in a linear regression model produced by the ``lm()`` function.

#### Condition number, $\kappa$, of $(X^TX)$

It can be shown that $X^TX$ belongs to a special kind of square matrix named as Gram Matrix. A Gram Matrix has the property that norms are at the diagonal and inner products are in the off diagonal.  Gram Matrix are also positive-definite meaning the eigenvalues (often denote as $\lambda$'s) of the matrix are positive real numbers.  The condition number, $\kappa$, of a matrix is the square root of the largest eigen value of the matrix over the smallet eigen value of the matrix:

$$
\begin{alignat*}{4}
&& \kappa  &= \sqrt{\dfrac{\lambda_{largest}} {\lambda_{smallest}}} && \\
\end{alignat*}
$$

From linear algebra we know, if the condition number is large (say $\kappa>30$) means the matrix is ill-conditioned and mathematically instable to invert.  Therefore if the $\kappa$ value in of $(X^TX)$ is large, there is collinearity in the matrix.

In ``R`` , we can use the ``kappa()`` function to calculate the condition number of a matrix.


### Fixing Collinearity

#### Remove collinearly related predictors

Model Selection method may remove collinearly related predictors.   In choosing predictor to remove when we are doing casual relationship study, we should remove predictors that are **NOT** casually related to the response.

#### Using alternative estimation instead  of Linear Regression (e.g. Ridge Regression)

#### Apply Principal Component Analysis (PCA) to reduce dimension (no. of predictors) in the dataset and the resultant dataset of PCA will be less correlated.