## The Linear Regression Model

$$
\begin{alignat*}{4}
&&\vec{y} &= X \vec{\beta} + \vec{\epsilon} && \\
\end{alignat*}
$$

$$
\begin{alignat*}{7}
&&\vec{y} &= X & \vec{\beta} &+ &  \vec{\epsilon} &&\text{addition is commutative}\\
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

## Hat Matrix
Hat matrix, $H$, of Linear Regression is defined a

$$
H = X(X^TX)^{-1}X^{T}
$$