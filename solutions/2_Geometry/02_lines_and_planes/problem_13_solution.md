# Exercise 13. Closest Point on a Plane

## Question

Find the point on the plane $x+2y+2z=4$ closest to $P=(3,0,0)$. Give the distance and check that the segment joining the two points is perpendicular to the plane.

## Solution

The closest point is the orthogonal projection onto the plane. Its normal is $n=(1,2,2)$, with $\|n\|^2=9$. Write the point as

$$
H=P+tn=(3+t,2t,2t).
$$

Substituting into $x+2y+2z=4$ gives $3+9t=4$, so $t=1/9$. Therefore

$$
H=\left(\frac{28}{9},\frac29,\frac29\right).
$$

The distance is

$$
\|H-P\|=\left\|\frac19(1,2,2)\right\|=\frac39=\frac13.
$$

**Quick check:** The plane equation gives

$$
\frac{28}{9}+2\frac29+2\frac29=\frac{36}{9}=4.
$$

Also $H-P=n/9$, so the joining segment is perpendicular to the plane. For any other point $X$ on the plane, $X-H$ is perpendicular to $P-H$. Thus $\|P-X\|^2=\|P-H\|^2+\|H-X\|^2$, which shows that $H$ is indeed the closest point.
