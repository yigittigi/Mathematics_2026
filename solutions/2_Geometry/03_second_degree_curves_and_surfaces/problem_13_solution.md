# Exercise 13. Intersection of a Sphere and a Plane

## Question

Given the sphere

$$
x^2+y^2+z^2=25
$$

and the plane $z=3$, find the equation of the intersection curve and its radius. Then describe what happens for $z=c$ depending on $c$.

## Solution

Put $z=3$ into the sphere equation:

$$
x^2+y^2+9=25,\qquad x^2+y^2=16.
$$

So the intersection is the circle

$$
x^2+y^2=16,\qquad z=3,
$$

with center $(0,0,3)$ and radius $4$. Both equations are needed to locate the circle in space.

For a general plane $z=c$, the same substitution gives $x^2+y^2=25-c^2$.

- If $|c|<5$, the section is a circle centered at $(0,0,c)$ with radius $\sqrt{25-c^2}$.
- If $|c|=5$, the section is one point, $(0,0,c)$; the plane is tangent to the sphere.
- If $|c|>5$, the right-hand side is negative, so there are no real intersection points.

The largest circle occurs at $c=0$ and has radius $5$. The radii decrease to zero as $|c|$ approaches $5$.
