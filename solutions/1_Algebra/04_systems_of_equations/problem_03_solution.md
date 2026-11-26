# Exercise 3. Inconsistent System

## Question

Solve or show that the system is inconsistent:

$$
\begin{cases}
x+2y=3, \\
2x+4y=7. \\
\end{cases}
$$

Show how the contradiction appears in the matrix after elimination and interpret it in terms of equations.

## Solution

The second left-hand side is just twice the first. Apply $R_2\leftarrow R_2-2R_1$ to see whether the right-hand sides have the same relation:

$$
\begin{pmatrix}
1 & 2 & \mid & 3 \\
2 & 4 & \mid & 7 \\
\end{pmatrix}
\longrightarrow
\begin{pmatrix}
1 & 2 & \mid & 3 \\
0 & 0 & \mid & 1 \\
\end{pmatrix}.
$$

The last row means $0x+0y=1$, or $0=1$, which is impossible. So there is no solution.

**What the contradiction means:** In the original equations, doubling $x+2y=3$ forces $2x+4y=6$, contradicting the required value $7$.
