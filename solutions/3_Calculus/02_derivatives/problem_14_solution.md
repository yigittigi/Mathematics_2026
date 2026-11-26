# Problem 14. Continuity and Differentiability of a Piecewise Function

## Question

Investigate the behavior at $x=0$ of

$$
f(x)=
\begin{cases}
x^2,&x\ge0, \\
ax,&x<0. \\
\end{cases}
$$

For which values of $a$ is the function continuous? For which values do the one-sided derivatives exist and agree? For which value of $a$ is the function differentiable? Explain why continuity alone is not sufficient.

## Solution

**Continuity.** The value is $f(0)=0$. For every real $a$,

$$
\lim_{x\to0^-}ax=0,\qquad \lim_{x\to0^+}x^2=0=f(0).
$$

Therefore the function is continuous at zero for all $a\in\mathbb R$.

**One-sided derivatives.** Use the difference quotient based at zero:

$$
f'_-(0)=\lim_{h\to0^-}\frac{ah-0}{h}=a,\qquad f'_+(0)=\lim_{h\to0^+}\frac{h^2-0}{h}=0.
$$

Both one-sided derivatives exist for every real $a$. They agree exactly when $a=0$.

So the function is differentiable at zero if and only if $a=0$, and then $f'(0)=0$. Continuity alone is not sufficient: for example, $a=1$ gives a continuous function with left derivative $1$ and right derivative $0$, so it has no two-sided derivative at zero.
