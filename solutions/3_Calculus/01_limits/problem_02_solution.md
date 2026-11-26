# Exercise 2. Different Growth Rates

## Question

Compute

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4},\qquad \lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}.
$$

Compare the two cases and formulate a general observation about the degrees of the polynomials in the numerator and denominator.

## Solution

**First quotient:** Divide by $n^2$:

$$
\frac{3n+1}{n^2+4}=\frac{3/n+1/n^2}{1+4/n^2}\longrightarrow0.
$$

**Second quotient:** Again divide by $n^2$:

$$
\frac{2n^3-n}{5n^2+1}
=n\frac{2-1/n^2}{5+1/n^2}.
$$

The fraction tends to $2/5>0$, while $n$ grows without bound. Therefore this quotient tends to $+\infty$.

**General observation:** For nonzero polynomials $P,Q$ of degrees $p,q$ and leading coefficients $a,b$,

$$
\frac{P(n)}{Q(n)}\sim\frac ab n^{p-q}.
$$

If $p<q$, the limit is $0$. If $p=q$, it is $a/b$. If $p>q$, the magnitude grows without bound; as $n\to+\infty$, its sign is the sign of $a/b$. Thus the last case can give either $+\infty$ or $-\infty$.
