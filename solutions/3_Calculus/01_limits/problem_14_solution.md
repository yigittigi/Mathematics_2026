# Exercise 14. A $0/0$ Limit with Trigonometry

## Question

Compute

$$
\lim_{x\to0}\frac{1-\cos x}{x^2}.
$$

Justify the result without using l'Hôpital's rule, using a trigonometric identity and the fundamental limit.

## Solution

Use the half-angle identity $1-\cos x=2\sin^2(x/2)$. For $x\ne0$,

$$
\frac{1-\cos x}{x^2}
=\frac{2\sin^2(x/2)}{x^2}
=\frac12\left(\frac{\sin(x/2)}{x/2}\right)^2.
$$

As $x\to0$, the ratio inside the square tends to $1$ by the fundamental trigonometric limit. Therefore

$$
\lim_{x\to0}\frac{1-\cos x}{x^2}=\frac12.
$$

This uses only a trigonometric identity and $\sin u/u\to1$ in radians; no differentiation or l'Hôpital's rule is needed.
