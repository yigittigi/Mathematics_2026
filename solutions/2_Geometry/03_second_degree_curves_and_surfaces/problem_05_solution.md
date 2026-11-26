# Exercise 5. Hyperbola and Asymptotes

## Question

For

$$
\frac{x^2}{16}-\frac{y^2}{9}=1,
$$

find the intercepts with the $x$-axis, the asymptotes, and make a sketch. Explain why the asymptotes describe the behavior of the curve far from the center.

## Solution

Setting $y=0$ gives $x^2/16=1$, so the $x$-axis intercepts are $(\pm4,0)$. These are also the vertices. The center is $(0,0)$, and the branches open left and right.

For the asymptotes, set the quadratic part equal to zero:

$$
\frac{x^2}{16}-\frac{y^2}{9}=0,
\qquad y=\pm\frac34x.
$$

A schematic branch sketch is:

```text
              y
 *            ^            *
   *          |          *
     *        |        *
      *-------+-------*----------------> x
   (-4,0)     |     (4,0)
     *        |        *
   *          |          *
 *            |            *
```

Draw the asymptotes as two diagonal lines through $(0,0)$ with slopes $3/4$ and $-3/4$.

**Why they describe the far-away behavior:** Solving for $y$ gives

$$
y=\pm\frac34\sqrt{x^2-16},\qquad |x|\ge4.
$$

For either sign, the absolute vertical gap from the corresponding line with height $\pm(3/4)|x|$ is

$$
\frac34\left(|x|-\sqrt{x^2-16}\right)
=\frac{12}{|x|+\sqrt{x^2-16}}\longrightarrow0.
$$

On each side of the center these lines are exactly the two stated asymptotes. So the branches get arbitrarily close to them as $|x|\to\infty$.
