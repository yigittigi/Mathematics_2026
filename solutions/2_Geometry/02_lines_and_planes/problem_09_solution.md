# Exercise 9. Distances

## Question

Compute:

1. the distance from $P=(2,3)$ to the line $3x+4y-10=0$,
2. the distance from $Q=(2,-1,3)$ to the plane $2x-2y+z-4=0$.

Compare the two formulas and explain their common connection with the normal direction.

## Solution

**1. Point to line.** The normal is $(3,4)$, with length $5$. The distance is

$$
d(P,L)=\frac{|3\cdot2+4\cdot3-10|}{\sqrt{3^2+4^2}}
=\frac{|8|}{5}=\frac85.
$$

**2. Point to plane.** The normal is $(2,-2,1)$, with length $3$. This gives

$$
d(Q,\Pi)=\frac{|2\cdot2-2(-1)+3-4|}{\sqrt{2^2+(-2)^2+1^2}}
=\frac{|5|}{3}=\frac53.
$$

**What the formulas have in common:** Write either object as $n\cdot X=d$. If $X_0$ is any point on it, the signed component of $P-X_0$ along the unit normal is

$$
\frac{n\cdot(P-X_0)}{\|n\|}=\frac{n\cdot P-d}{\|n\|}.
$$

Taking the absolute value gives the shortest distance. The formulas are the same projection onto a normal direction, in two and three dimensions.
