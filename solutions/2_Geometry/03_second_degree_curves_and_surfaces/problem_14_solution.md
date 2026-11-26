# Exercise 14. Cone and Cylinder

## Question

Compare

$$
x^2+y^2=z^2
$$

and

$$
x^2+y^2=4.
$$

For each surface, describe the cross-sections $z=c$, $x=0$, and $y=0$, make a sketch, and explain why the radius of the cross-section depends on $z$ in the first case but is constant in the second.

## Solution

**1. $x^2+y^2=z^2$: circular double cone.**

- At $z=c$, the equation is $x^2+y^2=c^2$, a circle of radius $|c|$ when $c\ne0$. At $c=0$, it reduces to the vertex $(0,0,0)$.
- At $x=0$, the equation is $y^2=z^2$, giving the two lines $z=y$ and $z=-y$ in the $yz$-plane.
- At $y=0$, it is $x^2=z^2$, giving the lines $z=x$ and $z=-x$ in the $xz$-plane.

**2. $x^2+y^2=4$: circular cylinder.**

- At every $z=c$, the section is a circle of radius $2$, centered at $(0,0,c)$.
- At $x=0$, the section consists of $y=2$ and $y=-2$, with $z$ arbitrary: two vertical lines.
- At $y=0$, it consists of $x=2$ and $x=-2$, again with $z$ arbitrary.

Schematic vertical profiles, which can be rotated around the $z$-axis, are:

```text
 double cone                     cylinder
          z                              z
  \       ^       /               |      ^      |
    \     |     /                 |      |      |
      \   |   /                   |      |      |
        \ | /                     |      |      |
----------O----------> x      ----*------+------*----> x
        / | \                    -2      |      2
      /   |   \                   |      |      |
    /     |     \                 |      |      |
  /       |       \               |      |      |
```

**Why the radii differ:** For the cone, the right-hand side is $z^2$, so the squared horizontal radius changes with height: $r^2=z^2$. For the cylinder, $z$ does not occur in the equation at all, so the same horizontal circle is repeated at every height: $r^2=4$.
