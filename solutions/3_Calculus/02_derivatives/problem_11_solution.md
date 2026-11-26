# Problem 11. Derivative from the Definition

## Question

Using only

$$
f'(x)=\lim_{h\to0}\frac{f(x+h)-f(x)}h,
$$

find the derivative of $f(x)=x^2$. Compare the result with the power rule and indicate where the limit is used in the calculation.

## Solution

Start with the difference quotient. For $h\ne0$,

$$
\frac{f(x+h)-f(x)}h=\frac{(x+h)^2-x^2}{h}=\frac{2xh+h^2}{h}=2x+h.
$$

Only after canceling the nonzero factor $h$ is the limit taken:

$$
f'(x)=\lim_{h\to0}(2x+h)=2x.
$$

So the derivative is $f'(x)=2x$ for every real $x$. This agrees with the power rule for $x^2$, but here it was obtained directly from the definition. The limit is used in the final step, when the remaining term $h$ tends to zero; it is not legitimate to substitute $h=0$ into the original quotient.
