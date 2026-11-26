# Exercise 1. Dominant Terms in a Sequence

## Question

Compute

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}.
$$

Explain why the highest-degree terms determine the result.

## Solution

Divide the numerator and denominator by $n^2$:

$$
\frac{4n^2-3n+1}{2n^2+5n-7}
=\frac{4-3/n+1/n^2}{2+5/n-7/n^2}.
$$

As $n\to\infty$, both $1/n$ and $1/n^2$ tend to zero. The denominator tends to $2\ne0$, so

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}=\frac42=2.
$$

**Why the leading terms matter:** After division by the highest power, every lower-degree term disappears in the limit. Only the coefficients of $n^2$ remain.

The expression is undefined at $n=1$, but it defines a sequence for $n\ge2$. Omitting one initial index has no effect on the limit.
