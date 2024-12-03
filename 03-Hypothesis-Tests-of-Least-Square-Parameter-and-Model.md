# The Linear Regression Model

## Sample Distribution of Least Square Parameter Estimator

We can view the Least Square Estimator as a random variable $\hat{\vec{\beta}}$ if we resample form the population.  It can be shown that the distribution of the Least Square Parameter Estimator $\hat{\vec{\beta}}$ is a multivariate normal distribution with expectation (mean) equal to $\vec{\beta}$ and variance $\sigma^2(X^TX)^{-1}$.  

$$
\begin{alignat*}{4}
&& \hat{\vec{\beta}}  &\sim N(\vec{\beta},\sigma^2(X^TX)^{-1})  &&\\
\end{alignat*}
$$


Note the variance $\sigma^2(X^TX)^{-1}$ is a variance covariance matrix of dimension (p+1)x(p+1), where the diagonal element of the matrix is the variance of $\beta_i$ and the upper/lower triangle elements are the covariance between different $\beta$'s.  

## t-test on Regression Parameter 

### Hypothesis test of parameter $\beta_j$ value using Sample Distribution of Least Square Estimator

With the Sample Distribution of Least Square Estimator we can construct hypothesis test on whether $\beta_j$ value is equal to $0$ or not. If there is no significant evidence that $\beta_j$ is not zero, it may be worthwhile to consider removing the corresponding $x_j$ predictor variable from the model.

Let's set up a two tailed test that the  null hypothesis is $\beta_j=c$, where $c=0$ and the alternative hypothesis is $\beta_j \ne c$

$$
\begin{alignat*}{4}
&& H_0:\beta_j=c &vs ~~H_1:\beta_j \ne c &&\text{ where }c=0\\
\end{alignat*}
$$

It can be shown that the test statistics of $\beta_j$ is as below and it follows the t-distribution with degree of freedom $(n-(p+1))$:

$$
\begin{alignat*}{4}
&& \frac {\hat{\beta_j}-c} {\widehat{s.e.(\hat{\beta_j})}} & \sim t(n-(p+1)) && \\
&& \frac {\hat{\beta_j}} {\widehat{s.e.(\hat{\beta_j})}} & \sim t(n-(p+1)) && \because c=0\\
\end{alignat*}
$$

Where the denominator term $\widehat{s.e.(\hat{\beta_j})}$  is the **s**tandard **e**rror estimator of $\hat{\beta_j}$ ;And it can be shown that the **s**tandard **e**rror estimator of $\hat{\beta_j}$ is $\sqrt{{\left[\hat{\sigma^2}{(X^TX)}^{-1}\right]}_{jj}}$

$$
\begin{alignat*}{4}
&& \cfrac {\hat{\beta_j}} {\sqrt{{\left[\hat{\sigma^2}{(X^TX)}^{-1}\right]}_{jj}}} &\sim t(n-(p+1)) && \\
\end{alignat*}
$$

we can get $\hat{\sigma^2}$ from [RSS](../wiki/02-Coefficient-of-Determination-and-Sum-of-Squares#rss-residual-sum-of-squares), $\hat{\sigma^2} = \cfrac{RSS} {n-(p+1)}$ 

The subscript $jj$ in ${\left[ \hat{\sigma^2}{(X^TX)}^{-1}\right]}_{jj}$, denote taking the product of $\hat{\sigma^2}$ with diagonal element from $(X^TX)^{-1}$ to estimate the variance of $\beta_j$.

### Caveat of t-test on parameter estimator

Running t-test for each of the $\beta$ in the regression model can be troublesome.  Note $\alpha$ of a hypothesis is the probability of committing Type 1 error.  The probability of committing 1 of more type I error of conducting $n$ t-test on $n$ parameter is:

$$
\begin{alignat*}{4}
&& P(\text{Commit 1 or more Type I error for n parameter}) &= 1 - P(\text{No error for n parameter}) && \\
&&  &= 1 - P(\text{No error for 1 parameter})^n && \because \text{Error of each parameter are iid}\\
&&  &= 1 - (1-\alpha)^n &&\because \text{Probability of commit}\\
&&  &                  &&~~~\text{Type I is } \alpha\\
&&  &= 1 - (1-0.05)^{10} && \text{For example, } \alpha=0.05~n=10\\
&&  &= 0.4 && \text{There is $40\\%$ chance that a least} \\
&&  &      && \text{1 of the 10 t-test is incorrect!} \\
\end{alignat*}
$$

## F-test for Regression Model

To avoid the caveats for t-test on regression parameter, we can conduct a F-test on two regression model with different number of parameters to see which model is doing a better job.

Let $\Omega$ be the "Full" model will all the $p$ numbers of predictors; And $\omega$ be the "Reduced" (simpler) with $q$ predictors, where $q \lt p$, which means $\omega$ is lesser no. of predictors than $\Omega$:

$$
\begin{alignat*}{4}
&& \Omega : Y_i  &= \beta_{0} + \beta_1x_{i,1} + \beta_1x_{i,2} + \cdots \cdots + \beta_px_{i,p}  && \\
&& \omega : Y_i  &= \beta_{0} + \beta_1x_{i,1} + \beta_1x_{i,2} + \cdots + \beta_qx_{i,q}  &&; q \lt p \\
\end{alignat*}
$$ 

Set up the null and alternative hypothesis as:

$$
\begin{alignat*}{4}
&& H_0:\text{The simpler model, $\omega$, IS sufficient to explain the variability of $Y$}  &vs && \\
&& H_1:\text{The simpler model, $\omega$, IS NOT sufficient to explain the variability of $Y$} &  && \\
\end{alignat*}
$$

It is found that the RSS of $\Omega$ and $\omega$ follow the F-Distribution in the follow manner:

$$
\begin{alignat*}{4}
&&\frac {~~ \frac{RSS_\omega-RSS_\Omega}{(p-q)} ~~} {~~~~ \frac{RSS_\Omega} {(n-(p+1))} ~~~~}  &\sim F(p-q,~n-(p+1)) && \\
\end{alignat*}
$$

If the F-test statistics is greater than certain critical value of significant level of $\alpha$ of $F-dist_{(p-q,~n-(p+1))}$, we reject $H_0$ in flavour of we need to look for a model more complicated than $\omega$ to explain the variability of $Y$.

The intuition of the F-test is, if the F-test statistics is small, it means there is not much difference between the $RSS_\omega$ and $RSS_\Omega$, which means the more complex "Full" model does not decrease the RSS (does not explain more of the variability) much even it has more predictors; in that case the simpler model $\omega$ is preferred over the more complex model $\Omega$. 

## Confidence Interval of parameter, $\hat{\beta_j}$ and predicted response $\hat{\vec{y}}$

_**Confidence interval of parameter estimator**_

- Two-tailed confidence interval of each element $\hat{\beta_j}$ of $\hat{\vec{\beta}}$ is:

$$
\begin{alignat*}{4}
&& &\hat{\beta_j} \pm t_{(\frac{\alpha}{2},n-(p+1))} {\sqrt{{\left[\hat{\sigma^2}{(X^TX)}^{-1}\right]}_{jj}}} && \text{where $j=0,1,\cdots,p$}\\
\end{alignat*}
$$

_**Confidence interval for the mean of the response**_

- Given a input row vector $\vec{x^\*}$ of value $(1,x_1^\*,x_2^\*,\cdots,x_p^\*)$ to find the response $\hat{y}$ using the fitted model parameter $\hat{\vec{\beta}}$, the two-tailed _confidence interval for the mean of the response_$\hat{y}$ is:

$$
\begin{alignat*}{4}
&&  &\vec{y} \pm t_{(\frac{\alpha}{2},n-(p+1))} {\sqrt{{\hat{\sigma^2}\vec{x^\*}{(X^TX)}^{-1}{\vec{x^\*}}^T}}} && \text{where $\hat{y}=\vec{x^\*}\hat{\vec{\beta}}$} \\
\end{alignat*}
$$

_**Prediction interval for the mean of the response**_

- Given a input row vector $\vec{x^\*}$ of value $(1,x_1^\*,x_2^\*,\cdots,x_p^\*)$ not used in **fitting/training of the model** to find the **predicted** response $\hat{y^\*}$ using the fitted model parameter $\hat{\vec{\beta}}$ taking into account of the **increased variability** of the (new) an individual data point observation does not always occurred at the mean, the two-tailed _prediction interval for the mean of the response_$\hat{y^\*}$ is:


$$
\begin{alignat*}{4}
&&  &\vec{y^\*} \pm t_{(\frac{\alpha}{2},n-(p+1))} {\sqrt{{\hat{\sigma^2} \left[\vec{x^\*}{(X^TX)}^{-1}{\vec{x^\*}}^T + 1 \right]}}} && \text{where $\hat{y^\*}=\vec{x^\*}\hat{\vec{\beta}}$} \\
\end{alignat*}
$$

Ref: [Difference between Confidential and Prediction Interval](https://www.datacamp.com/blog/confidence-intervals-vs-prediction-intervals)