# The Linear Regression Model

## Sample Distribution of Least Square Parameter Estimator

We can view the Least Square Estimator as a random variable $\widehat{\vec{\beta}}$ if we resample form the population.  It can be shown that the distribution of the Least Square Parameter Estimator $\widehat{\vec{\beta}}$ is a multivariate normal distribution with expectation (mean) equal to $\vec{\beta}$ and variance $\sigma^2(X^TX)^{-1}$.  

$$
\begin{alignat*}{4}
&& \widehat{\vec{\beta}}  &\sim N(\vec{\beta},\sigma^2(X^TX)^{-1})  &&\\
\end{alignat*}
$$


Note the variance $\sigma^2(X^TX)^{-1}$ is a variance covariance matrix of dimension (p+1)x(p+1), where the diagonal element of the matrix is the variance of $\beta_i$ and the upper/lower triangle elements are the covariance between different $\beta$'s.  

## t-test on Regression Parameter 

### Hypothesis test of parameter $\beta_j$ using Sample Distribution of Least Square Estimator

With the Sample Distribution of Least Square Estimator we can construct hypothesis test on whether the value of $\beta_j$ is statistically significant to certain value $c$.  In particular, if we test if $c=0$ not, if there is no significant evidence that $\beta_j$ is not zero, it may be worthwhile to consider removing the corresponding $x_j$ predictor variable from the model.

Let's set up a two tailed test that the  null hypothesis is $\beta_j=c$, where $c=0$ and the alternative hypothesis is $\beta_j \ne c$

$$
\begin{alignat*}{4}
&& H_0:\beta_j=c &vs ~~H_1:\beta_j \ne c &&\text{ where }c=0\\
\end{alignat*}
$$

It can be shown that the test statistics of $\beta_j$ is as below and it follows the t-distribution with degree of freedom $(n-(p+1))$:

$$
\begin{alignat*}{4}
&& \frac {\widehat{\beta_j}-c} {\widehat{s.e.(\widehat{\beta_j})}} & \sim t(n-(p+1)) && \\
&& \frac {\widehat{\beta_j}} {\widehat{s.e.(\widehat{\beta_j})}} & \sim t(n-(p+1)) && \because c=0\\
\end{alignat*}
$$

Where the denominator term $\widehat{s.e.(\widehat{\beta_j})}$  is the **s**tandard **e**rror estimator of $\widehat{\beta_j}$ ;And it can be shown that the **s**tandard **e**rror estimator of $\widehat{\beta_j}$ is $\sqrt{{\left[\widehat{\sigma^2}{(X^TX)}^{-1}\right]}_{jj}}$

$$
\begin{alignat*}{4}
&& \cfrac {\widehat{\beta_j}} {\sqrt{{\left[\widehat{\sigma^2}{(X^TX)}^{-1}\right]}_{jj}}} &\sim t(n-(p+1)) && \\
\end{alignat*}
$$

we can get $\widehat{\sigma^2}$ from [RSS](../wiki/02-Coefficient-of-Determination-and-Sum-of-Squares#rss-residual-sum-of-squares), $\widehat{\sigma^2} = \cfrac{RSS} {n-(p+1)}$ 

The subscript $jj$ in ${\left[ \widehat{\sigma^2}{(X^TX)}^{-1}\right]}_{jj}$, denote taking the product of $\widehat{\sigma^2}$ with diagonal element from $(X^TX)^{-1}$ to estimate the variance of $\beta_j$.

### Statistically Significant vs Practical Significant

Statistical Significance indicates whether the results observed in a study are likely due to chance or if there's a real effect or relationship between variables. It's typically assessed using p-values or confidence intervals.  e.g. A result is statistically significant if it is unlikely to have occurred by chance alone, according to a predetermined threshold, often a p-value less than 0.05.  It depends heavily on the sample size. With a large enough sample, even very small effects can become statistically significant.

Practical Significance refers to the real-world importance or the magnitude of the effect. Here, the focus is on whether the effect size is large enough to be of value in a practical context, regardless of whether it's statistically significant.  Note an effect might not reach statistical significance due to small sample sizes but could still have practical importance if the effect size is considerable.

Statistical Significance and Practical Significance are related but distinct, and one does not directly imply the other. 

- A study might find a statistically significant result where the difference or effect is so minute that it doesn't matter in practice. For example, a new drug might lower blood pressure by a statistically significant amount, but if this reduction is only 0.5 mmHg, it might not be clinically significant.

- Sometimes an effect that has practical or clinical importance might not be statistically significant due to limitations like small sample sizes, however, the result might suggest a trend or an effect that could be significant with more data.

While statistical significance can inform us about the reliability of the result (i.e., not due to chance), it does not automatically confer practical importance. Conversely, an effect with potential practical significance might require further studies to achieve statistical confirmation. Both forms of significance should be considered when interpreting research findings for application in real-world scenarios.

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



## Partial F-test for Regression Model

To avoid the caveats for t-test on regression parameter, we can conduct **Partial F-test** on two regression model with different number of parameters to see which model is doing a better job.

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

In ```R```, the ```summary()``` function provides the overall F-test of a model. To conduct partial F-test, we needed to use the ```anova()``` function to compare two models. 

## Confidence Interval of parameter, $\widehat{\beta_j}$ and predicted response $\widehat{\vec{y}}$

_**Confidence interval of parameter estimator**_

- Two-tailed confidence interval of each element $\widehat{\beta_j}$ of $\widehat{\vec{\beta}}$ is:

$$
\begin{alignat*}{4}
&& &\widehat{\beta_j} \pm t_{(\frac{\alpha}{2},n-(p+1))} {\sqrt{{\left[\widehat{\sigma^2}{(X^TX)}^{-1}\right]}_{jj}}} && \text{where $j=0,1,\cdots,p$}\\
\end{alignat*}
$$

_**Confidence interval for the mean of the response**_

- Given a input row vector $\vec{x^\*}$ of value $(1,x_1^\*,x_2^\*,\cdots,x_p^\*)$ to find the response $\widehat{y}$ using the fitted model parameter $\widehat{\vec{\beta}}$, the two-tailed _confidence interval for the mean of the response_$\widehat{y}$ is:

$$
\begin{alignat*}{4}
&&  &\vec{y} \pm t_{(\frac{\alpha}{2},n-(p+1))} {\sqrt{{\widehat{\sigma^2}\vec{x^\*}{(X^TX)}^{-1}{\vec{x^\*}}^T}}} && \text{where $\widehat{\vec{y^\*}}=\vec{x^\*}\widehat{\vec{\beta}}$} \\
\end{alignat*}
$$

_**Prediction interval for the mean of the response**_

- Given a input row vector $\vec{x^\*}$ of value $(1,x_1^\*,x_2^\*,\cdots,x_p^\*)$ not used in **fitting/training of the model** to find the **predicted** response $\widehat{y^\*}$ using the fitted model parameter $\widehat{\vec{\beta}}$ taking into account of the **increased variability** of the (new) an individual data point observation does not always occurred at the mean, the two-tailed _prediction interval for the mean of the response_$\widehat{y^\*}$ is:


$$
\begin{alignat*}{4}
&&  &\vec{y^\*} \pm t_{(\frac{\alpha}{2},n-(p+1))} {\sqrt{{\widehat{\sigma^2} \left[\vec{x^\*}{(X^TX)}^{-1}{\vec{x^\*}}^T + 1 \right]}}} && \text{where $\widehat{\vec{y^\*}}=\vec{x^\*}\widehat{\vec{\beta}}$} \\
\end{alignat*}
$$

Ref: [Difference between Confidential and Prediction Interval](https://www.datacamp.com/blog/confidence-intervals-vs-prediction-intervals)


## Quantitive Extrapolation and Qualitative Extrapolation in Prediction

Extrapolation refers to making predictions outside the range of data the model (linear regression model or other models) was trained on. The key difference between *quantitative* and *qualitative* extrapolation lies in *how* and *why* we extend beyond the original training domain:

**Quantitative Extrapolation**  
- Involves extending the *existing numerical relationship* to values of the predictor(s) (e.g., \( x \)-values) that lie outside of the observed range.  
- Assumes that the same linear (or otherwise modeled) trend continues beyond the available data.  
- Example: You have data for monthly sales from January to December, and you use the same linear relationship to predict sales in the following January (i.e., outside your observed window). The model is being used in the same context, just pushed forward or backward in time (a purely *numerical* extension).

**Qualitative Extrapolation**  
- Involves predicting in a context or under conditions *qualitatively different* from those in the training data.  
- The underlying phenomena or relationships may not remain the same, and the linear model may no longer capture the correct causal or correlational patterns.  
- Example: You build a linear regression model to understand how temperature affects the yield of a chemical process within a certain range (say, 20°C to 80°C). Then you attempt to apply the same model to predict behavior at 200°C. Not only are you *numerically* outside the original temperature range, but the process may undergo phase changes or other chemical reactions at high temperatures (a *qualitative* change), invalidating the assumption that the original model was based on.

In practice, **quantitative extrapolation** can still be risky (because any model may fail far outside the training range), but **qualitative extrapolation** is generally more problematic. Once you move into entirely different operational conditions or regimes (where the underlying assumptions break), the model has little basis for reliably predicting outcomes.