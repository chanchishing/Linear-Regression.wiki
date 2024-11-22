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

### Least Square

The quantity, residual, defined as difference between the predicted value and the actual values of the response variable i.e $residual_i=y_i-\vec{x_i}^T\vec{\hat{\beta}}$

To find $\vec{\beta}$ so that $X\vec{\beta}$ as as close to $\vec{y}$ as possible means we are looking for $\vec{\beta}$ that

Since $\vec{\epsilon}=\vec{y}- X\vec{\beta}$, the **S**um of the **S**quared **E**rrors (**SSR**) is be defined as:

$$
\begin{alignat*}{4}
&& \sum{\epsilon_i^2}  &= \vec{\epsilon}^T\vec{\epsilon}  &&= (\vec{y}- X\vec{\beta})^T(\vec{y}-X\vec{\beta}) \\
\end{alignat*}
$$


We define the best estimate of $\vec{\beta}$ as the one which minimize the sum of the squarred errors:

$$
\begin{alignat*}{4}
&&arg\ \min_{\vec{\beta}} \Vert \vec{y}-X\vec{\beta} \Vert &= (\vec{y}- X\vec{\beta})^T(\vec{y}-X\vec{\beta}) && \\
\end{alignat*}
$$


## Hat Matrix
Hat matrix, $H$, of Linear Regression is defined a

$$
H = X(X^TX)^{-1}X^{T}
$$