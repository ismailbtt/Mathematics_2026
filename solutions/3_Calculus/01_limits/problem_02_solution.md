## Exercise 2 – Comparing Polynomial Degrees

### Question

Compute the following limits:

**a)**

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4}
$$

**b)**

$$
\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}
$$

Compare the degrees of the numerator and denominator in each case.

### Solution

### Part A

We are given:

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4}
$$

**Step 1: Identify the polynomial degrees.**

- The numerator has degree 1.
- The denominator has degree 2.

Since the denominator has a higher degree, the fraction approaches zero.

**Step 2: Divide every term by $n^2$.**

$$
=\lim_{n\to\infty}
\frac{\frac{3}{n}+\frac{1}{n^2}}
{1+\frac{4}{n^2}}
$$

**Step 3: Apply the limit.**

As $n\to\infty$:

$$
\frac{3}{n}\to0
$$

$$
\frac{1}{n^2}\to0
$$

$$
\frac{4}{n^2}\to0
$$

Therefore:

$$
=\frac{0+0}{1+0}
$$

$$
=0
$$

### Part B

We are given:

$$
\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}
$$

**Step 1: Identify the polynomial degrees.**

- The numerator has degree 3.
- The denominator has degree 2.

Since the numerator has a higher degree, the fraction increases without bound in this example.

**Step 2: Divide every term by $n^2$.**

$$
=\lim_{n\to\infty}
\frac{2n-\frac{1}{n}}
{5+\frac{1}{n^2}}
$$

**Step 3: Apply the limit.**

As $n\to\infty$:

$$
\frac{1}{n}\to0
$$

$$
\frac{1}{n^2}\to0
$$

Therefore:

$$
=\lim_{n\to\infty}\frac{2n}{5}
$$

Since $n$ approaches positive infinity:

$$
=+\infty
$$

### Final Answer

**Part A:**

$$
\boxed{0}
$$

**Part B:**

$$
\boxed{+\infty}
$$

**Comparison:**

- If the numerator has a lower degree than the denominator, the limit is 0.
- If both have the same degree, the limit is the ratio of their leading coefficients.
- If the numerator has a higher degree, the limit may be infinite or negative infinity, depending on the signs of the leading terms.
