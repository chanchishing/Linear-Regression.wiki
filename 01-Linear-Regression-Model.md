# The Linear Regression Model

## Set up

To find $\vec{\beta}$ so that $X \vec{\beta^{\ }}$ as as close to $\vec{y}$ as possible for a linear relationship defined by:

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

- Linearity, the response variable can be represent by a linear equation.  For the case that a predictor is **perfectly correlated** to another predictor (or combination of multiple predictors).  There will be no unique solution for the parameters.  In that case the linear regression model is said to be **non-identifiable**.  If the predictors are very closely correlated, the solution of the parameters will have a very high variance, the parameter is sensitive to small change of values in $X$.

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

## Least Square

Since $\vec{\epsilon^{\ }}=\vec{y^{\ }} - X~\vec{\beta^{\ }}$ , the **S**um of the **S**quared **E**rrors (**SSR**) is be defined as:

$$
\begin{alignat*}{4}
&& \sum{\epsilon_i^2}  &= \vec{\epsilon}^T\vec{\epsilon}  &&= (\vec{y}- X\vec{\beta})^T(\vec{y}-X\vec{\beta}) \\
\end{alignat*}
$$

To find $\vec{\beta}$ so that $X\vec{\beta^{\ }}$ as as close to $\vec{y}$ as possible means we are looking for $\vec{\beta}$ that minimize the sum of the squared error:

$$
\begin{alignat*}{4}
&&arg\ \min_{\vec{\beta}} (\vec{y}- X\vec{\beta})^T(\vec{y}-X\vec{\beta}) && \\
\end{alignat*}
$$

Differentiating the SSR formula above with respect to $\vec{\beta}$ and setting to zero, it gives the below, commonly referred as the **Normal Equation**

$$
\begin{alignat*}{4}
&& X^TX\widehat{\vec{\beta}}  &= X^T\vec{y}  && \text{Normal Equation}\\
&& \widehat{\vec{\beta}}  &= (X^TX)^{-1}X^T\vec{y}  &&\text{Assume inverse of }X^TX\text{ exist}\\
\end{alignat*}
$$

The case that the inverse of $(X^TX)$ does not exist is referred as **non-identifiability** in Linear Regression and we won't have a solution for $\widehat{\vec{\beta}}$.  Non-identifiability occurs when some of predictors are collinearity related or a predictor is a scaler multiple of another predictor.

### The least square solution has the lowest variance among all unbiased estimator of $\vec{\beta}$

In the case the Linear Regression assumptions are met and the solution of $\widehat{\vec{\beta}}$ exists.  The **Gauss-Markov Theorem** proves $\widehat{\vec{\beta}}$ is the estimator with the lowest variance among all the unbiased estimators of $\vec{\beta}$.

### The least square solution is also MLE of $\beta$

Assuming $\widehat{\epsilon_i}~\overset{\text{iid}}{\sim}~N(0,\sigma^2)$, the least square estimator, $\widehat{\vec{\beta}}$, is also the Maximum Likelihood Estimator:

$$
\begin{alignat*}{4}
&& y_i &= \beta_0+\beta_1x_i+\cdots+\beta_px_p + \epsilon_i && \\
&& \widehat{\epsilon_i} &= \widehat{y_i} - (\widehat{\beta_0}+\widehat{\beta_1}x_i+\cdots+\widehat{\beta_p}x_p) && \\
&& \widehat{\epsilon_i}~\overset{\text{iid}}{\sim}~N(0,\sigma^2) &\Rightarrow \widehat{y_i}~\overset{\text{iid}}{\sim}~N(\beta_0+\beta_1x_i+\cdots+\beta_px_p,\sigma^2) && \text{by linear transformation of normal distribution}\\
\end{alignat*}
$$


$$
\begin{alignat*}{4}
&& f(y_i;\vec{\beta}) &= \frac{1} {\sqrt{2\pi\sigma^2}}exp(-\frac{1}{2\sigma^2}(y_i-\mu_i)^2)  && \text{marginal pdf of a $y_i$}\\
&&  &  && \text{and also note $\mu_i=\widehat{\beta_0}+\widehat{\beta_1}x_i+\cdots+\widehat{\beta_p}x_p$}\\
\\
&& f(\vec{y};\vec{\beta}) &= \prod_i^n \frac{1} {\sqrt{2\pi\sigma^2}}exp(-\frac{1}{2\sigma^2}(y_i-\mu_i)^2)  && \text{joint pdf of $y_i$}\\
&&  &=  (\sqrt{2\pi\sigma^2})^{-\frac{n} {2}}~exp(-\frac{1}{2\sigma^2} \sum_i^n (y_i-\mu_i)^2)  && \\
\\
&& l(\vec{\beta}) &= -\frac{n}{2}log(2\pi\sigma^2) - \frac {1} {2\sigma^2} \sum_i^n(y_i-\mu_i)^2   && \text{taking log of the joint pdf to get log likelihood function of $\vec{\beta}$}\\
&& & && \text{To find the MLE of $\vec{\beta}$ we need to maximize the loglikelihood function } \\
&& & && \text{$l(\vec{\beta})$, the first term the loglikelihood function is independent of $\vec{\beta}$}  \\
&& & && \text{and the 2nd term is $\frac{1} {2\sigma^2}$ times $(-\sum_i^n(y_i-\mu_i)^2)$ which,} \\
&& & && \text{$\frac{1} {2\sigma^2}$ is a +ve constant.  Therefore, we only need to maximize} \\ 
&& & && \text{$(-\sum_i^n(y_i-\mu_i)^2)$ to find the MLE or equivalently minimize} \\
&& & && \text{$(\sum_i^n(y_i-\mu_i)^2)$} \\
&& MLE(\vec{\beta})&=arg\ \min_{\vec{\beta}} \sum_i^n(y_i-\mu_i)^2) && \\ 
&&                 &=arg\ \min_{\vec{\beta}} (\vec{y}- X\vec{\beta})^T(\vec{y}-X\vec{\beta}) && \because \mu_i=\widehat{\beta_0}+\widehat{\beta_1}x_i+\cdots+\widehat{\beta_p}x_p \\
&&                 & && \text{same minimization formula of the least square} \\
\end{alignat*}
$$


### Hat Matrix and Projection
Hat matrix, $H$, of Linear Regression is defined as


$$
H = X(X^TX)^{-1}X^{T}
$$

From the Least Square set-up formula above, note after getting $\widehat{\vec{\beta}}$, we can use it to find the predicted value of $\vec{y}$, $\widehat{\vec{y}}$:
 
$$
\begin{alignat*}{4}
&& \widehat{\vec{y}}  &= X\widehat{\vec{\beta}}      &&\because~ \vec{y} = X\vec{\beta}\\
&&                &= X~(X^TX)^{-1}X^T\vec{y} &&\because~ \widehat{\vec{\beta}} = (X^TX)^{-1}X^T\vec{y}\\
&&                &= H\vec{y}                &&\because~ \text{definition of Hat matrix}\\
\end{alignat*}
$$

The Hat matrix, $H$, can be thought as the project matrix projecting observation $\vec{y}$ to the column space of X and the resulting projection  is $\widehat{\vec{y}}$ spaning in the column space of X. 

Since $H$ is also a project matrix, it is idempotent. i.e. H=HH, (A vector projection does not change if it is projected again using the same projection matrix, as it is already projected.)
  
(Reference: https://medium.com/@vladimirmikulik/why-linear-regression-is-a-projection-407d89fd9e3a)









