## Collinearity

Collinearity in linear regression arise when the predictor variable in a linear regression model is co-related.  Recall the the normal equation in [Least Square](https://github.com/chanchishing/Linear-Regression/wiki/01-Linear-Regression-Model#least-square) solution.

$$
\begin{alignat*}{4}
&& X^TX\widehat{\vec{\beta}}  &= X^T\vec{y}  && \text{Normal Equation}\\
&& \widehat{\vec{\beta}}  &= (X^TX)^{-1}X^T\vec{y}  &&\text{Assume inverse of }X^TX\text{ exist}\\
\end{alignat*}
$$

We assume the inverse of $(X^TX)$ exists so as we could find the soltion of $\widehat{\beta}$.  If 