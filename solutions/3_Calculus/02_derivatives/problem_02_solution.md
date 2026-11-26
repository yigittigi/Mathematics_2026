# Problem 2. Powers, Roots, and the Domain

## Question

For

$$
f(x)=2\sqrt{x}-\frac{3}{x^2}+x^{3/2}
$$

1. rewrite the function using powers,
2. determine the domain,
3. compute the derivative,
4. compare the domain of the function with the domain of its derivative.

## Solution

**1. Power form.** Rewrite the square root and reciprocal using exponents:

$$
f(x)=2x^{1/2}-3x^{-2}+x^{3/2}.
$$

**2. Domain.** The square root requires $x\ge0$, while the denominator $x^2$ must be nonzero. Together these conditions give $D_f=(0,\infty)$.

**3. Derivative.** Apply the power rule term by term:

$$
f'(x)=x^{-1/2}+6x^{-3}+\frac32x^{1/2}=\frac1{\sqrt{x}}+\frac6{x^3}+\frac32\sqrt{x}.
$$

**4. Domain comparison.** The derivative also has domain $(0,\infty)$. The factor $1/\sqrt{x}$ excludes zero, which was already excluded from the original function by $1/x^2$. Therefore the function and derivative have the same real domain.
