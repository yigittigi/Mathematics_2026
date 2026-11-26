# Exercise 10. A Polynomial Through Three Points

## Question

Find a polynomial $p(x)=ax^2+bx+c$ whose graph passes through $(0,1)$, $(1,3)$, and $(2,9)$. Reduce the problem to a system of equations and check the result by substituting all three points.

## Solution

First plug each point into $p(x)=ax^2+bx+c$. The coordinates give three equations for $a,b,c$:

$$
\begin{cases}
c=1, \\
a+b+c=3, \\
4a+2b+c=9. \\
\end{cases}
$$

Substituting $c=1$ leaves $a+b=2$ and $4a+2b=8$. Subtracting twice the first reduced equation from the second gives $2a=4$, so $a=2$ and $b=0$.

So the polynomial is

$$
p(x)=2x^2+1.
$$

Quick check at all three points: $p(0)=1$, $p(1)=2+1=3$, and $p(2)=8+1=9$. They match. $\checkmark$
