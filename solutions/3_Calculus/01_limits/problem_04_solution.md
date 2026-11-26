# Exercise 4. Powers and Oscillation

## Question

Analyze

$$
\left(\frac23\right)^n,\qquad \left(\frac32\right)^n,\qquad (-1)^n,\qquad \frac{(-1)^n}{n}.
$$

For each sequence, describe the type of behavior and justify your answer.

## Solution

**1. Decaying geometric sequence:** Since $0<2/3<1$,

$$
\left(\frac23\right)^n\longrightarrow0.
$$

The terms are positive and decrease toward zero.

**2. Growing geometric sequence:** Since $3/2>1$,

$$
\left(\frac32\right)^n\longrightarrow+\infty.
$$

The terms are positive and increase without bound, so there is no finite limit.

**3. Persistent oscillation:** For $a_n=(-1)^n$, the even and odd subsequences satisfy

$$
a_{2k}=1,\qquad a_{2k+1}=-1.
$$

They have different limits, so the sequence has no limit, even though it is bounded.

**4. Shrinking oscillation:** Here

$$
-\frac1n\le\frac{(-1)^n}{n}\le\frac1n.
$$

Both bounds tend to zero. By the squeeze theorem, $(-1)^n/n\to0$. The signs still alternate, but the size of the oscillation tends to zero. This is why oscillation alone does not imply divergence.
