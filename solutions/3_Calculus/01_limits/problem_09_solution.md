# Exercise 9. One-Sided Limits and an Asymptote

## Question

Analyze the left-hand and right-hand limits of

$$
f(x)=\frac1{x-2}
$$

as $x\to2$. Does the two-sided limit exist? Interpret the result on a sketch of the graph and identify the vertical asymptote.

## Solution

For $x<2$, the denominator is negative and tends to zero. For $x>2$, it is positive and tends to zero. Thus

$$
\lim_{x\to2^-}\frac1{x-2}=-\infty,\qquad
\lim_{x\to2^+}\frac1{x-2}=+\infty.
$$

The one-sided limits disagree, so the two-sided limit does not exist, even as one common signed infinite limit. The vertical asymptote is $x=2$.

**Sketch:** The dotted vertical line marks $x=2$. The left branch falls without bound near it, and the right branch rises without bound. Far from it, both branches approach the horizontal asymptote $y=0$.

```text
        y              : *
        ^              :  *
        |              :   *
        |              :     * *
--------+--------------:------------> x
  * *   |              :
      * |              :
        *              :
        |   *          :
        |        *     :
        |           *  :
        |            * :
                       2
```

For reference, $(1,-1)$ is on the left branch and $(3,1)$ is on the right branch. The dotted asymptote itself is not part of the graph.
