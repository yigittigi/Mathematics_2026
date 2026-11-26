# Problem 9. A Logarithm and the Chain Rule

## Question

For

$$
f(x)=\ln(x^2+1)
$$

compute the derivative. Then determine the sign of $f'(x)$ for $x<0$, $x=0$, and $x>0$, and describe qualitatively how the function behaves around zero.

## Solution

The logarithm is defined for every real $x$ because $x^2+1>0$. Applying the chain rule gives

$$
f'(x)=\frac{1}{x^2+1}\cdot2x=\frac{2x}{x^2+1}.
$$

The denominator is always positive, so the sign is determined by $x$:

- For $x<0$, $f'(x)<0$.
- For $x=0$, $f'(0)=0$.
- For $x>0$, $f'(x)>0$.

Therefore the function decreases on $(-\infty,0)$ and increases on $(0,\infty)$. At zero it has a horizontal tangent and a strict global minimum $f(0)=\ln1=0$. In particular, it descends toward zero from the left and rises away from zero on the right.
