# Exercise 11. An n-th Root

## Question

Compute

$$
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}.
$$

Explain which term dominates and why the transformation looks different from the case of a quotient of polynomials.

## Solution

Factor out the larger exponential inside the root:

$$
\sqrt[n]{5^n+2^n}
=5\left(1+\left(\frac25\right)^n\right)^{1/n}.
$$

For $n\ge1$, the remaining factor satisfies

$$
1\le\left(1+\left(\frac25\right)^n\right)^{1/n}\le2^{1/n}.
$$

Since $2^{1/n}=e^{(\log2)/n}\to1$, the squeeze theorem gives

$$
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}=5.
$$

The term $5^n$ dominates because $2^n/5^n=(2/5)^n\to0$. Unlike a polynomial quotient, this expression has an outer $n$-th root. Factoring $5^n$ lets that root turn the dominant term into the constant $5$.
