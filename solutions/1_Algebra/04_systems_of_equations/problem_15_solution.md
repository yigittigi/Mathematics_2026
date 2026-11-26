# Exercise 15. Classifying Three Systems

## Question

For each of the following systems, perform only as much elimination as necessary to recognize its type:

**System 1**

$$
\begin{cases}
x+y=2, \\
x-y=0, \\
\end{cases}
$$

**System 2**

$$
\begin{cases}
x+y=2, \\
2x+2y=4, \\
\end{cases}
$$

**System 3**

$$
\begin{cases}
x+y=2, \\
2x+2y=5. \\
\end{cases}
$$

For each, justify the classification: one solution, infinitely many solutions, or no solution.

## Solution

For each system, eliminate $x$ from row 2. That is enough to tell which case we have.

### System 1

Use $R_2\leftarrow R_2-R_1$:

$$
\begin{pmatrix}
1 & 1 & \mid & 2 \\
1 & -1 & \mid & 0 \\
\end{pmatrix}
\longrightarrow
\begin{pmatrix}
1 & 1 & \mid & 2 \\
0 & -2 & \mid & -2 \\
\end{pmatrix}.
$$

There are two pivots for two variables and no contradictory row. The system has exactly one solution. No further elimination is needed for this classification.

### System 2

Use $R_2\leftarrow R_2-2R_1$:

$$
\begin{pmatrix}
1 & 1 & \mid & 2 \\
2 & 2 & \mid & 4 \\
\end{pmatrix}
\longrightarrow
\begin{pmatrix}
1 & 1 & \mid & 2 \\
0 & 0 & \mid & 0 \\
\end{pmatrix}.
$$

Only one independent equation remains for two variables. There is one free variable and no contradiction, so there are infinitely many solutions.

### System 3

Use $R_2\leftarrow R_2-2R_1$:

$$
\begin{pmatrix}
1 & 1 & \mid & 2 \\
2 & 2 & \mid & 5 \\
\end{pmatrix}
\longrightarrow
\begin{pmatrix}
1 & 1 & \mid & 2 \\
0 & 0 & \mid & 1 \\
\end{pmatrix}.
$$

The last row requires $0=1$. The system has no solution.
