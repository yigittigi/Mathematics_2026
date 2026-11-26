# Exercise 12. Recognizing a Surface from Cross-Sections

## Question

A certain surface has the following properties:
- the cross-section $z=0$ is a point,
- for $z>0$, the cross-sections $z=\mathrm{const}$ are circles with increasing radius,
- vertical cross-sections through the $Oz$ axis are parabolas.

Propose a simple equation for such a surface and justify your choice.

## Solution

A simple choice is

$$
z=x^2+y^2.
$$

**Horizontal sections:** At $z=0$, the equation $x^2+y^2=0$ forces $x=y=0$, so the section is just the origin. At $z=c>0$,

$$
x^2+y^2=c,
$$

which is a circle of radius $\sqrt c$. Its radius increases with $c$.

**Every vertical plane through the $Oz$ axis:** Choose a horizontal unit direction $(\cos\theta,\sin\theta)$ in that plane. Points in it can be written as

$$
x=s\cos\theta,\qquad y=s\sin\theta.
$$

Substitution gives

$$
z=s^2\cos^2\theta+s^2\sin^2\theta=s^2.
$$

In the plane's own coordinates $(s,z)$, this is an upward-opening parabola. Thus all three properties hold. The surface is a circular paraboloid. The conditions do not require a unique equation; this is one simple example.
