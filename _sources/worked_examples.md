# Worked Examples

## Example 1

Solve

$$
\frac{dy}{dt}+2y=6
$$

### Step 1: Identify $P(t)$ and $Q(t)$

$$
P(t)=2, \qquad Q(t)=6
$$

### Step 2: Find the integrating factor

$$
\mu(t)=e^{\int 2\,dt}=e^{2t}
$$

### Step 3: Multiply through

$$
e^{2t}\frac{dy}{dt}+2e^{2t}y=6e^{2t}
$$

$$
\frac{d}{dt}\left(e^{2t}y\right)=6e^{2t}
$$

### Step 4: Integrate

$$
e^{2t}y=\int 6e^{2t}\,dt=3e^{2t}+C
$$

$$
y=3+Ce^{-2t}
$$

## Example 2

Solve

$$
\frac{dy}{dx}+\frac{1}{x}y=x
$$

### Step 1: Identify $P(x)$ and $Q(x)$

$$
P(x)=\frac{1}{x}, \qquad Q(x)=x
$$

### Step 2: Integrating factor

$$
\mu(x)=e^{\int \frac{1}{x}\,dx}=e^{\ln x}=x
$$

### Step 3: Multiply and integrate

$$
x\frac{dy}{dx}+y=x^2
$$

$$
\frac{d}{dx}(xy)=x^2
$$

$$
xy=\frac{x^3}{3}+C
$$

$$
y=\frac{x^2}{3}+\frac{C}{x}
$$
