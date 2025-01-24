## Model Selection

To decide what predictors to be include in the linear regression model to avoid underfit (too simple) and overfit (too complex), which in both cases undermines the predictive and explanatory power of the model.  There are two major categories of method of model selection:

* Testing based methods(F-test,t-test): backward elimination, forward selection and stepwise regression

* Criterion-based methods: AIC, BIC, adjusted $R^2$

* Mean squared prediction error (MSPE)

### Testing based methods
Testing based methods based on [hypothesis test (t-test,F-test of linear regression)](https://github.com/chanchishing/Linear-Regression/wiki/03-Hypothesis-Tests-of-Least-Square-Parameter-and-Model)

**a. Backward Elimination**

1. Start with the full model, and remove the predictor with the hightest t-test p-value greater than $\alpha_0$.

2. Refit the model with the remaining predictors and repeat step 1 until all predictors are significant (less than $\alpha_0$).


**b. Forward Selection**

1. Start with all possible simple linear regression models. 

2. Pick the one that is best (e.g. the model that the newly added predictor has the lowest t-test p-value and the overall F-test p-value of the model is below $\alpha_0$)

3. Repeat step 1-2 by adding a new predictor to the picked model until the newly added predictor's t-test p-value is greater than $\alpha_0$

**c. Bi-directional Stepewise Regression**

In stepwise regression, at each stage we allow for any variable to be added or removed (sort of like the combination of forward selection and backward combination).  There are different variations on how this addition/removal of predictor may be done.

In R, we cause ```update()``` function to carry out these procedure to add/remove predictors to a fitted liner regression model

**Shortfalls of Testing Based Methods**

Testing based methods are not great methods as these method does not actually balance between overfit and underfit.  

Testing based methods does not necessarily give the "optimal" model in any mathematical/statistical sense as not all the permutations and combinations of predictors are explored;  

These methods also overstate the importance of remaining predictors;

These methods and are not directly related to the prediction or explanation

The selected models sometimes smaller than the optimal model for prediction.

Given all these shortfalls, these methods are often used due to it is easy to use.


## Criterion-based methods: AIC, BIC, adjusted $R^2$

Assume the universal true relationship function $f(x_{true})$ of the response and $x_{true}$ represent the universal true set of predictor that predicts the response.

To find $f(x_{true})$, we come up with  $n$ different models, $g_n(x)'s$ to model the behavior of as close to $f(x_{true})$ as possible.  The parameter space of each the $g_n()'s$ can be different as we don't know the real true elements of the universal true set, $x_{true}$ of $f(x_{true})$.

It is just to say that each of these $g_n()$ will have different parameter set.  Such as $g_1(x),g_2(x),g_3(x^*),g_4(x^\uparrow), \cdots,g_n(x^!)$.  And the best module, would be the $g_n(x)$ that is closet to $f(x)$.  (The $g_n(x)$ has the minimal distance to $f(x)$ is the best model.) 


### Akaike Information Criterion (AIC)

It turn out we can write out the distance between $g_n(x)$ and $f(x)$ as follow ($D_{KL}$ namely the Kullback-Leibler distance)

$$
\begin{alignat*}{4}
&& D_{KL}(f,g) &=  \int f(x)~log(\dfrac{f(x)} {g(x;\beta)})~dx  &&\text{where $g$ is parametrized by $\beta$}\\
&&             &=  \int f(x)~log(f(x))~dx - \int f(x)log({g(x;\beta)})~dx  &&\\
\end{alignat*}
$$

We cannot calculate $D_{KL}$ directly as we do not know $f(x)$ and $\beta$, in order to process let's estimate $\beta$ and plug the estimator into the equation

$$
\begin{alignat*}{4}
&& D_{KL}(f,g) &=  \int f(x)~log(f(x))~dx - \int f(x)~log({g(x;\widehat{\beta})})~dx && \text{plug in estimator of $\beta$, $\widehat{\beta}$, as $\beta$}\\
\end{alignat*}
$$

Note the we want to find the $g()$ among all the $g_n()$ that has the smallest the distance from $f(x)$ and the first term above does not depend on $g()$, so we can just pick the $g()$ that has the largest value and ignore the first term.

It can be shown that the second integral term of the $D_{KL}(f,g)$ can be estimated by the following equation 

$$
\begin{alignat*}{4}
&& -\int f(x)~log({g(x;\widehat{\beta})})~dx &\approx - log(L(\widehat{\beta})) + (p+1) + C && \\
&& & \text{where $L(\widehat{\beta})$ is the likelihood function of $g$ evaluated at the value of the estimator $\widehat{\beta}$} && \\
&& & \text{\quad\quad\quad $p$ is the number of predictors in the model $g$} && \\
&& & \text{\quad\quad\quad $C$ is a constant independent of $g$, which can also} && \\
&& & \text{\quad\quad\quad\quad be dropped with the same reason of ignoring the first term of $D_{KL}(f,g)$} && \\
\end{alignat*}
$$

The Akaike Information Criterion (AIC) of a model $g$ is based on the above and defined as
 
$$
\begin{alignat*}{4}
&& AIC(g(x;\widehat{\beta})) &= 2(p+1) - 2log(L(\widehat{\beta})) && \\
\end{alignat*}
$$

In general we are looking for model that the AIC value is low.  Since AIC will become large when the no. of parameter increase ($p$ become large) and decrease when the goodness of fit improve(larger likelihood $log(L(\widehat{\beta}))$ ).   

The above AIC derivation does not assume what model that $g$ is based on, it is applicable to any modles such as Linear Regression Model, Generalized Linear Model, non-Linear Models.  For the AIC **specific to Least Square model**, it can be shown that the second term of the AIC is as below using the MLE of $\beta$ and $\sigma^2$ of Linear Regression Model:

$$
\begin{alignat*}{4}
&& -2log(L(\widehat{\beta})) &= [n+n~log(2\pi)] + n~log(\frac {RSS} {n}) && \\
&& &\text{note the term $[n+n~log(2\pi)]$ is independent of $g()$, it is a constant if we use the same dataset to fit into} && \\
&& &\text{different $g()$'s, therefore the term $[n+n~log(2\pi)]$ can be ignored, if we just want to use AIC as a metrics}  && \\
&& &\text{to compare distance of $g()'s$ to $f(x)$} && \\
\end{alignat*}
$$

Therefore the AIC of a Linear Regression model can be reduced to:

$$
\begin{alignat*}{4}
&& AIC(g(x;\widehat{\beta}))_{linear\ regression} &= 2(p+1) + n~log(\frac {RSS} {n})  && \\
&&  &\text{A small RSS means the model can explain more of the variability of the data, so if we add an} \\
&&  &\text{additional parameter to a model and the RSS decrease to a extend that reduce the AIC it is}&& \\
&&  &\text{ worth to add the additional parameter.}&& \\
\end{alignat*}
$$ 


### Bayesian Information Criterion (BIC)

Bayesian statisticians derive a different metrics to measure model performance of model with different set of parameters using on the Bayes theorem (using prior believes).  And the method is named as Bayesian Information Criterion.  It can be shown that the BIC will have a probability of 1 to chose the true model, $f(x)$, if it is among the $g_n()$ under consideration when $n\to\infty$ .

$$
\begin{alignat*}{4}
&& BIC(g(x;\widehat{\beta})) &= log(n)(p+1) - 2~log(L(\widehat\{\beta}))  && \\
\end{alignat*}
$$ 

Compare the BIC formula to the AIC, the only difference is in the first term, the BIC is $log(n)(p+1)$ and the AIC is $2(p+1)$.  When compare to AIC, the BIC assign a bigger penalty on the number of predictor when the no. of row, $n$, is greater than 8 ($log(8)=2.08$).

### Adjusted $R^2$

A bigger $R^2$ ([Coefficient of Determination](https://github.com/chanchishing/Linear-Regression/wiki/02-Coefficient-of-Determination-and-Sum-of-Squares#coefficient-of-determination-r2)) of a linear regression means it better explain the variability of data **but** it also always increase with the number of predictor, so it cannot be use directly to compare models with different numbers of predictors.

The intitution that $R^2$ is always bigger for a larger model is:

$$
\begin{alignat*}{4}
&&R^2 &= 1 - \frac{RSS} {TSS} && \text{TSS is constant of the same dataset, therefore $R^2$ increase if RSS decrease }\\
\end{alignat*}
$$

Let $RSS_{reduce}$ and $RSS_{full}$ be the RSS of a reduced model (1 parameter) and a full model (2 parameter) respectively.

$$
\begin{alignat*}{4}
&&RSS_{reduce} &= \sum\limits_{i=0}^n {(Y_i - \beta_0 - \beta_1x_{i,1})}^2&& \\
&&RSS_{full} &= \sum\limits_{i=0}^n {(Y_i - \beta_0 - \beta_1x_{i,1} - \beta_2x_{i,2})}^2&& \\
\end{alignat*}
$$

Let $\widehat{\beta_0}$ and $\widehat{\beta_1}$ be the solution of the reduced model and we plug the solution to both the RSS formula of the reduced and full model and set value of other $\beta$'s in the full model to zero, they will have the same value: 

$$
\begin{alignat*}{4}
&&\sum\limits_{i=0}^n {(Y_i - \widehat{\beta_0} - \widehat{\beta_1}x_{i,1})}^2 &= \sum\limits_{i=0}^n {(Y_i -   \widehat{\beta_0} - \widehat{\beta_1}x_{i,1} - 0x_{i,2})}^2&& \\
&& & &&\\
&& & &&\\
\\
&& RSS_{reduce}(\beta's=solution) &= RSS_{full} (\text{use reduced model solution, other parameter set to zero})&&
\end{alignat*}
$$

Since the least square solution is to find $\beta$'s that gives the smallest RSS, the solution of the $RSS_{full}$ must be smaller (or equal) to $RSS_{reduce}(\beta's=solution)$, therefore $R^2$ of a model with more parameter is always larger (or equal to) than that of a smaller model.

The adjusted $R^2$, $R^2_{adjusted}$ adjusted the $R^2$ by the the degrees of freedom of RSS and TSS respectively, which depends on the no. of parameters and the size of the dataset, the adjusted $R^2$ is defined as below:

$$
\begin{alignat*}{4}
&&R^2_{adjusted} &= 1 - \dfrac{~~~~~\dfrac{RSS}{(n-(p+1)}~~~~~} {\dfrac{TSS}{(n-1)}} 
&& \\
&& &= 1 - (\dfrac{RSS} {TSS })~(\dfrac{n-1}{n-p-1}) && \\
\\
&& &\text{As discussed above increase $p$ will increase RSS, if we add a parameter ($p+1$), to the model} && \\
&& &\text{and the resultant increase in RSS is big enough to offset the increase in $p$, giving an overall} &&\\
&& &\text{value increase of $R^2_{adjusted}$ then it is justify to add the new parameter.} && \\
\end{alignat*}
$$

### Mean Squared Prediction Error (MSPE)

If we have the solution of a fitted model, we can predict value of response $\widehat{\beta^\*}$ of new data (new observation) $X^\*$ using the solution of least square $\widehat{\beta}$

$$
\begin{alignat*}{4}
&&\widehat{y} &= X~\widehat{\beta} && \text{solution of least square}\\
&&\widehat{y^\*} &= X^\*~\widehat{\beta} && \text{plug in new observation $X^\*$ and predict the response $\widehat{y^\*}$} \\
\end{alignat*}
$$

If we split the full dataset into training dataet and test dataset as $X$ and $X^\*$ set respectively, we can calculate the Mean Squared Prediction Error (MSPE) of the model of the test dataset , as we know the difference between the true value $y^\*$ and the predicted value $\widehat{y^\*}$.

$$
\begin{alignat*}{4}
&&MSPE &= \frac{1} {k} \sum_i^k (y_i^\* - \widehat{y_i^\*})^2 && \text{$k$ is the size of the test dataset}\\
&&     &= \frac{1} {k} \sum_i^k (y_i^\* - x_i^\*\widehat{\beta})^2 && \\
\end{alignat*}
$$

So that we could use MSPE to compare model with different regression parameters using the same training/test data split (say 80/20 split), the model with the lowest MSPE will be the best model.