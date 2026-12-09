## Exercise 11 – Limit of an nth Root

### Question

Compute the following limit:

$$
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}
$$

### Solution

We are given:

$$
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}
$$

**Step 1: Factor out the largest exponential term.**

The largest exponential term is $5^n$ because $5>2$.

We rewrite the expression:

$$
=\lim_{n\to\infty}\sqrt[n]{5^n\left(1+\frac{2^n}{5^n}\right)}
$$

**Step 2: Simplify the expression.**

Using the property of roots:

$$
\sqrt[n]{ab}=\sqrt[n]{a}\sqrt[n]{b}
$$

we obtain:

$$
=\lim_{n\to\infty}
\sqrt[n]{5^n}
\sqrt[n]{1+\left(\frac{2}{5}\right)^n}
$$

Since:

$$
\sqrt[n]{5^n}=5
$$

we get:

$$
=5\lim_{n\to\infty}
\sqrt[n]{1+\left(\frac{2}{5}\right)^n}
$$

**Step 3: Evaluate the exponential term.**

Since:

$$
0<\frac{2}{5}<1
$$

we know that:

$$
\lim_{n\to\infty}\left(\frac{2}{5}\right)^n=0
$$

Therefore:

$$
=5\lim_{n\to\infty}\sqrt[n]{1+\left(\frac{2}{5}\right)^n}
$$

The expression inside the root approaches 1. Its nth root also approaches 1.

Thus:

$$
=5\cdot1
$$

### Final Answer

$$
\boxed{5}
$$

The largest exponential term determines the limit because the smaller exponential term becomes negligible as $n$ approaches infinity.
