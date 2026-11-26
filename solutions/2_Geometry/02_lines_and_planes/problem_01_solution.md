# Exercise 1. Line Through Two Points

## Question

Find the equation of the line through $A=(1,2)$ and $B=(4,-1)$ in parametric and general form. Identify a direction vector and an example of a normal vector. Check that both points satisfy the equation you obtain.

## Solution

First get a direction vector by subtracting $A$ from $B$:

$$
v=B-A=(4-1,-1-2)=(3,-3).
$$

So a parametric equation is

$$
(x,y)=(1,2)+t(3,-3),\qquad t\in\mathbb{R}.
$$

The vector $n=(1,1)$ is normal to the line because $n\cdot v=3-3=0$. Using the normal and point $A$ gives

$$
n\cdot((x,y)-(1,2))=0,\qquad (x-1)+(y-2)=0.
$$

So the general form is $x+y-3=0$.

Quick check: for $A$, we get $1+2-3=0$; for $B$, it gives $4-1-3=0$. In the parametric form, the two points correspond to $t=0$ and $t=1$, respectively, so both descriptions contain both given points.
