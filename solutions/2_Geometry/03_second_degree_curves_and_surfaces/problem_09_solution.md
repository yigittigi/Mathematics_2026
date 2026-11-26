# Exercise 9. Ellipsoid and Its Cross-Sections

## Question

Consider

$$
\frac{x^2}{9}+\frac{y^2}{4}+\frac{z^2}{16}=1.
$$

Give the semiaxis lengths, describe the cross-section $z=0$, and explain how the cross-sections $z=c$ change for $|c|<4$.

## Solution

The denominators are squares of the semiaxis lengths. Thus the ellipsoid is centered at $(0,0,0)$, with semiaxes $3$ along $x$, $2$ along $y$, and $4$ along $z$.

At $z=0$, the section is the ellipse

$$
\frac{x^2}{9}+\frac{y^2}{4}=1
$$

in the $xy$-plane, with semiaxes $3$ and $2$.

For $z=c$, substitution gives

$$
\frac{x^2}{9}+\frac{y^2}{4}=1-\frac{c^2}{16}.
$$

When $|c|<4$, the right-hand side is positive. Dividing by it gives an ellipse centered at $(0,0,c)$ with semiaxes

$$
a(c)=3\sqrt{1-\frac{c^2}{16}},\qquad
b(c)=2\sqrt{1-\frac{c^2}{16}}.
$$

These sections are largest at $c=0$ and shrink as $|c|$ increases; their semiaxis ratio remains $3:2$. The sections at $c$ and $-c$ have the same size. At $c=\pm4$, only $(0,0,c)$ remains, and for $|c|>4$ there are no real points.
