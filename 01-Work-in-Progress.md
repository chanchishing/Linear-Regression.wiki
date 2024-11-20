## The Linear Regression Model

$$
\begin{alignat*}{4}
&&\vec{y} &= X \vec{\beta} + \vec{\epsilon} && \\
\end{alignat*}
$$

$$
\begin{alignat*}{7}
&&\vec{y} &= X & \vec{\beta} &+ &  \vec{\epsilon} && \\
\end{alignat*}
$$


$$
\begin{pmatrix} 
y_1  \\ 
y_2  \\ 
\vdots \\
y_n  
\end{pmatrix} 
$$

$$
  \begin{align}
    y &= \begin{bmatrix}
           x_{1} \\
           x_{2} \\
           \vdots \\
           x_{m}
         \end{bmatrix}
  \end{align}
$$

$$
  \begin{alignat*}{3}
        y             &=& X                  & \vec{\beta} &\\
        \begin{pmatrix}
           y_{1} \\
           y_{2} \\
           \vdots \\
           y_{n}
         \end{pmatrix} &=& \begin{pmatrix} 
                           1 \ \ x_{1,1} \ \ x_{1,2}  \\
                           1 \ \ x_{2,1} \ \ x_{2,2} \\
                           \ \vdots       \\
                           1 \ \ x_{n,1} \ \ x_{n,2} \\ 
                           \end{pmatrix}    & \begin{pmatrix}
                                                  \beta_{0} \\
                                                  \beta_{1} \\
                                                  \vdots \\
                                                  \beta_{p}
                                               \end{pmatrix} &
  \end{alignat*}
$$

## Hat Matrix
Hat matrix, $H$, of Linear Regression is defined a

$$
H = X(X^TX)^{-1}X^{T}
$$