# Exercise 8. Two Systems with the Same Coefficient Matrix

## Question

Solve by elimination the two systems

$$
\begin{cases}
2x+y=5, \\
x-y=1, \\
\end{cases}
$$

$$
\begin{cases}
2x+y=1, \\
x-y=4. \\
\end{cases}
$$

Compare the successive elimination steps. Which part of the calculation is the same in both cases, and why?

## Solution

Both systems have the same coefficient matrix. Apply $R_2\leftarrow R_2-\frac12R_1$ in each augmented matrix.

For the first system:

$$
\begin{pmatrix}
2 & 1 & \mid & 5 \\
1 & -1 & \mid & 1 \\
\end{pmatrix}
\longrightarrow
\begin{pmatrix}
2 & 1 & \mid & 5 \\
0 & -\frac32 & \mid & -\frac32 \\
\end{pmatrix}.
$$

The last row gives $y=1$, and the first gives $x=(5-y)/2=2$. So $(x,y)=(2,1)$. Quick check: $2\cdot2+1=5$ and $2-1=1$.

For the second system:

$$
\begin{pmatrix}
2 & 1 & \mid & 1 \\
1 & -1 & \mid & 4 \\
\end{pmatrix}
\longrightarrow
\begin{pmatrix}
2 & 1 & \mid & 1 \\
0 & -\frac32 & \mid & \frac72 \\
\end{pmatrix}.
$$

Here $y=-7/3$ and $x=(1-y)/2=5/3$. Quick check: $2(5/3)-7/3=1$ and $5/3-(-7/3)=4$.

**Why the steps match:** The pivot $2$, elimination multiplier $1/2$, resulting pivot $-3/2$, and back-substitution coefficients are identical in both calculations. They depend only on the common coefficient matrix, not on the right-hand side. Only the transformed right-hand-side entries and the final solutions differ.
