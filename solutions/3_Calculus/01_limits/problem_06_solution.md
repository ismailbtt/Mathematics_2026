## Exercise 6 – Limit of a Rational Function at Infinity

### Question

Compute the following limit:

$$
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}
$$

Compare the result with Exercise 1.

### Solution

We are given:

$$
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}
$$

**Step 1: Identify the highest-degree terms.**

The numerator is:

$$
3x^2-x+1
$$

Its highest-degree term is $3x^2$.

The denominator is:

$$
5x^2+4x-2
$$

Its highest-degree term is $5x^2$.

**Step 2: Divide every term by $x^2$.**

$$
=\lim_{x\to\infty}
\frac{3-\frac{1}{x}+\frac{1}{x^2}}
{5+\frac{4}{x}-\frac{2}{x^2}}
$$

**Step 3: Apply the limit.**

As $x\to\infty$:

$$
\frac{1}{x}\to0
$$

$$
\frac{1}{x^2}\to0
$$

Therefore:

$$
=\frac{3-0+0}{5+0-0}
$$

$$
=\frac{3}{5}
$$

### Final Answer

$$
\boxed{\frac{3}{5}}
$$

**Comparison with Exercise 1:**

Both exercises involve rational expressions whose numerator and denominator have the same degree.

In Exercise 1, the ratio of the leading coefficients was:

$$
\frac{4}{2}=2
$$

In this exercise, the ratio is:

$$
\frac{3}{5}
$$

Therefore, when the numerator and denominator have the same degree, the limit equals the ratio of their leading coefficients.
