# Exercise 14. Contrast: Intersection and Parallelism

## Question

From the point $P=(0,0,1)$, two lines are drawn with direction vectors

$$
v_1=(2,1,-1),\qquad v_2=(2,1,0).
$$

For each line, analyze its position relative to the plane $z=0$.

For the line that intersects the plane, find the intersection point. For the other line, explain how you can recognize parallelism without solving an equation.

## Solution

The plane $z=0$ has normal $n=(0,0,1)$.

**First line:** Its parametric equation is

$$
L_1:(x,y,z)=(2t,t,1-t).
$$

Here $n\cdot v_1=-1\ne0$, so there is one intersection. Setting $z=0$ gives $1-t=0$, hence $t=1$ and the point $(2,1,0)$.

**Second line:** Its equation is

$$
L_2:(x,y,z)=(2t,t,1).
$$

Now $n\cdot v_2=0$: the direction has no vertical component. The starting point has height $1$, so the whole line stays at height $1$ and never reaches $z=0$. It is parallel to the plane with no common points.

Thus the dot product detects the difference before solving for any parameter: the first direction changes height, whereas the second does not.
