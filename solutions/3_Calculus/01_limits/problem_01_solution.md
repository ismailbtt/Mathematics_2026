## Exercise 1 – Limit of a Rational Sequence

### Question

Compute the following limit:

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}
$$

Explain why the highest-degree terms determine the limit.

### Solution

We are given:

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}
$$

**Step 1: Identify the highest-degree terms.**

The numerator is:

$$
4n^2-3n+1
$$

Its highest-degree term is $4n^2$.

The denominator is:

$$
2n^2+5n-7
$$

Its highest-degree term is $2n^2$.

**Step 2: Divide every term by $n^2$.**

$$
=\lim_{n\to\infty}
\frac{4-\frac{3}{n}+\frac{1}{n^2}}
{2+\frac{5}{n}-\frac{7}{n^2}}
$$

**Step 3: Apply the limit.**

As $n\to\infty$:

$$
\frac{3}{n}\to0,\qquad
\frac{1}{n^2}\to0
$$

Similarly:

$$
\frac{5}{n}\to0,\qquad
\frac{7}{n^2}\to0
$$

Substituting these values:

$$
=\frac{4-0+0}{2+0-0}
$$

$$
=\frac{4}{2}
$$

$$
=2
$$

### Final Answer

$$
\boxed{2}
$$

**Explanation:**

The highest-degree terms determine the limit because lower-degree terms become negligible as $n$ approaches infinity.

Therefore, when the numerator and denominator have the same degree, the limit is the ratio of their leading coefficients:

$$
\frac{4}{2}=2
$$
