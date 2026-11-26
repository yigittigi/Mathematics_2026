# Exercise 11. Plane Containing a Line and a Point

## Question

Find the equation of the plane containing

$$
(x,y,z)=(1,0,2)+t(1,1,-1)
$$

and the point $P=(0,2,1)$. Check that both the entire line and the point lie in the plane you obtain.

## Solution

Take the point $A=(1,0,2)$ and direction $v=(1,1,-1)$ from the line. A second direction in the required plane is

$$
w=P-A=(-1,2,-1).
$$

Their cross product gives a normal:

$$
n=v\times w=(1,2,3).
$$

Since this is nonzero, the two directions are independent and determine a unique plane. Using $A$ gives

$$
(x-1)+2y+3(z-2)=0,
$$

so the answer is $x+2y+3z=7$.

**Check the entire line:** Its coordinates are $(1+t,t,2-t)$, and

$$
(1+t)+2t+3(2-t)=7
$$

for every $t$. For $P=(0,2,1)$, the left-hand side is $0+4+3=7$ as well.
