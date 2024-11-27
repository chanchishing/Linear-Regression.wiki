## The Linear Regression Model

### Set up

To find $\vec{\beta}$ so that $X\vec{\beta}$ as as close to $\vec{y}$ as possible for a linear relationship defined by:

$$
\begin{alignat*}{4}
&&\vec{y} &= X \vec{\beta} + \vec{\epsilon} && \text{where}\\
\end{alignat*}
$$

- $\vec{y}$ contains the measured (observed) of the response variable, we make $n$ observation
- $X$, often refer as the Design Matrix.  It contains the measured (observed) values of the predictor variables with the first column all set to $1$.  Assuming there is $p$ predictor variable we made $n$ observation, the Design Matrix is a $n$ x $(p+1)$ matrix  
- $\vec{\beta}$ contains the parameters (weight) of each predictor variable and the intercept $\beta_0$ 
- $\vec{\epsilon}$ contains the (random) error term that associated with each observation 


Expand out the above matrix and vectors the equation can be written as 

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

### Model Assumptions

For a Linear Regress Model to be (usable) accurate, the below assumptions should (generally) be met in the decreasing order of importance.

- Linearity, the response variable can be represent by a linear equation

$$
\begin{alignat*}{4}
&&\vec{y} &= X \vec{\beta} + \vec{\epsilon} && \\
\end{alignat*}
$$

- Independence, each observation $y_i$ is independent (therefore the error $\epsilon_i$ captured between observations are also independent).  i.e.  

$$
\begin{alignat*}{4}
&&Cov(y_i,y_j) &= 0  && \text{where } i \ne j\\
&&Cov(\epsilon_i,\epsilon_j) &= 0  && \text{where } i \ne j\\
\end{alignat*}
$$


- Homoscedasticity (constant variance), variance of observation, captured error is the same (a constant)

$$
\begin{alignat*}{4}
&&Var(y_i) &= \sigma^2  && \text{For all } i \text{.  Note: there is no subscript for } \sigma,\ \sigma \text{ is the same for all } i\\
&&Var(\epsilon_i) &= \sigma^2  && \\
\end{alignat*}
$$

- Expectation of error, $\epsilon_i$, is zero 

$$
\begin{alignat*}{4}
&&E(\epsilon_i) &=0 && \\
\end{alignat*}
$$
 

- Normality, observed response is independent and identically normally distributed

$$
\begin{alignat*}{4}
&&y_i &\overset{\text{iid}}{\sim} (\beta_0+\beta_1x_1+\beta_2x_2+\cdots+\beta_px_p~,\sigma^2)  && \\
\end{alignat*}
$$

### Least Square

Since $\vec{\epsilon}=\vec{y}- X\vec{\beta}$, the **S**um of the **S**quared **E**rrors (**SSR**) is be defined as:

$$
\begin{alignat*}{4}
&& \sum{\epsilon_i^2}  &= \vec{\epsilon}^T\vec{\epsilon}  &&= (\vec{y}- X\vec{\beta})^T(\vec{y}-X\vec{\beta}) \\
\end{alignat*}
$$

To find $\vec{\beta}$ so that $X\vec{\beta}$ as as close to $\vec{y}$ as possible means we are looking for $\vec{\beta}$ that minimize the sum of the squared error:

$$
\begin{alignat*}{4}
&&arg\ \min_{\vec{\beta}} (\vec{y}- X\vec{\beta})^T(\vec{y}-X\vec{\beta}) && \\
\end{alignat*}
$$

Differentiating the SSR formula above with respect to $\vec{\beta}$ and setting to zero, it gives the below, commonly referred as the **Normal Equation**

$$
\begin{alignat*}{4}
&& X^TX\hat{\vec{\beta}}  &= X^T\vec{y}  && \text{Normal Equation}\\
&& \hat{\vec{\beta}}  &= (X^TX)^{-1}X^T\vec{y}  &&\text{Assume inverse of }X^TX\text{ exist}\\
\end{alignat*}
$$

The case that the inverse of $(X^TX)$ does not exist is referred as **non-identifiability** in Linear Regression and we won't have a solution for $\hat{vec{beta}}$.  Non-identifiability occurs when some of predictors are collinearity related or a predictor is a scaler multiple of another predictor.

### Hat Matrix and Projection
Hat matrix, $H$, of Linear Regression is defined as


$$
H = X(X^TX)^{-1}X^{T}
$$

From the Least Square set-up formula above, note after getting $\hat{\vec{\beta}}$, we can use it to find the predicted value of $\vec{y}$, $\hat{\vec{y}}$:
 
$$
\begin{alignat*}{4}
&& \hat{\vec{y}}  &= X\hat{\vec{\beta}}      &&\because~ \vec{y} = X\vec{\beta}\\
&&                &= X~(X^TX)^{-1}X^T\vec{y} &&\because~ \hat{\vec{\beta}} = (X^TX)^{-1}X^T\vec{y}\\
&&                &= H\vec{y}                &&\because~ \text{definition of Hat matrix}\\
\end{alignat*}
$$

The Hat matrix, $H$, can be thought as the project matrix projecting observation $\vec{y}$ to the column space of X and the resulting projection  is $\hat{\vec{y}}$ spaning in the column space of X. 

Since $H$ is also a project matrix, it is idempotent. i.e. H=HH, (A vector projection does not change if it is projected again using the same projection matrix, as it is already projected.)
  
(Reference: https://medium.com/@vladimirmikulik/why-linear-regression-is-a-projection-407d89fd9e3a)


### Sample Distribution of Least Square Estimator

We can view the Least Square Estimator as a random variable $\hat{\vec{\beta}}$ if we resample form the population.  It can be shown that the distribution of the Least Square Parameter Estimator $\hat{\vec{\beta}}$ is a multivariate normal distribution with expectation (mean) equal to $\vec{\beta}$ and variance $\sigma^2(X^TX)^{-1}$.  

$$
\begin{alignat*}{4}
&& \hat{\vec{\beta}}  &\sim N(\vec{\beta},\sigma^2(X^TX)^{-1})  &&\\
\end{alignat*}
$$


Note the variance $\sigma^2(X^TX)^{-1}$ is a variance covariance matrix of dimension (p+1)x(p+1), where the diagonal element of the matrix is the variance of $\beta_i$ and the upper/lower triangle elements are the covariance between different $\beta$'s.  

### Hypothesis test of Least Square parameter $\beta_j$ value using Sample Distribution of Least Square Estimator

With the Sample Distribution of Least Square Estimator we can construct hypothesis test on whether $\beta_j$ value is equal to $0$ or not. If there is no significant evidence that $\beta_j$ is not zero, it may be worthwhile to consider removing the corresponding $x_j$ predictor variable from the model.

Let's set up a two tailed test that the  null hypothesis is $\beta_j=c$, where $c=0$ and the alternative hypothesis is $\beta_j \ne c$

$$
\begin{alignat*}{4}
&& H_0:\beta_j=c &vs ~~H_1:\beta_j \ne c &&\text{ where }c=0\\
\end{alignat*}
$$

It can be shown that the test statistics of $\beta_j$ is as follow and it follows the t-distribution with degree of freedom $(n-(p+1))$:

$$
\begin{alignat*}{4}
&& \frac {\hat{\beta_j}-c} {\widehat{std.\ error(\hat{\beta_j})}} & \sim t(n-(p+1)) &&\\
&& & \text{where the expression } \widehat{std.\ error(\hat{\beta_j})} \text{ is the standard error estimator of }\hat{\beta_j} \\
&& & \text{And the standard error estimator of } \hat{\beta_j} \text{ is} \\
&& \widehat{std.\ error(\hat{\beta_j})} &= \sqrt{[\hat{\sigma^2}{(X^TX)}_{jj}^{-1}]} &&\\
\end{alignat*}
$$

$$
\begin{alignat*}{4}
&& \frac {\hat{\beta_j}-c} {\widehat{std.\ error(\hat{\beta_j})}} & \sim t(n-(p+1)) && \text{where the expression } \widehat{std.\ error(\hat{\beta_j})} \text{ is the standard error estimator of }\hat{\beta_j}\\
\end{alignat*}
$$

And the standard error estimator of $\hat{\beta_j}$ is $\widehat{std.\ error(\hat{\beta_j})} = \sqrt{[\hat{\sigma^2}{(X^TX)}_{jj}^{-1}]}$

$$
\begin{alignat*}{4}
&& \widehat{std.\ error(\hat{\beta_j})} &= \sqrt{[\hat{\sigma^2}{(X^TX)}_{jj}^{-1}]} &&\\
\end{alignat*}
$$

$$
\begin{alignat*}{4}
&& \frac {\hat{\beta_j}-c} {\sqrt{[\hat{\sigma^2}{(X^TX)}_{jj}^{-1}]}} &\sim t(n-(p+1)) && \\
\end{alignat*}
$$






