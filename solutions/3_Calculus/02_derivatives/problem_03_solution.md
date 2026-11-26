# Problem 3. The Product Rule — Why Is It Needed?

## Question

For

$$
f(x)=(x^2+1)e^x
$$

compute the derivative. Then compare the correct result with the incorrect idea

$$
f'(x)\stackrel{?}{=}(2x)e^x
$$

and explain which term is missing.

## Solution

Both factors depend on $x$, so use the product rule $(uv)'=u'v+uv'$ with $u=x^2+1$ and $v=e^x$:

$$
f'(x)=2xe^x+(x^2+1)e^x=e^x(x^2+2x+1)=e^x(x+1)^2.
$$

So the derivative is $e^x(x+1)^2$.

The proposed expression $2xe^x$ contains only $u'v$. It misses the term $uv'=(x^2+1)e^x$, arising from the change in the exponential factor. For example, at $x=0$ the correct derivative is $1$, while the proposed expression gives $0$.
