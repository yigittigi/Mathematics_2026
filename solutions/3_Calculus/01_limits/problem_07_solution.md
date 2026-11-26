# Exercise 7. Limit at a Point and Canceling a Factor

## Question

Compute

$$
\lim_{x\to3}\frac{x^2-4x+3}{x-3}.
$$

Explain why the value of the function at $x=3$ is not needed to compute the limit.

## Solution

Factor the numerator:

$$
x^2-4x+3=(x-1)(x-3).
$$

For $x\ne3$, cancellation gives

$$
\frac{x^2-4x+3}{x-3}=x-1.
$$

Therefore

$$
\lim_{x\to3}\frac{x^2-4x+3}{x-3}=\lim_{x\to3}(x-1)=2.
$$

The original function is undefined at $x=3$. This does not matter: a limit concerns nearby inputs, not the value at the point itself. Its graph is the line $y=x-1$ with a hole at $(3,2)$. Defining the missing value to be $2$ would make it continuous there.
