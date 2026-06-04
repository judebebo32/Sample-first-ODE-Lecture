# Additional Conceptual Questions

## When does accumulation become zero?

Accumulation becomes zero at steady state:

$$
\frac{dM}{dt}=0
$$

At steady state, the amount of material in the system no longer changes with time.

## Can accumulation be negative?

Yes. Accumulation can be negative when material leaves, reacts, or is consumed faster than it enters or is generated.

## What if generation and consumption are not zero?

The full material balance is

$$
\text{Accumulation}=\text{Input}-\text{Output}+\text{Generation}-\text{Consumption}
$$

If generation is greater than consumption, the species builds up faster.

If consumption is greater than generation, the species increases more slowly or may decrease.

If generation equals consumption, the two terms cancel.

## When would generation occur?

Generation occurs when the species being tracked is created inside the system. For example, if

$$
A \rightarrow B
$$

and we write a balance on $B$, then $B$ is being generated.

## When would consumption occur?

Consumption occurs when the species being tracked is destroyed or used up inside the system. For example, if disinfectant reacts with bacteria, the disinfectant is consumed.

A first-order consumption model may be written as

$$
R=kM
$$

and the tank balance becomes

$$
\frac{dM}{dt}=\text{Input}-\text{Output}-kM
$$

## What if a species is both generated and consumed?

This occurs when a species is an intermediate. For example,

$$
A \rightarrow B \rightarrow C
$$

If we track $B$, the first reaction generates $B$ and the second reaction consumes $B$.
