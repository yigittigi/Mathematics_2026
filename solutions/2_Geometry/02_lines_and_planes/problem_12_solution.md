# Exercise 12. Intersection Line of Two Planes

## Question

Find a parametric equation of the line that is the intersection of

$$
x+y+z=3,\qquad x-y+z=1.
$$

Find its direction vector in two ways: from the system of equations and from the cross product of the normal vectors. Compare the results.

## Solution

Subtract the second plane equation from the first:

$$
2y=2,\qquad y=1.
$$

Substitution gives $x+z=2$. Choose $z=t$, so $x=2-t$. The intersection line is

$$
(x,y,z)=(2,1,0)+t(-1,0,1),\qquad t\in\mathbb R.
$$

This gives the direction $v=(-1,0,1)$ directly from the system.

**Cross-product method:** The normals are $n_1=(1,1,1)$ and $n_2=(1,-1,1)$, so

$$
n_1\times n_2=(2,0,-2)=-2v.
$$

The two answers differ only by a nonzero scalar, so they describe the same direction.

**Quick check:** For every $t$,

$$
(2-t)+1+t=3,\qquad (2-t)-1+t=1.
$$
