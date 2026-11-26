# Exercise 6. Shifted Ellipse

## Question

Reduce

$$
4x^2+9y^2-16x+18y-11=0
$$

to canonical form. Give the center and semiaxis lengths. Check that substituting the coordinates of the center into the left-hand side gives a value consistent with the form you obtained.

## Solution

Group and complete the squares:

$$
\begin{aligned}
4(x^2-4x)+9(y^2+2y)-11&=0, \\
4\big((x-2)^2-4\big)+9\big((y+1)^2-1\big)-11&=0, \\
4(x-2)^2+9(y+1)^2&=36.
\end{aligned}
$$

Dividing by $36$ gives the canonical form

$$
\frac{(x-2)^2}{9}+\frac{(y+1)^2}{4}=1.
$$

This is an ellipse centered at $(2,-1)$, with horizontal semiaxis $3$ and vertical semiaxis $2$.

**Check at the center:** In the original left-hand side,

$$
4\cdot2^2+9(-1)^2-16\cdot2+18(-1)-11=-36.
$$

This agrees with the completed-square expression $4(x-2)^2+9(y+1)^2-36$, which is also $-36$ at the center. The center is inside the ellipse, not on its boundary, so it is not supposed to give zero.
