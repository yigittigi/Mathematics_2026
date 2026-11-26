# Problem 5. The Chain Rule as Working Through Layers

## Question

For

$$
f(x)=(3x^2-2x+1)^5
$$

identify the inner and outer functions, compute their derivatives, and combine the result according to the chain rule. Explain the origin of the additional factor.

## Solution

Take the inner function $g(x)=3x^2-2x+1$ and the outer function $F(u)=u^5$, so $f=F\circ g$. Their derivatives are

$$
g'(x)=6x-2,\qquad F'(u)=5u^4.
$$

The chain rule gives

$$
f'(x)=F'(g(x))g'(x)=5(3x^2-2x+1)^4(6x-2).
$$

The additional factor $6x-2$ is the derivative of the inner function. Differentiating the outer power measures change with respect to its input $u$; multiplication by $g'(x)$ accounts for how that input changes with $x$.
