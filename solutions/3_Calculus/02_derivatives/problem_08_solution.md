# Problem 8. Two Exponential Functions

## Question

For

$$
f(x)=e^{2x-3}+5^x
$$

compute the derivative. Explain why the factor $2$ appears in the first term and why $\ln5$ appears in the second.

## Solution

For the first term, use the chain rule with inner function $2x-3$. For the second, write $5^x=e^{x\ln5}$. Then

$$
f'(x)=2e^{2x-3}+5^x\ln5.
$$

The factor $2$ is the derivative of the inner exponent $2x-3$. The factor $\ln5$ comes from differentiating $x\ln5$ in the equivalent expression $e^{x\ln5}$. Thus both factors can be understood through the chain rule, but one comes from the linear exponent and the other from the exponential base.
