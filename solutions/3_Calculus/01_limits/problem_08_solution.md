# Exercise 8. A Square Root in a Function Limit

## Question

Compute

$$
\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}
$$

by rationalizing the numerator. Compare the idea with Exercise 3 involving a sequence.

## Solution

Multiply by the conjugate $\sqrt x+2$. For $x\ne4$ near $4$,

$$
\begin{aligned}
\frac{\sqrt x-2}{x-4}
&=\frac{(\sqrt x-2)(\sqrt x+2)}{(x-4)(\sqrt x+2)} \\
&=\frac{x-4}{(x-4)(\sqrt x+2)} \\
&=\frac1{\sqrt x+2}.
\end{aligned}
$$

Now substitution is valid in the simplified expression:

$$
\lim_{x\to4}\frac{\sqrt x-2}{x-4}=\frac1{2+2}=\frac14.
$$

As in Exercise 3, the identity $(a-b)(a+b)=a^2-b^2$ removes a troublesome subtraction involving a square root. Here it creates a factor $x-4$ that can be canceled; in the sequence problem it removes the $\infty-\infty$ form.
