## 1. Violation of Linearity Assumption

### Fitted Vs Observed Value Plot
<img src="https://github.com/chanchishing/Linear-Regression/blob/main/image/FittedvsObservedValuesPlot.png"  width="700" />

If linearity is followed, the fitted and observed value will approx. equal and will scatter around a straight line of fitted value=observed value in the fitted and observed value plot as show on the left above.  The right diagram that the fitted and observed value does not follow a general pattern of a straight line of fitted value=observed value.  

### Residual Vs Predicted Value Plot
<img src="https://github.com/chanchishing/Linear-Regression/blob/main/image/ResidualsvsPredictedValuePlot.png"  width="700" />

If linearity is followed, data points on the Residual Vs Predicted Value Plot will scatter evenly above and below zero for all different predicted values similar to the left chart above.  The right chart is based on a data set not following linearity indicates that some regions (predicted value smaller than 0 and greater than 2) the residual is above zero and some region (0 < predicted value < 2)is below zero. 


## 2. Violation of Independence Assumption

Special attention needed the to be pay on below methods, these method could only detect correlation of of adjacent (neighboring) data point and therefore is dependent on the ordering of data, in real situation the correlation may not be on adjacent index. 

### Residual Vs Index Plot
<img src="https://github.com/chanchishing/Linear-Regression/blob/main/image/ResidualsvsIndexPlot.png"  width="700" />

Detect ordering of data that reveal a correlation structure (spatially or temporally) by plotting the residual against the index/time (ordering) of data.    For example the above plot show some periodic structure (as illustrated in the right plot the residual increase then decrease periodically) of the residual as we move along the index/time of data point.  This indicates a violation of the assumption the independence assumption.

### Successive Residual Plot.png
<img src="https://github.com/chanchishing/Linear-Regression/blob/main/image/SuccessiveResidualPlot.png"  width="700" />

The successive residual plot plot the a residual ($\hat{\epsilon_i}$) against the next residual behind it ($\hat{\epsilon_i+1}$).  The example above shows that ($\hat{\epsilon_i}$) and ($\hat{\epsilon_i+1}$) are positively correlated, therefore violating the independence assumption.

### Durbin-Watson test

Let's assume the error term of a data point is $\epsilon_i$ and it is related the previous error term $\epsilon_{i-1}$ in the follow way.  And the strength of the relation is governed by the value of $\rho$ (which is the correlation between successive residual) plus some normal randomness, so we have:

$$
\begin{alignat*}{4}
&& \epsilon_i &= \rho \epsilon_{i-1} + \gamma && \gamma ~ \overset{\text{iid}}{\sim} ~ N(0,\tau^2)\\
\end{alignat*}
$$

So if $\rho=0$, adjacent error term is not correlated and its just iid normal randomness. We could set up hypothesis test as follow

$$
\begin{alignat*}{4}
&& H_0: \rho=0 & \text{Null hypothesis that there is no successive dependence} && vs \\
&& H_1: \rho \ne 0 &\text{Alternate hypothesis that there is successive dependence} && \\
\end{alignat*}
$$

It can be shown that the test statistics (Durbin-Watson Statistics denoted by $d$) of the above test is between value of 0 and 4; And when $d$ is close to 2, we have no evidence that successive error term is correlated. 

$$
\begin{alignat*}{4}
&& d &= \frac {\sum_{i=2}^{n} (\epsilon_i-\epsilon_{i-1})^2} {\sum_{i}^{n} (\epsilon_i)^2} &&  \\
&&   &= 2(1-\hat{\rho}) &&\hat{\rho} \text{ is the estimate of correlation between successive residual}  \\
\end{alignat*}
$$

## Solution to Fix Violation of Independence Assumption

### Generalised Least Squares

If we know the correlation structure of the error term we could extend the Least Square method to Generalized Least Square (GLS) Method to the the regression.  Suppose $\Sigma$ is a matrix of correlation terms (Note $\Sigma$ here is not the summation operation), where the diagonal  elements $\sigma^2_n$ are the variance of the error term of the n-th error term and the off-diagonal elements $\sigma_{i,j}$ are the covariance between i-th and j-th error term.

$$
\begin{alignat*}{4}
&& \Sigma &=  \begin{pmatrix} 
                           \sigma^2_{1} ~~~ \sigma_{1,2} ~~ \cdots ~~~ \sigma_{1,n} \\
                           \sigma_{2,1} ~~~ \sigma^2_{2} ~~ \cdots ~~~ \sigma_{2,n}\\
                                          ~~~ \vdots  ~~ \vdots ~~ \ddots ~~~ \vdots \\
                           \sigma_{n,1} ~~~ \sigma_{n,2} ~~ \cdots ~~~ \sigma^2_{n}\\ 
                           \end{pmatrix} &&  \\
\end{alignat*}
$$

It can be shown that the parameter estimators, $\vec{\beta_{GLS}}$ of GLS is as follow:

$$
\begin{alignat*}{4}
&& \hat{\vec{\beta_{GLS}}}  &= (X^T\Sigma^{-1}X)^{-1}X^T\Sigma^{-1}\vec{y}  &&\text{Generalized Least Square assuming covariance, $\Sigma$, of error terms are known}\\
&& \hat{\vec{\beta}}  &= (X^TX)^{-1}X^T\vec{y}  &&\text{Compare to Least Square solution assuming error terms are independent}\\
\end{alignat*}
$$

### Time Series/Spatial Statistics

The Generalised Least Method assume all the entry in the covariance matrix $\Sigma$ is known, often time this is not the case.  Although we could estimate the values inside matrix $\Sigma$, the dimension of $\Sigma$ is the square of no. of data points in the data set, estimating each element in the matrix likely makes we have more parameters to estimate than the no. of data points.  In Time Series/Spatial Statistics there are methods/assumption we could make some of the terms in $\Sigma$ be zero making the estimation of $\vec{\beta}$ more feasible.


## 3. Violation of Constant Variance Assumption

In least square, we assumed the variance of the response measurements (or equivalently the error of each measurements) are of constant variance. i,e.

$$
\begin{alignat*}{4}
&& Var(y_i)         &= \sigma^2  && \text{for $i=1..n$}\\
&& Var(\epsilon_i)  &= \sigma^2  &&\\
&& Var(\vec{\epsilon}) &= \sigma^2 I_n &&\text{Or express in vector/matrix form where $I_n$ is the (nxn) identify matrix}\\ 
\\end{alignat*}
$$

It is known that if we use the residual $e$ as the estimator of the error terms $\hat{\epsilon}$ the variance of the error term estimator (residual) is: 

$$
\begin{alignat*}{4}
&& Var(\hat{\vec{\epsilon}}) &= Cov(\vec{e},\vec{e})  && \text{Variance of a random variable is the covariance by itself}\\
&&                           &= Cov([I-H]\vec{y},[I-H]\vec{y})  && \vec{e}=[I-H]\vec\{y} \text{, where $H$ is the hat matrix}\\
&&                           &= [I-H]Cov(\vec{y},\vec{y})[I-H]^T  && \text{$[I-H]$ is a constant matrix, so can be pulled out, squared then times the covariance}\\
&&                           &                                    && \text{note for scaler multiple of covariance $Cov(aX,bY)$, we have $abCov(X,Y)$}\\
&&                           &= [I-H]Var(\vec{y})[I-H]^T  && \\
&&                           &= [I-H]\sigma^2I[I-H]^T  &&\text{assume the variance of response is constant $\sigma^2$} \\
&&                           &= [I-H]\sigma^2[I-H]^T  && \\
&&                           &= \cdots  &&\text{some linear algebra simplification .... then we have..}  \\
&&                           &= \sigma^2[I-H]  &&\text{$[I-H]$ does not has a constant values along the diagonal,} \\
&&                           &                 &&\text{which means even we assume the error terms has a constant variance, the residual does not has a constant variance} \\
\end{alignat*}
$$

The above show that the residual variance will not be the same even the variance of the error term is constant.  However it can be shown that the difference of residual variance will be small if the variance of error term is constant, therefore the difference of residual variance can give some insight to tell whether the variance of error term is a constant or not.

### Residual vs Fitted Plot

<img src="https://github.com/chanchishing/Linear-Regression/blob/main/image/ResidualVsFittedValuePlot.png"  width="700" />

The left plot above shows the residual vary about the same amount for difference values of fitted values (constant spread of variability throughout different values of fitted values, except for some outliers), we could say the left set of data does not violate the constant variance assumption.

For the right plot above, there is a general increase in variability of residual as the fitted values increase (trumpet out to the right), therefore we could conclude that the variance of residual/error term is not constant.

### Residual vs Potential Predictor Plot

In general, if there is some non-random pattern in the Residual vs Potential Predictor Plot, it indicates that it may be worthwhile adding the predictor to the model.  In essence, you can think of the residuals on the y axis as a "new response," if a plot of the "new response" against a potential predictor shows a non-random pattern, it indicates that the predictor explains some of the remaining variability in the new (adjusted) response.

[Reference: Residual vs Potential Predictor Plot](https://online.stat.psu.edu/stat462/node/118/)

## Solution to Fix Violation of Constant Variance

### Transformation of the response

Sometimes a square-root or log transformation may help to stabilize the response/error variance. In addition if we think a predictor is left out of the model, we could include the predictor to stabilize the variance.

### Weighted/Generalized Least Squares

If we know the variance of error terms we could put the variance into the diagonal of $\Sigma$ co-variance matrix of Generalized Least Square discussed above to find the parameters of the predictors.  The R language lm() function provided a weight parameter to do weighted least square regression.   


## 4. Violation of Normality Assumption

We assume normality in hypothesize test and calculation of confidence interval (do  statistical inference) on Linear Regression, slight deviation from Normality is OK but if we have large deviation, statistical inference made on the model will be inaccurate.

### QQ Plot

<img src="https://github.com/chanchishing/Linear-Regression/blob/main/image/QQ.png"  width="800" />

QQ plot compare the quantile of residual against the quantile of the normal distribution. So if normality assumption is meet, the QQ plot will be approximately a straight line 

### Residual vs fitted plot

<img src="https://github.com/chanchishing/Linear-Regression/blob/main/image/ResidualVsFittedValuePlot(ViolatoinOfNormality).png"  width="800" />

If normality is meet we will see random scatter of residual equal to zero and won't too many outliner and should tapering-off above and below zero. 

### Shapior-Wilk test for normality

The null hypothesis of Shapior-Wilk test of normality is the data(residual) is come form a normal distribution vs the alternate that the data(residual) is not come from a normal distribution.  if the p-value of the test is small (i.e. there is evidence that the null hypothesis is violated), we have evidence that the data is not coming from a normal distribution.  One thing to note Shapior-Wilk test is sensitive to large data set.  Shapio-wilk test is easy to give a small p-value even if there is just a slight normality violation in a large data set.   

The R language provided a convenient function to do Shapio-wilk test which will return the p-value of the test.

```R
shapior.test()
```

## Solution to Fix Violation of Normality Assumption

### Transformation

Sometimes a square-root or log transformation may help make thins look more normal.

### Generalized linear models (GLMs)

Changing the regression model from (standard) Linear Regression model  to Generalized linear models (GLMs), which allows different distribution in the response in doing statistical inference.