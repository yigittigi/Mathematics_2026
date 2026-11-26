# Exercise 15. Complete Classification of a Line Relative to a Plane

## Question

Let

$$
L:p+tv,\qquad \Pi:n\cdot x=d.
$$

State the conditions distinguishing the three cases: one intersection point, parallel with no common points, and the line contained in the plane. Then illustrate each case with your own simple numerical example.

## Solution

Assume $v\ne0$ and $n\ne0$, so the formulas really describe a line and a plane. Substitute $x=p+tv$ into the plane equation:

$$
n\cdot p+t(n\cdot v)=d.
$$

Everything depends on the coefficient $n\cdot v$ and the starting value $n\cdot p$.

- **One intersection:** If $n\cdot v\ne0$, there is exactly one parameter

$$
t=\frac{d-n\cdot p}{n\cdot v},
$$

and the intersection is $p+tv$ with that value of $t$.

- **Parallel, no common points:** If $n\cdot v=0$ and $n\cdot p\ne d$, the equation is impossible for every $t$.
- **Contained in the plane:** If $n\cdot v=0$ and $n\cdot p=d$, the equation holds for every $t$.

**Examples:** Use the same plane $z=0$, with $n=(0,0,1)$ and $d=0$.

1. $(x,y,z)=(0,0,1)+t(0,0,-1)$ has $n\cdot v=-1$. It meets the plane at $t=1$, giving $(0,0,0)$.
2. $(x,y,z)=(0,0,1)+t(1,0,0)$ has $n\cdot v=0$ but $n\cdot p=1\ne0$. It stays at $z=1$, so it has no common points with the plane.
3. $(x,y,z)=(0,0,0)+t(1,0,0)$ has $n\cdot v=0$ and $n\cdot p=0$. Every point has $z=0$, so the whole line lies in the plane.
