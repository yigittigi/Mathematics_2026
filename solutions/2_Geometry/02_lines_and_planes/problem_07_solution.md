# Exercise 7. A Line Relative to a Plane

## Question

For

$$
L:(x,y,z)=(1,1,0)+t(1,-1,0),\qquad \Pi:x+y+z=2,
$$

determine whether the line intersects the plane at one point, is parallel to it, or lies in it. Explain the role of the dot product of the direction vector and the normal vector.

## Solution

The line has direction $v=(1,-1,0)$, and the plane has normal $n=(1,1,1)$. First check

$$
n\cdot v=1-1+0=0.
$$

So moving along the line does not change the value of $x+y+z$. The starting point $(1,1,0)$ already satisfies the plane equation, since $1+1+0=2$.

More explicitly, any point of the line has coordinates $(1+t,1-t,0)$, and

$$
(1+t)+(1-t)+0=2
$$

for every real $t$. Therefore the entire line lies in the plane.

**Role of the dot product:** If $n\cdot v\ne0$, the line meets the plane exactly once. If $n\cdot v=0$, the line's direction is parallel to the plane; checking one point then distinguishes a contained line from a parallel line with no common points.
