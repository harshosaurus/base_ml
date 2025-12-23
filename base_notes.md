The aim of training a neural network is getting your model to produce outputs that look like the desired outputs. 
Consider our neural network as a composition of functions - some linear some not - $f$. 
With inputs $\{x_i\}$ we have outputs $y_i$ and we want to minimize the non negative differentiable error functions $err(f(x_i), y_i).$
Imagine the example where $f$ is two fully connected layers, both with an activation function of

$$\sigma(z)=(1+e^{-z})^{-1}$$ 

and where 

$$err(f(x_i), y_i) = \frac{1}{2}\sum_i(f(x_i)-y_i)^2$$

Lets pretend that the first layer has $x \in\mathbb{R}^3$ and $y\in\mathbb{R}^2$ and 
