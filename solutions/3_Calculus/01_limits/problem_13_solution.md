## Exercise 13 – Trigonometric Limits

### Question

Given that:

$$
\lim_{x\to0}\frac{\sin x}{x}=1
$$

Compute the following limits:

**a)**

$$
\lim_{x\to0}\frac{\sin 5x}{x}
$$

**b)**

$$
\lim_{x\to0}\frac{\sin 2x}{\sin 3x}
$$

### Solution

### Part A

We are given:

$$
\lim_{x\to0}\frac{\sin 5x}{x}
$$

**Step 1: Rewrite the expression.**

Multiply and divide by 5:

$$
=\lim_{x\to0}
5\cdot\frac{\sin 5x}{5x}
$$

**Step 2: Apply the fundamental trigonometric limit.**

We know that:

$$
\lim_{u\to0}\frac{\sin u}{u}=1
$$

Let:

$$
u=5x
$$

As $x\to0$, $u\to0$.

Therefore:

$$
=5\cdot1
$$

$$
=5
$$

### Part B

We are given:

$$
\lim_{x\to0}\frac{\sin 2x}{\sin 3x}
$$

**Step 1: Rewrite the expression.**

Multiply and divide by $2x$ and $3x$:

$$
=\lim_{x\to0}
\frac{\sin 2x}{2x}
\cdot
\frac{3x}{\sin 3x}
\cdot
\frac{2}{3}
$$

**Step 2: Apply the fundamental trigonometric limit.**

We know that:

$$
\lim_{x\to0}\frac{\sin 2x}{2x}=1
$$

Also:

$$
\lim_{x\to0}\frac{3x}{\sin 3x}=1
$$

Therefore:

$$
=1\cdot1\cdot\frac{2}{3}
$$

$$
=\frac{2}{3}
$$

### Final Answer

**Part A:**

$$
\boxed{5}
$$

**Part B:**

$$
\boxed{\frac{2}{3}}
$$

Both results are obtained using the fundamental trigonometric limit.
