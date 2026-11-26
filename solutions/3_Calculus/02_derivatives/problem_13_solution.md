# Problem 13. A Multi-Layer Composition

## Question

For

$$
f(x)=e^{\sin(x^2)}
$$

compute the derivative. First write the layers

$$
x\longrightarrow x^2\longrightarrow \sin(x^2)\longrightarrow e^{\sin(x^2)}
$$

and explain why differentiation moves through them in the reverse order.

## Solution

The layers are

$$
x\longrightarrow x^2\longrightarrow\sin(x^2)\longrightarrow e^{\sin(x^2)}.
$$

Write $u=x^2$, $v=\sin u$, and $y=e^v$. Differentiation begins with the outermost function and applies the chain rule inward:

$$
\frac{dy}{dx}=\frac{dy}{dv}\frac{dv}{du}\frac{du}{dx}=e^v\cos u\cdot2x.
$$

Substituting back gives

$$
f'(x)=2x\cos(x^2)e^{\sin(x^2)}.
$$

**Why the reverse order:** Evaluating the original function builds each layer from the inside out. Differentiating the final output first differentiates the outer exponential with respect to its input, then multiplies by the derivative of that input. Repeating this step reaches the innermost function. Each layer contributes one factor, and the inner expressions remain substituted in the outer derivatives.
