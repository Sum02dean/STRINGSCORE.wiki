## Standard Logistic Regression
Since our task is binary classification we can approximate the functional relationship using a non-parametric logistic regression (LR) model. LR is given by a non-linear transformation applied to the outputs of simple linear regression.  Typically, in uni-variate cases the bias controls the intercept of the sigmoid curve, while theta controls the slope of the sigmoid curve. However, this interpretation suffers when features exceed 3-dimensions, resulting in a highly complex decision boundary consisting or decision hyperplane. For this reason, it is best to interpret the sigmoid transform of LR as a "squeezing" of the outputs of an unbounded linear regression into a probability space bounded in the interval [0,1].

Sigmoid function:

<img src=
"https://render.githubusercontent.com/render/math?math=\color{white}%5CLarge+%5Ctextstyle+%5Cbegin%7Balign%2A%7D%0A%5Csigma+%3D%5Cdfrac%7B1%7D%7B%5Cleft%28+1%2Be%5E%7B-x%7D%5Cright%29+%7D%0A%5Cend%7Balign%2A%7D%0A" 
alt="\begin{align*}
\sigma =\dfrac{1}{\left( 1+e^{-x}\right) }
\end{align*}
">

Sigmoid transform of linear regression outputs:

<img src=
"https://render.githubusercontent.com/render/math?math=\color{white}%5CLARGE+%5Cdisplaystyle+%5Cbegin%7Balign%2A%7D%0A%5Csum+%5E%7Bn%7D_%7Bi%3D1%7D%5Csigma+%5Cleft%28+%5Ctheta+_%7Bi%7Dx_%7Bi%7D%5Cright%29+%0A%5Cend%7Balign%2A%7D%0A" 
alt="\begin{align*}
\sum ^{n}_{i=1}\sigma \left( \theta _{i}x_{i}\right) 
\end{align*}
">

For the case of logistic regression the probability that a given observation belongs to the positive class can be written more generally as shown in the formula below. Here, the exponentiated terms is the sum of the bias term and the dot product between model parameters and input features of the linear regression (see **here** for a refresher on linear regression).

General LR formula:

<img src=
"https://render.githubusercontent.com/render/math?math=\color{white}%5CLarge+%5Ctextstyle+%5Cbegin%7Balign%2A%7D%0A%5CP%5Cleft%28y%3D1%7CX%5Cright%29+%3D%5Cdfrac%7B1%7D%7B1%2Be%5E%5Cleft%28%7B-%5Cbeta_%7B0%7D%2B%5Ctheta%5E%7BT%7DX%7D%5Cright%29+%7D%0A%5Cend%7Balign%2A%7D%0A" 
alt="\begin{align*}
\P\left(y=1|X\right) =\dfrac{1}{1+e^\left({-\beta_{0}+\theta^{T}X}\right) }
\end{align*}
">


## Bayesian Logistic Regression
The issue with standard logistic regression is the assumption that learned point estimates on parameters are sufficient to capture the functional associations in the data, regardless of any prior assumptions about that data. Bayesian LR addresses this caveat by introducing a prior distribution over model parameters based on informed domain knowledge and experience taken from observed data. By moving away from point estimates on model parameters, and instead thinking about parameters being drawn from probability distributions we are also able to reason about the uncertainty inherent in our predictions by assessing our posterior distribution statistics, namely the variance and mean. 

Why is this useful? It allows analysts to estimate the uncertainty for predictions when data is limited, when data is poorly distributed, or when data is corrupted by uncharacteristic noise - in such cases, we can rely more on our informed prior estimates. Therefore, rather than providing an uninformative simple point estimate based on maximum-likelihood estimation (MLE), we can instead generate a predictive distribution which provides intuitive confidence estimations (MLE: mean, uncertainty: S.D). Uncertainty estimation can also inform on strategies for minimizing the observed variance (uncertainty) in the collected data via the implementation of active learning pipelines. 

## Intractability of Bayesian LR
In order to perform probabilistic (Bayesian) LR it is required to normalize the prior probability (numerator) by integrating over the set of all possible parameters (denominator). Unfortunately taking this integral is intractable, this is because there are no closed form solution for products of sigmoids which is required for computing the integal.

<img src=
"https://render.githubusercontent.com/render/math?math=\color{white}%5CLarge+%5Cdisplaystyle+%5Cbegin%7Balign%2A%7D%0AP%5Cleft%28+y%7C+X%2Cw%5Cright%29+%3D%5Cdfrac%7Bp%5Cleft%28+w%7C+X%2Cy%5Cright%29+p%5Cleft%28+y%5Cright%29+%7D%7BP%5Cleft%28+w%7C+X%5Cright%29+%7D%0A%5Cend%7Balign%2A%7D%0A" 
alt="\begin{align*}
P\left( y| X,w\right) =\dfrac{p\left( w| X,y\right) p\left( y\right) }{P\left( w| X\right) }
\end{align*}
">

Forunately, instead of integrating we can instead perform monte-carlo sampling of the parameter space with probability proportional to the height of the posterior distribution. As the sample size approaches infinity or our search space reaches a stationarity, we can approximate the posterior distribution well. This means that we no longer need to worry about the denominator in our Bayesian LR model. 