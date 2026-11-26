# Exercise 10. Continuity of a Piecewise Function

## Question

Find $a$ so that

$$
f(x)=
\begin{cases}
ax+1,&x<2, \\
x^2-1,&x\ge2 \\
\end{cases}
$$

is continuous at $x=2$. Explicitly compare the left-hand limit, right-hand limit, and function value.

## Solution

Use the branch valid on each side of $2$:

$$
\lim_{x\to2^-}f(x)=2a+1,\qquad
\lim_{x\to2^+}f(x)=2^2-1=3.
$$

Since the second branch includes $x=2$, the function value is also $f(2)=3$.

Continuity requires the left-hand limit, right-hand limit, and function value to agree:

$$
2a+1=3,\qquad a=1.
$$

For this value, the left branch is $x+1$, and all three quantities equal $3$. Thus $a=1$ is the unique choice making the function continuous at $2$.
