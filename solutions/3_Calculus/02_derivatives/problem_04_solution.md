# Problem 4. A Quotient and Domain Control

## Question

For

$$
f(x)=\frac{x^2+1}{x-1}
$$

determine the domain, compute the derivative, simplify the result, and explain why the restriction $x\neq1$ remains important.

## Solution

The denominator must be nonzero, so $D_f=\mathbb R\setminus\{1\}$.

Use the quotient rule with $u=x^2+1$ and $v=x-1$:

$$
f'(x)=\frac{2x(x-1)-(x^2+1)}{(x-1)^2}=\frac{x^2-2x-1}{(x-1)^2}=1-\frac2{(x-1)^2},\qquad x\ne1.
$$

So the derivative is $(x^2-2x-1)/(x-1)^2$ on the same domain.

Quick check by division: $f(x)=x+1+2/(x-1)$, whose derivative is $1-2/(x-1)^2$.

The restriction $x\ne1$ remains essential because the original function is undefined there, and both the original quotient and the derivative have zero denominators at that point. Simplifying the formula does not define a derivative where the function itself does not exist.
