# Exercise 12. Exponential Function Limit

## Question

Compute

$$
\lim_{x\to0}(1+3x)^{1/x}.
$$

Connect the result with the limit from Exercise 5 and show the appropriate transformation.

## Solution

Near $x=0$, the base $1+3x$ is positive, so the real power is defined. Set $u=3x$; then $u\to0$ and $1/x=3/u$. Therefore

$$
(1+3x)^{1/x}=\left((1+u)^{1/u}\right)^3.
$$

The continuous-variable version of the classical limit is $(1+u)^{1/u}\to e$ as $u\to0$, giving

$$
\lim_{x\to0}(1+3x)^{1/x}=e^3.
$$

**Why the classical pattern works from both sides:** Taking logarithms gives

$$
\log\left((1+3x)^{1/x}\right)
=3\frac{\log(1+u)}u\longrightarrow3.
$$

Indeed, the mean value theorem for $\log$ gives $\log(1+u)/u=1/(1+\xi)$ for some $\xi$ between $0$ and $u$. As $u\to0$ from either side, $\xi\to0$ and this ratio tends to $1$. Continuity of the exponential gives $e^3$.

Exercise 5 is the special sequence $u=1/n$. Here the same pattern is applied to a real variable, including negative $u$ close to zero.
