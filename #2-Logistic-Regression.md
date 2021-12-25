Since our task is binary classification we can approximate the functional relationship using a non-parametric logistic regression (LR) model. LR is given by a non-linear transformation applied to a linear transform applied to a system of linear equations:

<img src=
"https://render.githubusercontent.com/render/math?math=\color{white}%5CLarge+%5Ctextstyle+%5Cbegin%7Balign%2A%7D%0A%5Csigma+%3D%5Cdfrac%7B1%7D%7B%5Cleft%28+1%2Be%5E%7B-x%7D%5Cright%29+%7D%0A%5Cend%7Balign%2A%7D%0A" 
alt="\begin{align*}
\sigma =\dfrac{1}{\left( 1+e^{-x}\right) }
\end{align*}
">

<img src=
"https://render.githubusercontent.com/render/math?math=\color{white}%5CLARGE+%5Cdisplaystyle+%5Cbegin%7Balign%2A%7D%0A%5Csum+%5E%7Bn%7D_%7Bi%3D1%7D%5Csigma+%5Cleft%28+%5Ctheta+_%7Bi%7Dx_%7Bi%7D%5Cright%29+%0A%5Cend%7Balign%2A%7D%0A" 
alt="\begin{align*}
\sum ^{n}_{i=1}\sigma \left( \theta _{i}x_{i}\right) 
\end{align*}
">

For the case of logistic regression the probability that any given observation belongs to the positive class can be written more generally as shown in the formula below. Here, the exponentiated terms are the bias and the summation over weighted coefficients of the linear regression component. Typically in a uni-variate case the bias controls the intercept and theta controls the slope of the sigmoid curve however this interpretation suffers beyond 3-dimensional input spaces as the decision boundary becomes a complex non-linear hyper-surface. For this reason it is best to interpret from the outputs of LR as a "squeezing" of an unbounded linear function into a probability space bounded in the interval [0,1].

<img src=
"https://render.githubusercontent.com/render/math?math=\color{white}%5CLarge+%5Ctextstyle+%5Cbegin%7Balign%2A%7D%0A%5CP%5Cleft%28y%3D1%7CX%5Cright%29+%3D%5Cdfrac%7B1%7D%7B1%2Be%5E%5Cleft%28%7B-%5Cbeta_%7B0%7D%2B%5Ctheta%5E%7BT%7DX%7D%5Cright%29+%7D%0A%5Cend%7Balign%2A%7D%0A" 
alt="\begin{align*}
\P\left(y=1|X\right) =\dfrac{1}{1+e^\left({-\beta_{0}+\theta^{T}X}\right) }
\end{align*}
">








