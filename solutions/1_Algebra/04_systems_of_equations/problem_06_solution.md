# Exercise 6. A System with a Parameter — Which Cases Actually Occur?

## Question

Analyze, depending on the parameter $a$, the system

$$
\begin{cases}
x+y=2, \\
ax+ay=4. \\
\end{cases}
$$

Among the three possibilities — exactly one solution, infinitely many solutions, no solution — determine which actually occur and for which values of $a$. If one type cannot occur, explain why.

## Solution

First subtract $a$ times the first equation from the second. This operation does not require division by $a$ and is valid even when $a=0$:

$$
\begin{pmatrix}
1 & 1 & \mid & 2 \\
a & a & \mid & 4 \\
\end{pmatrix}
\longrightarrow
\begin{pmatrix}
1 & 1 & \mid & 2 \\
0 & 0 & \mid & 4-2a \\
\end{pmatrix}.
$$

If $a=2$, the last row is zero and only $x+y=2$ remains. There are infinitely many solutions:

$$
(x,y)=(2-t,t),\qquad t\in\mathbb{R}.
$$

If $a\ne2$, the last row requires $0=4-2a\ne0$, so there is no solution.

**Why a unique solution is impossible:** The second coefficient row is always a multiple of the first, so the system never provides two independent conditions on its two unknowns. When it is consistent, one variable remains free.
