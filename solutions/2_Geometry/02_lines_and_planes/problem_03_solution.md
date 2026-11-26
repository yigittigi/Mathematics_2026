# Exercise 3. Plane Through a Point with a Given Normal Vector

## Question

Find the equation of the plane through $P=(1,-2,3)$ and perpendicular to $n=(2,1,-1)$. Check the result by substituting the point $P$ and explain the role of the normal vector.

## Solution

First use the point-normal formula $n\cdot(X-P)=0$, with $X=(x,y,z)$. Substituting the given point and normal gives:

$$
2(x-1)+(y+2)-(z-3)=0.
$$

Expanding gives the plane equation

$$
2x+y-z+3=0.
$$

Quick check at $P$: $2\cdot1+(-2)-3+3=0$, so $P$ belongs to the plane. $\checkmark$

**What the normal does:** The vector $(2,1,-1)$ is perpendicular to every direction lying in the plane. It supplies the coefficients of $x,y,z$ and fixes the plane's orientation; the point $P$ fixes its position.
