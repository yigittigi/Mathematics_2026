# Exercise 15. Observation Versus Proof

## Question

Choose one sequence and one function from this set. For the sequence, compute several values for increasingly large $n$. For the function, prepare a table of values with arguments approaching the limit point from the left and right. Sketch the behavior of both objects.

Compare the observation with the analytical result and explain why a finite number of calculations or a sketch does not constitute a proof that the limit exists.

## Solution

Choose the sequence $a_n=(2/3)^n$ from Exercise 4 and the function

$$
g(x)=\frac{x^2-4x+3}{x-3},\qquad x\ne3,
$$

from Exercise 7.

**Sequence values:** Rounded to six decimal places,

| $n$ | $a_n$ |
|---:|---:|
| 1 | 0.666667 |
| 2 | 0.444444 |
| 5 | 0.131687 |
| 10 | 0.017342 |
| 20 | 0.000301 |

A schematic sketch has isolated points, because the argument is an integer:

```text
 a_n
  ^
  | *
  |   *
  |      *
  |          *
  |                  *       *
  +--------------------------------> n
  0                                  (toward 0)
```

The positive terms shrink toward the horizontal axis. Analytically, this is a geometric sequence with ratio strictly between $0$ and $1$, so $a_n\to0$. More explicitly, for $0<\varepsilon<1$, choosing an integer $N>\log\varepsilon/\log(2/3)$ makes $a_n<\varepsilon$ for all $n\ge N$.

**Function values from both sides:** For $x\ne3$, factorization gives $g(x)=x-1$.

| $x<3$ | $g(x)$ | $x>3$ | $g(x)$ |
|---:|---:|---:|---:|
| 2.9 | 1.9 | 3.1 | 2.1 |
| 2.99 | 1.99 | 3.01 | 2.01 |
| 2.999 | 1.999 | 3.001 | 2.001 |

The graph is a straight line with a missing point, marked by an open circle:

```text
 y
 ^
 |                    /
 |                  /
 2----------------o      hole at (3,2)
 |              / |
 |            /   |
 +----------------+---------------> x
                  3
```

Both columns approach $2$. Analytically, $g(x)=x-1$ on a punctured neighborhood of $3$, so $\lim_{x\to3}g(x)=2$. In fact, $|g(x)-2|=|x-3|$, so choosing $\delta=\varepsilon$ proves the limit directly.

**Observation versus proof:** The tables and sketches agree with the analytical results, but they only show finitely many inputs. A different sequence could match all listed terms and then start oscillating. A different function could match the displayed table while behaving differently between the sampled arguments. A proof must control every sufficiently large index or every sufficiently close input, not just selected values.
