# Problem 15. The Difference Quotient as a Check of the Derivative

## Question

Choose one function from the problem set and a point $x_0$ at which the derivative exists. Compute $f'(x_0)$ exactly, and then calculate

$$
\frac{f(x_0+h)-f(x_0)}h
$$

for $h=1$, $0.1$, and $0.01$. Compare the values with $f'(x_0)$ and explain why the difference quotient approaching a single number is consistent with the definition of the derivative, while a few computations do not replace a limit argument.

## Solution

Choose the function $f(x)=x^2-3x+1$ from Problem 10 and take $x_0=2$. Its derivative is $f'(x)=2x-3$, so $f'(2)=1$ exactly.

Since $f(2)=-1$ and $f(2+h)=-1+h+h^2$, the difference quotient for $h\ne0$ is

$$
\frac{f(2+h)-f(2)}h=\frac{h+h^2}{h}=1+h.
$$

The requested values are:

| $h$ | Difference quotient |
| --- | --- |
| $1$ | $2$ |
| $0.1$ | $1.1$ |
| $0.01$ | $1.01$ |

The values approach the exact derivative $1$ as the positive increments get smaller. This is consistent with the derivative definition, but three values cannot establish a limit, and these samples only approach from one side.

Here the algebra gives a full two-sided argument:

$$
\lim_{h\to0}\frac{f(2+h)-f(2)}h=\lim_{h\to0}(1+h)=1.
$$

Thus the derivative is verified by the limit, not merely suggested by the numerical table.
