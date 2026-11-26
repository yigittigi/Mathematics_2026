# Exercise 14. A Small Change in the Right-Hand Side

## Question

Compare the systems

$$
\begin{cases}
x+y=2, \\
2x-y=1, \\
3x=3 \\
\end{cases}
$$

and

$$
\begin{cases}
x+y=2, \\
2x-y=1, \\
3x=3.1. \\
\end{cases}
$$

Check the consistency of each system and explain why a small change in one number can change the type of the system.

## Solution

The first two equations are the same in both systems. Adding them gives $3x=3$, so $x=1$ and $y=1$. So the first two equations already fix the only possible solution.

For the first system, the third equation is $3x=3$, which holds at $(1,1)$ and is the sum of the first two equations. The system is consistent with the unique solution $(1,1)$.

The row operation $R_3\leftarrow R_3-R_1-R_2$ makes the difference between the systems explicit. For the first system, the augmented matrix becomes:

$$
\begin{pmatrix}
1 & 1 & \mid & 2 \\
2 & -1 & \mid & 1 \\
0 & 0 & \mid & 0 \\
\end{pmatrix}
$$

For the second system:

$$
\begin{pmatrix}
1 & 1 & \mid & 2 \\
2 & -1 & \mid & 1 \\
0 & 0 & \mid & 0.1 \\
\end{pmatrix}.
$$

For the second system, the final row says $0=0.1$, which is impossible. It is inconsistent and has no solution: the first two equations force $3x=3$, whereas the third demands $3x=3.1$.

**Why a small change matters:** The equations need to hold exactly, not just approximately. Changing only the third right-hand side breaks the relation that its left-hand side has with the first two rows, so even this small change alters the system from consistent to inconsistent.
