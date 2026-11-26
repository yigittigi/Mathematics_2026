# Exercise 5. Relative Position of Two Lines

## Question

Analyze the position of

$$
L_1:(x,y,z)=(1,1,0)+t(1,2,1),
$$

$$
L_2:(x,y,z)=(2,0,1)+s(0,1,-1).
$$

If they intersect, give the intersection point. If not, determine whether they are parallel or skew. Justify the classification.

## Solution

The direction vectors are $v_1=(1,2,1)$ and $v_2=(0,1,-1)$. They cannot be scalar multiples: every multiple of $v_2$ has first coordinate zero, whereas $v_1$ has first coordinate one. So the lines are not parallel.

To find an intersection, set all three coordinates equal:

$$
\begin{cases}
1+t=2, \\
1+2t=s, \\
t=1-s. \\
\end{cases}
$$

The first equation forces $t=1$, and the second then forces $s=3$. But the third would require $1=1-3=-2$, which is impossible. Equivalently, these parameter values give $(2,3,1)$ on $L_1$ and $(2,3,-2)$ on $L_2$, different points.

**Why they are skew:** There is no intersection point, and the direction vectors are not parallel. So these are skew lines.
