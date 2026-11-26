# Exercise 12. Homogeneous System

## Question

Solve

$$
\begin{cases}
x+2y-z=0, \\
2x+4y-2z=0, \\
x-y+2z=0. \\
\end{cases}
$$

Give all solutions in parametric form and explain why $(0,0,0)$ always satisfies a homogeneous system.

## Solution

First use $R_2\leftarrow R_2-2R_1$ and $R_3\leftarrow R_3-R_1$:

$$
\begin{pmatrix}
1 & 2 & -1 & \mid & 0 \\
2 & 4 & -2 & \mid & 0 \\
1 & -1 & 2 & \mid & 0 \\
\end{pmatrix}
\longrightarrow
\begin{pmatrix}
1 & 2 & -1 & \mid & 0 \\
0 & 0 & 0 & \mid & 0 \\
0 & -3 & 3 & \mid & 0 \\
\end{pmatrix}.
$$

The third row gives $y=z$. Setting the free variable $z=t$, the first equation gives $x=-t$. So all solutions are

$$
(x,y,z)=(-t,t,t),\qquad t\in\mathbb{R}.
$$

Quick check: $-t+2t-t=0$, $-2t+4t-2t=0$, and $-t-t+2t=0$ for every $t$.

**Why the zero solution always works:** In a homogeneous system every right-hand side is zero. Setting every unknown to zero makes every linear combination on the left zero as well. So $(0,0,0)$ always satisfies such a system; here it is the solution corresponding to $t=0$.
