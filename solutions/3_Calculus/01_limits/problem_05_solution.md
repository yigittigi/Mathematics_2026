# Exercise 5. The Classical Limit Leading to the Number $e$

## Question

Compute

$$
\lim_{n\to\infty}\left(1+\frac1n\right)^n.
$$

Calculate several values for increasing $n$ and compare the observed behavior with the value of the limit. Explain why a few values do not constitute a proof.

## Solution

This is the classical sequence defining $e$:

$$
\lim_{n\to\infty}\left(1+\frac1n\right)^n=e\approx2.718282.
$$

Some values, rounded to six decimal places, are:

| $n$ | $(1+1/n)^n$ |
|---:|---:|
| 1 | 2.000000 |
| 2 | 2.250000 |
| 5 | 2.488320 |
| 10 | 2.593742 |
| 100 | 2.704814 |
| 1000 | 2.716924 |

The displayed terms increase and get closer to $e$ from below.

**An analytical justification:** For $u>0$,

$$
\frac{u}{1+u}\le\log(1+u)\le u.
$$

For example, these bounds follow by integrating $1/(1+t)$ between $0$ and $u$, since $1/(1+u)\le1/(1+t)\le1$ there. Put $u=1/n$ and multiply by $n$:

$$
\frac{n}{n+1}\le n\log(1+1/n)\le1.
$$

The bounds both tend to $1$. Exponentiation then gives $(1+1/n)^n\to e$.

A finite table only describes the terms it lists. It cannot control every later term; the inequality above does.
