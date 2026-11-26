# Exercise 6. From a Sequence to a Function — Limit at Infinity

## Question

Compute

$$
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}.
$$

Compare the method with Exercise 1. Explain what changes when moving from $n$ to a real variable $x$, and what stays the same.

## Solution

Divide by $x^2$:

$$
\frac{3x^2-x+1}{5x^2+4x-2}
=\frac{3-1/x+1/x^2}{5+4/x-2/x^2}.
$$

The reciprocal terms tend to zero, so

$$
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}=\frac35.
$$

**Comparison with Exercise 1:** The algebra is the same: divide by the highest power and take the ratio of leading coefficients. The difference is the domain of the argument. A sequence checks positive integer inputs; a function limit must hold for all sufficiently large real inputs. The terms $1/x$ and $1/x^2$ still tend to zero, so the same calculation works.
