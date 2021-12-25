Since our task is binary classification we can approximate the functional relationship using a non-parametric logistic regression function. Logistic regression is given by a non-linear transformation applied to a linear function g(f(x)) where g(.) the non-linear transform is chosen as a sigmoid σ:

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

However
