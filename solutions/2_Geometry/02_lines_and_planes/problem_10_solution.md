# Exercise 10. Projection of a Point onto a Plane

## Question

Find the orthogonal projection of $P=(2,1,3)$ onto the plane $x+y+z=3$, and then find the reflection of $P$ across this plane. Check that the midpoint of the segment joining the point and its reflection lies on the plane.

## Solution

The normal is $n=(1,1,1)$. To reach the plane along its normal, write the projection as $H=P-\lambda n$. Its coordinates must add to $3$:

$$
(2-\lambda)+(1-\lambda)+(3-\lambda)=3.
$$

So $6-3\lambda=3$, which gives $\lambda=1$ and

$$
H=(1,0,2).
$$

The reflection $P'$ lies the same distance beyond the plane, so

$$
P'=2H-P=2(1,0,2)-(2,1,3)=(0,-1,1).
$$

**Quick check:** The midpoint is

$$
\frac{P+P'}2=(1,0,2)=H,
$$

and $1+0+2=3$, so it lies on the plane. Also $P-H=(1,1,1)=n$, which confirms that the projection segment is perpendicular to the plane.
