# Exercise 11. A Parameter in a System of Three Equations

## Question

Analyze the number of solutions depending on $t$:

$$
\begin{cases}
x+y+z=1, \\
x+ty+z=2, \\
x+y+tz=3. \\
\end{cases}
$$

Use elimination and separately analyze the parameter values for which a standard calculation step ceases to be valid.

## Solution

First use $R_2\leftarrow R_2-R_1$ and $R_3\leftarrow R_3-R_1$:

$$
\begin{pmatrix}
1 & 1 & 1 & \mid & 1 \\
1 & t & 1 & \mid & 2 \\
1 & 1 & t & \mid & 3 \\
\end{pmatrix}
\longrightarrow
\begin{pmatrix}
1 & 1 & 1 & \mid & 1 \\
0 & t-1 & 0 & \mid & 1 \\
0 & 0 & t-1 & \mid & 2 \\
\end{pmatrix}.
$$

**Why split into cases:** We would need to divide by $t-1$, so check $t=1$ separately.

If $t\ne1$, all three pivots are nonzero. Back substitution gives the unique solution

$$
y=\frac1{t-1},\qquad z=\frac2{t-1},\qquad x=1-y-z=\frac{t-4}{t-1}.
$$

Quick check: these values give $x+y+z=1$. The second left-hand side is $(x+y+z)+(t-1)y=1+1=2$, and the third is $(x+y+z)+(t-1)z=1+2=3$.

If $t=1$, the last two rows require $0=1$ and $0=2$, so there is no solution. Equivalently, the original equations have the same left-hand side but different right-hand sides. No value of $t$ produces infinitely many solutions.
