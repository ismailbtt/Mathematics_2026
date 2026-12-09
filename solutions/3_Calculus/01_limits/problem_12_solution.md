## Exercise 12 – Exponential Limit

### Question

Compute the following limit:

$$
\lim_{x\to0}(1+3x)^{1/x}
$$

### Solution

We are given:

$$
\lim_{x\to0}(1+3x)^{1/x}
$$

This limit is related to the classical exponential limit:

$$
\lim_{t\to0}(1+t)^{1/t}=e
$$

**Step 1: Introduce a substitution.**

Let:

$$
t=3x
$$

Then:

$$
x=\frac{t}{3}
$$

As $x\to0$, we also have $t\to0$.

**Step 2: Rewrite the expression.**

$$
(1+3x)^{1/x}
=
(1+t)^{3/t}
$$

Using exponent properties:

$$
=\left((1+t)^{1/t}\right)^3
$$

**Step 3: Apply the classical limit.**

We know that:

$$
\lim_{t\to0}(1+t)^{1/t}=e
$$

Therefore:

$$
\lim_{t\to0}\left((1+t)^{1/t}\right)^3=e^3
$$

### Final Answer

$$
\boxed{e^3}
$$

The result follows directly from the classical exponential limit.
