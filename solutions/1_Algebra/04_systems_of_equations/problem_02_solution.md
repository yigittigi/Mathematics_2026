# Exercise 2. Gaussian Elimination — One Solution

## Question

Solve using Gaussian elimination:

$$
\begin{cases}
x+y+z=6, \\
2x-y+z=3, \\
x+2y-z=2. \\
\end{cases}
$$

After solving, substitute the result into all equations and check consistency.

## Solution

First write the augmented matrix and eliminate $x$ from the last two rows using $R_2\leftarrow R_2-2R_1$ and $R_3\leftarrow R_3-R_1$:

$$
\begin{pmatrix}
1 & 1 & 1 & \mid & 6 \\
2 & -1 & 1 & \mid & 3 \\
1 & 2 & -1 & \mid & 2 \\
\end{pmatrix}
\longrightarrow
\begin{pmatrix}
1 & 1 & 1 & \mid & 6 \\
0 & -3 & -1 & \mid & -9 \\
0 & 1 & -2 & \mid & -4 \\
\end{pmatrix}.
$$

Interchange the last two rows, then use $R_3\leftarrow R_3+3R_2$ to eliminate $y$:

$$
\begin{pmatrix}
1 & 1 & 1 & \mid & 6 \\
0 & 1 & -2 & \mid & -4 \\
0 & 0 & -7 & \mid & -21 \\
\end{pmatrix}.
$$

Back substitution gives $z=3$, $y=-4+2z=2$, and $x=6-y-z=1$. There is a pivot in each variable column, so the solution is unique:

$$
(x,y,z)=(1,2,3).
$$

Quick check: $1+2+3=6$, $2\cdot1-2+3=3$, and $1+2\cdot2-3=2$. All three match. $\checkmark$
