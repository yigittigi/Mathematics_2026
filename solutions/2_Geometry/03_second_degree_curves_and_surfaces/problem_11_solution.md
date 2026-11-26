# Exercise 11. Two Similar Surfaces

## Question

Compare

$$
x^2+y^2-z^2=1
$$

and

$$
x^2+y^2-z^2=-1.
$$

For several values $z=c$, check whether the cross-section exists and what its radius is. Based on this, describe qualitatively the difference between the surfaces and make sketches.

## Solution

Substitute $z=c$ into each equation.

**First surface:** For $x^2+y^2-z^2=1$,

$$
x^2+y^2=1+c^2.
$$

Every real $c$ gives a circle of radius $\sqrt{1+c^2}$. Its smallest radius is $1$ at $c=0$.

**Second surface:** For $x^2+y^2-z^2=-1$,

$$
x^2+y^2=c^2-1.
$$

There is a circle of radius $\sqrt{c^2-1}$ when $|c|>1$, a single point when $c=\pm1$, and no section when $|c|<1$.

| $c$ | First surface | Second surface |
|---:|---|---|
| $0$ | circle, radius $1$ | no real points |
| $\pm1$ | circle, radius $\sqrt2$ | point, radius $0$ |
| $\pm2$ | circle, radius $\sqrt5$ | circle, radius $\sqrt3$ |

**Shapes and sketches:** The first is a one-sheet hyperboloid: a connected hourglass-shaped surface with a nonzero waist. The second is a two-sheet hyperboloid, with separate upper and lower parts beginning at $(0,0,1)$ and $(0,0,-1)$.

These are schematic profiles in the plane $y=0$; rotating each around the $z$-axis gives the corresponding surface:

```text
  one sheet                      two sheets
         z                              z
  \      ^      /                \      ^      /
   \     |     /                  \     |     /
    \    |    /                    \____*____/  z=1
     )   |   (                          |
-----*---+---*----> x          ----------+----------> x
     )   |   (                          |
    /    |    \                     ____*____   z=-1
   /     |     \                   /    |    \
  /      |      \                 /     |     \
```

The points on the horizontal axis in the first profile are $x=\pm1$. The gap between $z=-1$ and $z=1$ in the second sketch has no surface points.
