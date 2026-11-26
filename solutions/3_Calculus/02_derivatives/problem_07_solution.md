# Problem 7. A Trigonometric Composition

## Question

For

$$
f(x)=\sin(x^2+1)
$$

compute the derivative. Explicitly identify the outer function, the inner function, and the derivative of the inner function. Finally, determine the sign of $f'(0)$.

## Solution

The outer function is $F(u)=\sin u$, and the inner function is $g(x)=x^2+1$. Their derivatives are

$$
F'(u)=\cos u,\qquad g'(x)=2x.
$$

Using the chain rule gives

$$
f'(x)=F'(g(x))g'(x)=2x\cos(x^2+1).
$$

At zero, $f'(0)=0\cdot\cos1=0$. Its sign is zero, so the derivative is neither positive nor negative there; the tangent is horizontal.
