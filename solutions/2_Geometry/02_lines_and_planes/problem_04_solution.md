# Exercise 4. Plane Through Three Points

## Question

Find the equation of the plane through

$$
A=(1,0,0),\quad B=(0,1,0),\quad C=(0,0,1).
$$

First construct two vectors lying in the plane, and then use the cross product. Check the resulting equation on all three points.

## Solution

First get two vectors in the plane, both starting at $A$:

$$
u=B-A=(-1,1,0),\qquad v=C-A=(-1,0,1).
$$

Now take the cross product to get a normal vector:

$$
\begin{aligned}
u\times v
&=(1\cdot1-0\cdot0,\ 0\cdot(-1)-(-1)\cdot1,\ (-1)\cdot0-1\cdot(-1)) \\
&=(1,1,1).
\end{aligned}
$$

This cross product is nonzero, so $u$ and $v$ are not parallel. The three points determine a unique plane. Using $n=(1,1,1)$ and point $A$ gives

$$
n\cdot((x,y,z)-(1,0,0))=0,\qquad x+y+z=1.
$$

Quick check on all three points: at $A$, $1+0+0=1$; at $B$, $0+1+0=1$; and at $C$, $0+0+1=1$.
