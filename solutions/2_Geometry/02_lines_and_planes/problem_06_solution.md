# Exercise 6. Angle Between Planes

## Question

Given

$$
\Pi_1:x+y+z=1,\qquad \Pi_2:x-y=2.
$$

First use the normal vectors to decide whether the planes are parallel. If not, compute the angle between them and explain why the normal vectors alone are enough for this calculation.

## Solution

First take the normal vectors from the coefficients:

$$
n_1=(1,1,1),\qquad n_2=(1,-1,0).
$$

They are not scalar multiples, so the planes are not parallel. Their dot product is

$$
n_1\cdot n_2=1-1+0=0.
$$

For the smaller angle $\theta$ between planes, use the absolute value of the dot product:

$$
\cos\theta=\frac{|n_1\cdot n_2|}{\|n_1\|\|n_2\|}
=\frac{0}{\sqrt3\sqrt2}=0.
$$

So $\theta=\pi/2=90^\circ$: the planes are perpendicular.

**Why normals are enough:** A normal determines the orientation of a plane. Moving the plane without changing its normal does not change its angle with another plane. The smaller angle between planes is the smaller angle between their normal directions.
