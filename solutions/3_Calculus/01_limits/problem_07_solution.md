## Exercise 7 – Limit at a Point with Factorization

### Question

Compute the following limit:

$$
\lim_{x\to3}\frac{x^2-4x+3}{x-3}
$$

Explain why the value of the function at $x=3$ is not needed to calculate the limit.

### Solution

We are given:

$$
\lim_{x\to3}\frac{x^2-4x+3}{x-3}
$$

**Step 1: Try direct substitution.**

Substitute $x=3$:

$$
=\frac{3^2-4(3)+3}{3-3}
$$

$$
=\frac{9-12+3}{0}
$$

$$
=\frac{0}{0}
$$

This is an indeterminate form.

We cannot calculate the limit using direct substitution.

**Step 2: Factor the numerator.**

We have:

$$
x^2-4x+3
$$

We need two numbers whose product is $3$ and whose sum is $-4$.

These numbers are $-1$ and $-3$.

Therefore:

$$
x^2-4x+3=(x-1)(x-3)
$$

**Step 3: Rewrite the expression.**

$$
=\lim_{x\to3}\frac{(x-1)(x-3)}{x-3}
$$

For $x\neq3$, we can cancel the common factor:

$$
=\lim_{x\to3}(x-1)
$$

**Step 4: Evaluate the limit.**

Now substitute $x=3$:

$$
=3-1
$$

$$
=2
$$

### Final Answer

$$
\boxed{2}
$$

**Explanation:**

The limit describes the behavior of a function as $x$ approaches a particular value.

It does not necessarily depend on the actual function value at that point.

Even though the original function is undefined at $x=3$, its limit exists because the simplified expression approaches $2$.
