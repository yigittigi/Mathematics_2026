# Exercise 13. Fundamental Trigonometric Limit

## Question

Using

$$
\lim_{x\to0}\frac{\sin x}{x}=1,
$$

compute

$$
\lim_{x\to0}\frac{\sin5x}{x},\qquad \lim_{x\to0}\frac{\sin2x}{\sin3x}.
$$

In each case, show how you reduce the expression to the fundamental limit.

## Solution

Angles are measured in radians.

**First limit:** Introduce $5x$ in the denominator:

$$
\frac{\sin5x}{x}=5\frac{\sin5x}{5x}\longrightarrow5\cdot1=5.
$$

**Second limit:** Separate the expression into two fundamental-limit factors:

$$
\frac{\sin2x}{\sin3x}
=\frac23\frac{\sin2x}{2x}\frac{3x}{\sin3x}.
$$

The middle factor tends to $1$. Since $\sin3x/(3x)\to1\ne0$, its reciprocal also tends to $1$. Hence

$$
\lim_{x\to0}\frac{\sin2x}{\sin3x}=\frac23.
$$

Both calculations use the given limit after replacing its argument by a constant multiple of $x$.
