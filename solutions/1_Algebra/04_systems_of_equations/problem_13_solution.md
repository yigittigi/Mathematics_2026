# Exercise 13. Does Every Equation Add New Information?

## Question

Consider the system

$$
x_1+x_2=10,\qquad x_2+x_3=8,\qquad x_1-x_3=2.
$$

Solve it and check whether all three equations are independently necessary to describe the solution set. If one follows from the others, show this by calculation.

## Solution

First subtract the second equation from the first:

$$
(x_1+x_2)-(x_2+x_3)=10-8,\qquad x_1-x_3=2.
$$

**Why the third equation is redundant:** This is exactly the third equation. It adds no new condition, so the first two equations suffice to describe the full solution set.

Choose $x_2=t$ as a free variable. The first two equations then give $x_1=10-t$ and $x_3=8-t$. So

$$
(x_1,x_2,x_3)=(10-t,t,8-t),\qquad t\in\mathbb{R}.
$$

Quick check in all three equations: $(10-t)+t=10$, $t+(8-t)=8$, and $(10-t)-(8-t)=2$. So there are infinitely many solutions, and not all three equations are independently necessary. In fact, any two imply the remaining one: the first is the sum of the second and third, and the second is the first minus the third.
