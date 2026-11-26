# Exercise 10. Paraboloids

## Question

Compare

$$
z=x^2+y^2
$$

and

$$
z=x^2-y^2.
$$

For each surface, describe the cross-sections $x=0$, $y=0$, and $z=c$, then make a qualitative sketch.

## Solution

**1. $z=x^2+y^2$: elliptic paraboloid.** Both squared terms are nonnegative, so this is an upward-opening bowl with vertex $(0,0,0)$.

- At $x=0$, the section is $z=y^2$, an upward-opening parabola in the $yz$-plane.
- At $y=0$, it is $z=x^2$, an upward-opening parabola in the $xz$-plane.
- At $z=c$, it is $x^2+y^2=c$: a circle of radius $\sqrt c$ if $c>0$, the origin if $c=0$, and no real points if $c<0$.

A schematic side view of the bowl is:

```text
             z
             ^
       \     |     /
        \    |    /
         \   |   /
          \  |  /
           \_|_/
-------------O--------------> horizontal direction
```

Rotating this parabolic profile around the $z$-axis produces the surface; its horizontal rings widen upward.

**2. $z=x^2-y^2$: hyperbolic paraboloid.** This is a saddle through the origin.

- At $x=0$, the section is $z=-y^2$, a downward-opening parabola.
- At $y=0$, it is $z=x^2$, an upward-opening parabola.
- At $z=c>0$, the section $x^2-y^2=c$ is a hyperbola opening in the $x$ directions.
- At $z=c<0$, rewrite it as $y^2-x^2=-c$; this hyperbola opens in the $y$ directions.
- At $z=0$, the section is the pair of crossing lines $y=\pm x$.

The two perpendicular vertical profiles show the saddle's shape:

```text
 y=0 section (xz-plane)       x=0 section (yz-plane)
           z                            z
     \     ^     /                      ^
      \    |    /                       O
       \   |   /                     /  |  \
        \__O__/                     /   |   \
-----------+--------> x      -----------+--------> y
```

The surface rises away from the origin along the $x$-axis and falls along the $y$-axis. Unlike the bowl, it has points at both positive and negative heights.
