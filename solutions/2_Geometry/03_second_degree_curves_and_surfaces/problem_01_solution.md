# Exercise 1. Recognizing Curves from Canonical Form

## Question

Recognize the curves

$$
x^2+y^2=9,
$$

$$
\frac{x^2}{16}+\frac{y^2}{9}=1,
$$

$$
y^2=8x,
$$

$$
\frac{x^2}{9}-\frac{y^2}{4}=1.
$$

For each one, identify the most important features and make a sketch. Explain which parts of the equation let you recognize the type of curve.

## Solution

**1. Circle:** In $x^2+y^2=9=3^2$, the squared coordinates have the same positive coefficient. The center is $(0,0)$ and the radius is $3$. The axis intercepts are $(\pm3,0)$ and $(0,\pm3)$.

```text
              y
              ^
           (0,3)
          .---*---.
         /    |    \
 (-3,0) *-----+-----* (3,0) --> x
         \    |    /
          '---*---'
           (0,-3)
```

**2. Ellipse:** Both squares are added, but their denominators differ:

$$
\frac{x^2}{4^2}+\frac{y^2}{3^2}=1.
$$

The center is $(0,0)$, with semiaxes $4$ along $x$ and $3$ along $y$. It is wider horizontally, with intercepts $(\pm4,0)$ and $(0,\pm3)$.

```text
                 y
                 ^
              (0,3)
          .------*------.
        /        |        \
(-4,0) *---------+---------* (4,0) --> x
        \        |        /
          '------*------'
              (0,-3)
```

**3. Parabola:** In $y^2=8x$, only $y$ is squared. Since $x=y^2/8\ge0$, the curve opens rightward. Its vertex is $(0,0)$ and its symmetry axis is $y=0$. For example, $(2,4)$ and $(2,-4)$ lie on it. In the form $y^2=4px$, $p=2$, giving focus $(2,0)$ and directrix $x=-2$.

```text
 y
 ^               * (2,4)
 |          *
 |      *
 |   *
 +*----------------------------> x
 |   *      vertex (0,0)
 |      *
 |          *
 |               * (2,-4)
```

**4. Hyperbola:** The opposite signs in

$$
\frac{x^2}{3^2}-\frac{y^2}{2^2}=1
$$

give a hyperbola centered at $(0,0)$. The positive $x^2$ term means its two branches open left and right. The vertices are $(\pm3,0)$, there are no $y$-axis intercepts, and its asymptotes are $y=\pm(2/3)x$.

```text
            y
 *          ^          *
   *        |        *
     *      |      *
      *-----+-----*----------------> x
   (-3,0)   |   (3,0)
     *      |      *
   *        |        *
 *          |          *
```

All sketches are schematic. For the hyperbola, add the two straight asymptotes through the center; the branches approach them but do not cross them.
