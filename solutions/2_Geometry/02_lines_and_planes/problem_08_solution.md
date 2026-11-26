# Exercise 8. Intersection Point of a Line and a Plane

## Question

Find the intersection point of

$$
(x,y,z)=(1,0,2)+t(1,2,-1)
$$

with the plane $x+y+z=4$. Check the result by substituting it into both descriptions.

## Solution

Write the line coordinates as $x=1+t$, $y=2t$, $z=2-t$, then substitute into the plane:

$$
(1+t)+2t+(2-t)=4.
$$

This gives $3+2t=4$, so $t=1/2$. The intersection point is

$$
Q=\left(\frac32,1,\frac32\right).
$$

**Quick check:** With $t=1/2$, the line gives

$$
(1,0,2)+\frac12(1,2,-1)=\left(\frac32,1,\frac32\right),
$$

and the plane gives $3/2+1+3/2=4$. The coefficient of $t$ in the plane equation is $2\ne0$, so this intersection is unique.
