# Problem 12. Several Rules at Once

## Question

For

$$
f(x)=(x^2+1)^3e^x
$$

compute the derivative. Before calculating, write down a plan: which rule applies to the whole expression and which rule applies to one of its factors. Finally, organize the result by factoring out common factors.

## Solution

**Plan:** Apply the product rule to the whole expression $(x^2+1)^3e^x$. Inside the first factor, apply the chain rule to the cube of $x^2+1$.

The two factor derivatives are

$$
\frac{d}{dx}(x^2+1)^3=3(x^2+1)^2\cdot2x=6x(x^2+1)^2,\qquad \frac{d}{dx}e^x=e^x.
$$

The product rule then gives

$$
f'(x)=6x(x^2+1)^2e^x+(x^2+1)^3e^x.
$$

Factor out the common factor $e^x(x^2+1)^2$:

$$
f'(x)=e^x(x^2+1)^2(x^2+6x+1).
$$

This is the requested organized derivative. The term $6x$ in the last factor comes from differentiating the polynomial factor, while $x^2+1$ comes from differentiating the exponential factor.
