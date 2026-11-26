# Exercise 4. Infinitely Many Solutions

## Question

Solve

$$
\begin{cases}
x+y+z=2, \\
2x+2y+2z=4, \\
x-y+z=0. \\
\end{cases}
$$

Give the solution in parametric form, identify a free variable, and for one chosen parameter value check that the resulting point really satisfies the system.

## Solution

First, $R_2\leftarrow R_2-2R_1$ removes the redundant second equation, while $R_3\leftarrow R_3-R_1$ isolates $y$:

$$
\begin{pmatrix}
1 & 1 & 1 & \mid & 2 \\
2 & 2 & 2 & \mid & 4 \\
1 & -1 & 1 & \mid & 0 \\
\end{pmatrix}
\longrightarrow
\begin{pmatrix}
1 & 1 & 1 & \mid & 2 \\
0 & 0 & 0 & \mid & 0 \\
0 & -2 & 0 & \mid & -2 \\
\end{pmatrix}.
$$

The nonzero rows give $y=1$ and $x+z=1$. The variable $z$ is free. Setting $z=t$ gives all solutions:

$$
(x,y,z)=(1-t,1,t),\qquad t\in\mathbb{R}.
$$

**Why there are infinitely many solutions:** We can choose any real $t$. For example, $t=0$ gives $(1,1,0)$. Quick check: $1+1+0=2$, $2+2+0=4$, and $1-1+0=0$, as required.
