# Exercise 3. A Square Root and Removing an Indeterminate Form

## Question

Compute

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right).
$$

Use the conjugate expression and explain why this transformation removes the difficulty.

## Solution

Direct substitution suggests $\infty-\infty$, which does not determine a limit. Multiply by the conjugate:

$$
\begin{aligned}
\sqrt{n^2+5n}-n
&=\frac{(n^2+5n)-n^2}{\sqrt{n^2+5n}+n} \\
&=\frac{5n}{\sqrt{n^2+5n}+n} \\
&=\frac5{\sqrt{1+5/n}+1}.
\end{aligned}
$$

The last step uses $n>0$, so $\sqrt{n^2}=n$. Now the denominator tends to $2$, giving

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right)=\frac52.
$$

The conjugate turns a difference of two large, nearly equal quantities into a quotient with an ordinary finite limit.
