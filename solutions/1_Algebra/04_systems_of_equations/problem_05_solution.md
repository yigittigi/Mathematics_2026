# Exercise 5. Row Echelon Form and Number of Solutions

## Question

For the augmented matrix

$$
\begin{pmatrix}
1 & 2 & -1 & \mid & 3 \\
0 & 1 & 2 & \mid & 1 \\
0 & 0 & 0 & \mid & 0 \\
\end{pmatrix}
$$

determine the number of solutions and write them in parametric form. Explain how you know how many variables may be chosen freely.

## Solution

The two nonzero rows say $x+2y-z=3$ and $y+2z=1$. The zero row adds no condition.

**Why one variable is free:** There are two pivot columns but three variables. That leaves one variable we can choose.

Choose $z=t$. Back substitution in the second row gives $y=1-2t$. The first row then gives

$$
x=3-2y+z=3-2(1-2t)+t=1+5t.
$$

So there are infinitely many solutions:

$$
(x,y,z)=(1+5t,1-2t,t),\qquad t\in\mathbb{R}.
$$

Quick check: $(1+5t)+2(1-2t)-t=3$ and $(1-2t)+2t=1$ for every real $t$.
