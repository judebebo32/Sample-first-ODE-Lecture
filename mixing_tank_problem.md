# Chemical Engineering Application: Mixing Tank

## Problem statement

A pharmaceutical company is preparing a disinfectant solution in a 1000-L continuously stirred tank. Initially, the tank contains pure water. A feed stream containing 20 g/L disinfectant enters at 50 L/min and leaves at the same flow rate. Let $M(t)$ be the disinfectant mass in the tank. Assume the tank is perfectly mixed. Develop the governing ODE and determine the disinfectant concentration in the tank after 30 min.

## Given information

$$
V=1000\ \text{L}
$$

$$
Q_{in}=Q_{out}=50\ \text{L/min}
$$

$$
C_{in}=20\ \text{g/L}
$$

$$
M(0)=0\ \text{g}
$$

Since the tank is perfectly mixed,

$$
C_{tank}(t)=C_{out}(t)=\frac{M(t)}{V}=\frac{M(t)}{1000}
$$

## General material balance

$$
\text{Accumulation}=\text{Input}-\text{Output}+\text{Generation}-\text{Consumption}
$$

For this problem, there is no chemical reaction. Therefore,

$$
\text{Generation}=0
$$

and

$$
\text{Consumption}=0
$$

Thus,

$$
\text{Accumulation}=\text{Input}-\text{Output}
$$

## Term-by-term balance

### Accumulation

$$
\frac{dM}{dt}
$$

### Input

$$
Q_{in}C_{in}=50(20)=1000\ \text{g/min}
$$

### Output

The outlet concentration equals the tank concentration because the tank is perfectly mixed:

$$
C_{out}=\frac{M}{1000}
$$

Therefore,

$$
Q_{out}C_{out}=50\left(\frac{M}{1000}\right)=0.05M
$$

## Governing ODE

$$
\frac{dM}{dt}=1000-0.05M
$$

or

$$
\frac{dM}{dt}+0.05M=1000
$$

with initial condition

$$
M(0)=0
$$

## Solve using integrating factor

The equation is in the form

$$
\frac{dM}{dt}+P(t)M=Q(t)
$$

where

$$
P(t)=0.05, \qquad Q(t)=1000
$$

The integrating factor is

$$
\mu(t)=e^{\int 0.05\,dt}=e^{0.05t}
$$

Multiply through by $e^{0.05t}$:

$$
e^{0.05t}\frac{dM}{dt}+0.05e^{0.05t}M=1000e^{0.05t}
$$

The left-hand side becomes

$$
\frac{d}{dt}\left(e^{0.05t}M\right)=1000e^{0.05t}
$$

Integrate both sides:

$$
e^{0.05t}M=\int 1000e^{0.05t}\,dt
$$

$$
e^{0.05t}M=20000e^{0.05t}+C
$$

Divide by $e^{0.05t}$:

$$
M(t)=20000+Ce^{-0.05t}
$$

## Apply the initial condition

At $t=0$, $M(0)=0$:

$$
0=20000+Ce^0
$$

$$
0=20000+C
$$

$$
C=-20000
$$

Therefore,

$$
M(t)=20000-20000e^{-0.05t}
$$

$$
M(t)=20000\left(1-e^{-0.05t}\right)
$$

## Concentration after 30 min

The tank concentration is

$$
C_{tank}(t)=\frac{M(t)}{1000}
$$

$$
C_{tank}(t)=20\left(1-e^{-0.05t}\right)
$$

At $t=30$ min:

$$
C_{tank}(30)=20\left(1-e^{-0.05(30)}\right)
$$

$$
C_{tank}(30)=20\left(1-e^{-1.5}\right)
$$

$$
C_{tank}(30)=15.54\ \text{g/L}
$$

Thus, the disinfectant concentration in the tank after 30 min is

$$
\boxed{15.54\ \text{g/L}}
$$
