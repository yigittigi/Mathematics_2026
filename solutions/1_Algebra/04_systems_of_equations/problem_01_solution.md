# Exercise 1. From a System to a Matrix

## Question

Write the system

$$
\begin{cases}
2x-y+z=4, \\
x+3y-2z=1, \\
3x+y+z=7. \\
\end{cases}
$$

in the form $Ax=b$.
Identify the coefficient matrix, the vector of unknowns, and the right-hand side vector. Explain how each row of the matrix corresponds to one equation.

## Solution

First write the coefficients in the order $x,y,z$. Each coefficient becomes an entry in the corresponding row of $A$:

$$
A=
\begin{pmatrix}
2 & -1 & 1 \\
1 & 3 & -2 \\
3 & 1 & 1 \\
\end{pmatrix},\qquad
\mathbf{x}=
\begin{pmatrix}
x \\
y \\
z \\
\end{pmatrix},\qquad
b=
\begin{pmatrix}
4 \\
1 \\
7 \\
\end{pmatrix}.
$$

So the matrix form is $A\mathbf{x}=b$. The bold symbol $\mathbf{x}$ denotes the whole vector of unknowns, whereas $x$ denotes its first component.

**How the rows match:** Multiplying the first row by $\mathbf{x}$ gives $2x-y+z=4$. The second row gives $x+3y-2z=1$, and the third gives $3x+y+z=7$. Each row is just one original equation written in coefficient form.
