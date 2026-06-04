# Lecture Notes

## General form

A first-order linear ordinary differential equation can be written as

$$
\frac{dy}{dx} + P(x)y = Q(x)
$$

where $P(x)$ and $Q(x)$ are functions of $x$. In some problems, they may be constants.

## Why is this first order?

The equation is first order because the highest derivative is the first derivative, $dy/dx$.

## Why is this linear?

The equation is linear because $y$ and $dy/dx$ appear only to the first power, and there are no products such as $y(dy/dx)$ or nonlinear terms such as $y^2$.

## Homogeneous case

If $Q(x)=0$, the equation becomes

$$
\frac{dy}{dx} + P(x)y = 0
$$

This is called a homogeneous first-order linear ODE.

## Non-homogeneous case

If $Q(x) \ne 0$, the equation is

$$
\frac{dy}{dx} + P(x)y = Q(x)
$$

This is a non-homogeneous first-order linear ODE.

## Integrating factor

The integrating factor is

$$
\mu(x)=e^{\int P(x)\,dx}
$$

Multiplying the ODE by $\mu(x)$ transforms the left-hand side into a product derivative:

$$
\frac{d}{dx}\left[\mu(x)y\right]=\mu(x)Q(x)
$$

Then integrate both sides:

$$
\mu(x)y = \int \mu(x)Q(x)\,dx + C
$$

Finally, solve for $y$.
