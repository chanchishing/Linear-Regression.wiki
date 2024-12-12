## Violation of Linearity Assumption

### Fitted Vs Observed Value Plot
<img src="https://github.com/chanchishing/Linear-Regression/blob/main/image/FittedvsObservedValuesPlot.png"  width="700" />

If linearity is followed, the fitted and observed value will approx. equal and will scatter around a straight line of fitted value=observed value in the fitted and observed value plot as show on the left above.  The right diagram that the fitted and observed value does not follow a general pattern of a straight line of fitted value=observed value.  

### Residual Vs Predicted Value Plot
<img src="https://github.com/chanchishing/Linear-Regression/blob/main/image/ResidualsvsPredictedValuePlot.png"  width="700" />

If linearity is followed, the mean of the residue predicted value will be zero therefore the Residual Vs Predicted Value Plot will scatter evenly above and below zero for all different predicted values as the left chart above.  The right chart is based on a data set not following linearity indicates that some regions (predicted value smaller than 0 and greater than 2) the residual is above zero and some region (0 < predicted value < 2)is below zero. 


## Violation of Independence Assumption

Special attention needed the to be pay on below methods, these method could only detect correlation of of adjacent (neighboring) data point and therefore is dependent on the ordering of data, in real situation the correlation may not be on adjacent index. 

### Residual Vs Index Plot
<img src="https://github.com/chanchishing/Linear-Regression/blob/main/image/ResidualsvsIndexPlot.png"  width="700" />

Detect ordering of data that reveal a correlation structure (spatially or temporally) by plotting the residual against the index/time (ordering) of data.    For example the above plot show some periodic structure (as illustrated in the right plot the residual increase then decrease periodically) of the residual as we move along the index/time of data point.  This indicates a violation of the assumption the independence assumption.

### Successive Residual Plot.png
<img src="https://github.com/chanchishing/Linear-Regression/blob/main/image/SuccessiveResidualPlot.png"  width="700" />

The successive residual plot plot the a residual ($\hat{\epsilon_i}$) against the next residual behind it ($\hat{\epsilon_i+1}$).  The example above shows that ($\hat{\epsilon_i}$) and ($\hat{\epsilon_i+1}$) are positively correlated, therefore violating the independence assumption.

### Durbin-Watson test

Let's assume the error term of a data point is $\epsilon_i$ and it is related the previous error term $\epsilon_{i-1}$in the follow way.  And the strength of the relation is governed by the value of $\rho$ (which is the correlation between successive residual) plus some normal randomness, so we have:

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

If we know the correlation strucute of the error term we could extend the Least Square method to Generalized Least Square Method to the the regression.  Suppose $\Sigma$ is a matrix of correlation terms (Note $\Sigma$ here is not the summation operation).

$$
  \begin{alignat*}{5}
        ~~~~\vec{y}          &=& ~~~~~~~~~~~~~~~~~~~~~~~~~ X                  & ~~~~~ \vec{\beta} & + & ~~~~~ \vec{\epsilon} &\\
        \begin{pmatrix}
           y_{1} \\
           y_{2} \\
           \vdots \\
           y_{n}
         \end{pmatrix} &=& \begin{pmatrix} 
                           1 ~~~ x_{1,1} ~~~ x_{1,2} ~~ \cdots ~~~ x_{1,p} \\
                           1 ~~~ x_{2,1} ~~~ x_{2,2} ~~ \cdots ~~~ x_{2,p}\\
                           ~ \vdots  ~~~ \vdots  ~~ \vdots ~~ \ddots ~~~ \vdots \\
                           1 ~~~ x_{n,1} ~~~ x_{n,2} ~~ \cdots ~~~ x_{n,p}\\ 
                           \end{pmatrix}    & \begin{pmatrix}
                                                  \beta_{0} \\
                                                  \beta_{1} \\
                                                  \vdots \\
                                                  \beta_{p}
                                               \end{pmatrix} & + &  \begin{pmatrix}
                                                                       \epsilon_{0} \\
                                                                       \epsilon_{1} \\
                                                                       \vdots \\
                                                                       \epsilon_{p}
                                                                     \end{pmatrix} & \\
  \end{alignat*}
$$


$$
\begin{alignat*}{4}
&& \Sigma &=  \begin{pmatrix} 
                           1 ~~~ x_{1,1} ~~~ x_{1,2} ~~ \cdots ~~~ x_{1,p} \\
                           1 ~~~ x_{2,1} ~~~ x_{2,2} ~~ \cdots ~~~ x_{2,p}\\
                           ~ \vdots  ~~~ \vdots  ~~ \vdots ~~ \ddots ~~~ \vdots \\
                           1 ~~~ x_{n,1} ~~~ x_{n,2} ~~ \cdots ~~~ x_{n,p}\\ 
                           \end{pmatrix} &&  \\
\end{alignat*}
$$

