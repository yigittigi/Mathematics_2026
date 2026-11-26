# Exercise 15. Recognition and Sketch Without a Given Name

## Question

Consider the two equations:

$$
4x^2+9y^2-8x+36y+4=0,
$$

$$
4x^2+y^2=z^2.
$$

For the first equation, reduce it to canonical form, recognize the curve, give its most important features, and make a sketch.

For the second equation, do not begin by using a ready-made name for the surface. First describe the cross-sections $z=c$ and the cross-sections by the planes $x=0$ and $y=0$, paying attention to the different scales along the axes. Only then identify the surface and make a sketch.

## Solution

**First equation: complete the squares.**

$$
\begin{aligned}
4(x^2-2x)+9(y^2+4y)+4&=0, \\
4\big((x-1)^2-1\big)+9\big((y+2)^2-4\big)+4&=0, \\
4(x-1)^2+9(y+2)^2&=36.
\end{aligned}
$$

So the canonical form is

$$
\frac{(x-1)^2}{9}+\frac{(y+2)^2}{4}=1.
$$

This is an ellipse with center $(1,-2)$, horizontal semiaxis $3$, and vertical semiaxis $2$. Its horizontal vertices are $(-2,-2)$ and $(4,-2)$; its vertical endpoints are $(1,0)$ and $(1,-4)$.

For a clearer shifted sketch, use $X=x-1$ and $Y=y+2$:

```text
                  Y
                  ^
               (1,0)
          .-------*-------.
        /         |         \
(-2,-2)*----------C----------*(4,-2) --> X
        \         |         /
          '-------*-------'
               (1,-4)
```

Here $C=(1,-2)$, and all point labels are in the original $(x,y)$ coordinates. The drawn axes pass through $C$.

**Second equation: begin with the sections.** For $4x^2+y^2=z^2$, put $z=c$. If $c\ne0$,

$$
\frac{x^2}{c^2/4}+\frac{y^2}{c^2}=1.
$$

This is an ellipse centered at $(0,0,c)$, with semiaxis $|c|/2$ along $x$ and $|c|$ along $y$. Thus its width in the $y$ direction is twice its width in the $x$ direction. At $c=0$, the section is only the origin.

At $x=0$, we get $y^2=z^2$, so the section is the pair of lines $z=\pm y$. At $y=0$, we get $4x^2=z^2$, so the section is $z=\pm2x$. The latter profile is steeper, reflecting the smaller $x$ semiaxis.

These sections identify an elliptic double cone with vertex $(0,0,0)$ and axis along $z$. Its upper and lower halves are symmetric. A sketch can be built from these two profiles and elliptical horizontal rings:

```text
 y=0 profile (narrower)          x=0 profile (wider)
          z                               z
      \   ^   /                    \      ^      /
       \  |  /                       \    |    /
        \ | /                          \  |  /
----------O--------> x          ----------O----------> y
        / | \                          /  |  \
       /  |  \                       /    |    \
      /   |   \                    /      |      \
       z = +/-2x                      z = +/-y
```

At equal nonzero heights, the horizontal extent in the second profile is twice that in the first.
